<!--
Single-file Vue 3 app (script setup) built with TailwindCSS.
Features:
- List topics (pagination)
- Create / Edit / Delete topics
- View comments per topic and add comments
- Uses JSON Server as backend (assumes endpoint: http://localhost:3000/topics)

Quick setup:
1. Create project folder and initialize (using Vite):
   npm create vite@latest my-app -- --template vue
   cd my-app
2. Install deps:
   npm install
   npm install -D tailwindcss postcss autoprefixer
   npx tailwindcss init -p
   # Configure tailwind (see tailwind docs) or use CDN for quick prototyping
3. Add this file as src/App.vue (replace default). Create src/main.css and import Tailwind.
4. Run JSON Server with provided db.json (save the JSON you gave as db.json):
   npx json-server --watch db.json --port 3000
5. Run dev server:
   npm run dev

Note: This SFC is intentionally self-contained for demonstration. In production split into components.
-->
<template>
  <div class="min-h-screen bg-gray-50 p-6">
    <div class="max-w-4xl mx-auto">
      <header class="flex items-center justify-between mb-6">
        <h1 class="text-2xl font-semibold">Topics — Vue Task</h1>
        <div class="flex gap-2">
          <input
            v-model="newTopicName"
            @keyup.enter="createTopic"
            placeholder="New topic name"
            class="px-3 py-2 rounded-lg border focus:ring"
          />
          <button @click="createTopic" class="px-4 py-2 bg-blue-600 text-white rounded-lg">
            Add
          </button>
        </div>
      </header>

      <!-- List + pagination -->
      <div class="bg-white rounded-lg shadow divide-y">
        <div
          v-for="topic in pagedTopics"
          :key="topic.id"
          class="p-4 flex justify-between items-start gap-4"
        >
          <div class="flex-1">
            <div class="flex items-center gap-3">
              <h2 class="font-medium">{{ topic.name }}</h2>
            </div>
            <p class="text-sm text-gray-500 mt-2">Comments: {{ (topic.comments || []).length }}</p>
            <div class="mt-3 flex gap-2">
              <button @click="openComments(topic)" class="text-sm px-3 py-1 rounded bg-gray-100">
                Comments
              </button>
              <button @click="startEdit(topic)" class="text-sm px-3 py-1 rounded bg-yellow-100">
                Edit
              </button>
              <button @click="deleteTopic(topic)" class="text-sm px-3 py-1 rounded bg-red-100">
                Delete
              </button>
            </div>
          </div>
        </div>

        <!-- pagination controls -->
        <div class="p-4 flex items-center justify-between">
          <div class="text-sm text-gray-600">
            Showing {{ start + 1 }} - {{ Math.min(end, total) }} of {{ total }}
          </div>
          <div class="flex items-center gap-2">
            <select v-model.number="pageSize" class="px-2 py-1 border rounded">
              <option :value="5">5</option>
              <option :value="10">10</option>
              <option :value="20">20</option>
            </select>
            <button @click="prevPage" :disabled="page === 1" class="px-3 py-1 rounded bg-gray-100">
              Prev
            </button>
            <button
              @click="nextPage"
              :disabled="page === lastPage"
              class="px-3 py-1 rounded bg-gray-100"
            >
              Next
            </button>
          </div>
        </div>
      </div>

      <!-- Edit modal -->
      <div
        v-if="editingTopic"
        class="fixed inset-0 bg-black/40 flex items-center justify-center p-4"
      >
        <div class="bg-white w-full max-w-md rounded-lg shadow p-4">
          <h3 class="font-semibold mb-2">Edit Topic</h3>
          <input v-model="editingTopic.name" class="w-full p-2 border rounded mb-3" />
          <div class="flex justify-end gap-2">
            <button @click="cancelEdit" class="px-3 py-1 rounded bg-gray-100">Cancel</button>
            <button @click="saveEdit" class="px-3 py-1 rounded bg-blue-600 text-white">Save</button>
          </div>
        </div>
      </div>

      <div
        v-if="activeTopic"
        class="fixed right-0 top-0 h-full w-full md:w-1/2 bg-white shadow-xl p-4 overflow-auto"
      >
        <div class="flex items-center justify-between mb-3">
          <h3 class="text-lg font-semibold">Comments for: {{ activeTopic.name }}</h3>
          <button @click="closeComments" class="text-gray-600">Close</button>
        </div>

        <div class="space-y-3">
          <div v-for="(c, idx) in activeTopic.comments" :key="idx" class="p-3 bg-gray-50 rounded">
            <div class="text-sm text-gray-600">{{ formatDate(c.date) }}</div>
            <div class="mt-1">{{ c.comment ?? c.text }}</div>
            <div class="text-xs text-gray-400 mt-1">by: {{ c.by ?? 'anonymous' }}</div>
          </div>
          <div
            v-if="!activeTopic.comments || activeTopic.comments.length === 0"
            class="text-gray-500"
          >
            No comments yet.
          </div>
        </div>

        <form @submit.prevent="addComment" class="mt-4">
          <label class="block text-sm">Add comment</label>
          <textarea
            v-model="newCommentText"
            class="w-full p-2 border rounded mt-1"
            rows="3"
          ></textarea>
          <div class="flex gap-2 mt-2">
            <input
              v-model="newCommentBy"
              placeholder="by (optional)"
              class="px-2 py-1 border rounded"
            />
            <button class="px-4 py-1 bg-green-600 text-white rounded">Post</button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue'

const API = 'http://localhost:3000/topics'

interface Comment {
  comment?: string
  text?: string
  date: string
  by?: string
}
interface Topic {
  id?: number
  name: string
  guid?: string
  comments?: Comment[]
}

const topics = ref<Topic[]>([])
const page = ref(1)
const pageSize = ref(20)
const total = ref(0)
const newTopicName = ref('')
const editingTopic = ref<Topic | null>(null)
const activeTopic = ref<Topic | null>(null)
const newCommentText = ref('')
const newCommentBy = ref('')

// Pagination computed
const lastPage = computed(() => Math.max(1, Math.ceil(total.value / pageSize.value)))
const start = computed(() => (page.value - 1) * pageSize.value)
const end = computed(() => start.value + pageSize.value)
const pagedTopics = computed(() => topics.value.slice(start.value, end.value))

async function fetchAll() {
  try {
    const res = await fetch(API)
    const data = await res.json()
    topics.value = data
    total.value = data.length
  } catch (e) {
    console.error('fetch error', e)
    topics.value = []
    total.value = 0
  }
}

onMounted(fetchAll)

watch([pageSize], () => {
  page.value = 1
})

async function createTopic() {
  const name = (newTopicName.value || '').trim()
  if (!name) return
  const newTopic = { name, guid: Math.random().toString(36).slice(2, 10), comments: [] }
  const res = await fetch(API, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(newTopic),
  })
  const created = await res.json()
  topics.value.unshift(created)
  total.value = topics.value.length
  newTopicName.value = ''
}

function startEdit(topic: Topic) {
  // clone to avoid two-way binding while editing
  editingTopic.value = JSON.parse(JSON.stringify(topic))
}

function cancelEdit() {
  editingTopic.value = null
}

async function saveEdit() {
  if (!editingTopic.value) return
  const id = editingTopic.value.id
  const res = await fetch(`${API}/${id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(editingTopic.value),
  })
  const updated = await res.json()
  const idx = topics.value.findIndex((t) => t.id === updated.id)
  if (idx !== -1) topics.value.splice(idx, 1, updated)
  editingTopic.value = null
}

async function deleteTopic(topic: Topic) {
  if (!confirm('Delete this topic?')) return
  await fetch(`${API}/${topic.id}`, { method: 'DELETE' })
  const idx = topics.value.findIndex((t) => t.id === topic.id)
  if (idx !== -1) topics.value.splice(idx, 1)
  total.value = topics.value.length
}

function openComments(topic: Topic) {
  // work with a live copy so we can push comments then save
  activeTopic.value = topic
}

function closeComments() {
  activeTopic.value = null
  newCommentText.value = ''
  newCommentBy.value = ''
}

function formatDate(d: string | number | Date) {
  try {
    return new Date(d).toLocaleString()
  } catch {
    return d
  }
}

async function addComment() {
  if (!activeTopic.value) return
  const text = (newCommentText.value || '').trim()
  if (!text) return
  const commentObj = {
    comment: text,
    date: new Date().toISOString(),
    by: newCommentBy.value || undefined,
  }
  // update local
  if (!activeTopic.value.comments) activeTopic.value.comments = []
  activeTopic.value.comments.push(commentObj)

  // persist: PUT the whole topic (json-server doesn't support nested resource POST here)
  const res = await fetch(`${API}/${activeTopic.value.id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(activeTopic.value),
  })
  const updated = await res.json()
  // sync master list
  const idx = topics.value.findIndex((t) => t.id === updated.id)
  if (idx !== -1) topics.value.splice(idx, 1, updated)
  newCommentText.value = ''
  newCommentBy.value = ''
}

function prevPage() {
  if (page.value > 1) page.value--
}
function nextPage() {
  if (page.value < lastPage.value) page.value++
}
</script>

<style>
/* If you're using Tailwind, remove this and import your compiled Tailwind CSS. */
</style>
