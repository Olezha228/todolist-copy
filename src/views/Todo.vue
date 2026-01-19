<template>
  <div class="container py-5">
    <div class="d-flex justify-content-between align-items-center mb-5">
      <h1 class="fw-bold text-primary">Notes Editor</h1>
      <div v-if="notes.length > 0" class="badge bg-primary fs-6 px-3 py-2">
        {{ notes.length }} note{{ notes.length !== 1 ? 's' : '' }}
      </div>
    </div>

    <!-- Add New Note Form -->
    <div class="card border-0 shadow-lg rounded-4 mb-5 overflow-hidden">
      <div class="card-body p-4">
        <h5 class="card-title mb-3 text-muted fw-semibold">Create New Note</h5>
        <form @submit.prevent="addNote" class="d-flex gap-3">
          <input
            v-model="newNoteTitle"
            type="text"
            class="form-control form-control-lg rounded-pill shadow-sm"
            placeholder="Note title..."
            required
          />
          <button type="submit" class="btn btn-success btn-lg rounded-pill px-4">
            <i class="bi bi-plus-lg me-2"></i>Create
          </button>
        </form>
      </div>
    </div>

    <!-- No Notes Placeholder -->
    <div v-if="notes.length === 0" class="text-center py-5">
      <div class="alert alert-light border-0 shadow-sm rounded-4 p-5">
        <i class="bi bi-journal-text display-1 text-muted mb-3 d-block"></i>
        <h5 class="text-muted">No notes yet</h5>
        <p class="text-muted mb-0">Start by creating your first note above</p>
      </div>
    </div>

    <!-- Notes List -->
    <div v-else class="row g-4">
      <div v-for="(note, i) in notes" :key="i" class="col-12">
        <div class="card border-0 shadow-lg rounded-4 note-card h-100 transition-all">
          <div class="card-header bg-light border-0 d-flex justify-content-between align-items-center py-3 px-4">
            <div class="flex-grow-1">
              <div v-if="!editingNote[i]">
                <h5 class="mb-0 fw-semibold">{{ note.title }}</h5>
                <small class="text-muted">
                  {{ note.todos.length }} task{{ note.todos.length !== 1 ? 's' : '' }}
                </small>
              </div>
              <input
                v-else
                v-model="editingNoteTitle[i]"
                type="text"
                class="form-control form-control-lg border-0 bg-white shadow-sm"
                placeholder="Note title..."
                @keyup.enter="saveNote(i)"
                autofocus
              />
            </div>

            <div class="btn-group">
              <button
                v-if="!editingNote[i]"
                @click="startEditingNote(i)"
                class="btn btn-outline-secondary btn-sm rounded-pill px-3"
                title="Edit title"
              >
                <i class="bi bi-pencil-square"></i>
              </button>
              <template v-else>
                <button @click="saveNote(i)" class="btn btn-success btn-sm rounded-pill px-3">
                  <i class="bi bi-check-lg"></i>
                </button>
                <button @click="cancelEditingNote(i)" class="btn btn-outline-secondary btn-sm rounded-pill px-3">
                  <i class="bi bi-x-lg"></i>
                </button>
              </template>
            </div>
          </div>

          <div class="card-body p-0">
            <ul class="list-group list-group-flush">
              <li
                v-for="(todo, j) in note.todos"
                :key="j"
                class="list-group-item border-0 px-4 py-3 d-flex align-items-center gap-3 todo-item"
              >
                <input
                  type="checkbox"
                  class="form-check-input mt-0"
                  :checked="todo.completed"
                  @change="toggleTodo(i, j)"
                />

                <div class="flex-grow-1">
                  <span
                    v-if="!editingTodo[i]?.[j]"
                    :class="{ 'text-decoration-line-through text-muted': todo.completed }"
                  >
                    {{ todo.text }}
                  </span>
                  <input
                    v-else
                    v-model="editingTodoText[i][j]"
                    type="text"
                    class="form-control border-0 bg-white shadow-sm"
                    @keyup.enter="saveTodo(i, j)"
                    autofocus
                  />
                </div>

                <div class="btn-group">
                  <button
                    v-if="!editingTodo[i]?.[j]"
                    @click="startEditingTodo(i, j)"
                    class="btn btn-outline-secondary btn-sm rounded-circle"
                    title="Edit task"
                  >
                    <i class="bi bi-pencil"></i>
                  </button>
                  <button
                    @click="removeTodo(i, j)"
                    class="btn btn-outline-danger btn-sm rounded-circle"
                    title="Delete task"
                  >
                    <i class="bi bi-trash"></i>
                  </button>
                </div>
              </li>

              <li v-if="note.todos.length === 0" class="list-group-item text-center text-muted py-4 border-0">
                No tasks yet — add one below
              </li>
            </ul>
          </div>

          <div class="card-footer bg-transparent border-0 p-4">
            <form @submit.prevent="addTodo(i)" class="d-flex gap-3">
              <input
                v-model="newTodoTexts[i]"
                type="text"
                class="form-control rounded-pill shadow-sm"
                placeholder="Add new task..."
              />
              <button type="submit" class="btn btn-outline-primary rounded-pill px-4">
                <i class="bi bi-plus-lg"></i>
              </button>
            </form>

            <button
              @click="removeNote(i)"
              class="btn btn-outline-danger mt-3 w-100 rounded-pill"
            >
              <i class="bi bi-trash3 me-2"></i>Delete Note
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick } from 'vue'
import Swal from 'sweetalert2'

const notes = ref([])

const newNoteTitle = ref('')
const newTodoTexts = ref([])
const editingNote = ref({})
const editingNoteTitle = ref({})
const editingTodo = ref({})
const editingTodoText = ref({})

onMounted(() => {
  newTodoTexts.value = []
})

function addNote() {
  const title = newNoteTitle.value.trim()
  if (!title) {
    Swal.fire({ title: 'Error', text: 'Enter note title', icon: 'error', timer: 1800 })
    return
  }

  notes.value.push({ title, todos: [] })
  newTodoTexts.value.push('')
  newNoteTitle.value = ''
}

function addTodo(noteIndex) {
  const text = newTodoTexts.value[noteIndex]?.trim()
  if (!text) {
    Swal.fire({ title: 'Error', text: 'Enter task text', icon: 'error', timer: 1800 })
    return
  }

  notes.value[noteIndex].todos.push({ text, completed: false })
  newTodoTexts.value[noteIndex] = ''

  nextTick(() => {
    const inputs = document.querySelectorAll('input[type="text"]')
    if (inputs[noteIndex]) inputs[noteIndex].focus()
  })
}

function removeNote(index) {
  Swal.fire({
    title: 'Delete note?',
    text: 'All tasks will be lost!',
    icon: 'warning',
    showCancelButton: true,
    confirmButtonColor: '#dc3545',
    cancelButtonColor: '#6c757d',
    confirmButtonText: 'Yes, delete'
  }).then((result) => {
    if (result.isConfirmed) {
      notes.value.splice(index, 1)
      newTodoTexts.value.splice(index, 1)
      Swal.fire('Deleted!', 'Note removed', 'success', { timer: 1500 })
    }
  })
}

function removeTodo(noteIndex, todoIndex) {
  Swal.fire({
    title: 'Delete task?',
    icon: 'question',
    showCancelButton: true,
    confirmButtonColor: '#dc3545',
    cancelButtonColor: '#6c757d',
    confirmButtonText: 'Delete'
  }).then((result) => {
    if (result.isConfirmed) {
      notes.value[noteIndex].todos.splice(todoIndex, 1)
    }
  })
}

function toggleTodo(noteIndex, todoIndex) {
  const todo = notes.value[noteIndex].todos[todoIndex]
  todo.completed = !todo.completed
}

function startEditingNote(index) {
  editingNote.value[index] = true
  editingNoteTitle.value[index] = notes.value[index].title
}

function saveNote(index) {
  const title = editingNoteTitle.value[index]?.trim()
  if (!title) {
    Swal.fire({ title: 'Error', text: 'Title cannot be empty', icon: 'error', timer: 1800 })
    return
  }
  notes.value[index].title = title
  editingNote.value[index] = false
  delete editingNoteTitle.value[index]
}

function cancelEditingNote(index) {
  editingNote.value[index] = false
  delete editingNoteTitle.value[index]
}

function startEditingTodo(noteIndex, todoIndex) {
  editingTodo.value[noteIndex] = editingTodo.value[noteIndex] || {}
  editingTodo.value[noteIndex][todoIndex] = true

  editingTodoText.value[noteIndex] = editingTodoText.value[noteIndex] || {}
  editingTodoText.value[noteIndex][todoIndex] = notes.value[noteIndex].todos[todoIndex].text

  nextTick(() => {
    const input = document.querySelector(`input[ref="todoInput"]`)
    if (input) {
      input.focus()
      input.select()
    }
  })
}

function saveTodo(noteIndex, todoIndex) {
  const text = editingTodoText.value[noteIndex]?.[todoIndex]?.trim()
  if (!text) {
    Swal.fire({ title: 'Error', text: 'Task text cannot be empty', icon: 'error', timer: 1800 })
    return
  }
  notes.value[noteIndex].todos[todoIndex].text = text
  editingTodo.value[noteIndex][todoIndex] = false
  if (editingTodoText.value[noteIndex]) delete editingTodoText.value[noteIndex][todoIndex]
}

function cancelEditingTodo(noteIndex, todoIndex) {
  editingTodo.value[noteIndex][todoIndex] = false
  if (editingTodoText.value[noteIndex]) delete editingTodoText.value[noteIndex][todoIndex]
}
</script>

<style scoped>
.note-card {
  transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
  border: 1px solid rgba(0,0,0,0.06);
}

.note-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 20px 40px rgba(0,0,0,0.12) !important;
}

.todo-item {
  transition: background-color 0.2s ease;
}

.todo-item:hover {
  background-color: rgba(248,249,250,0.7);
}

.rounded-pill {
  transition: all 0.25s;
}

.rounded-pill:hover {
  transform: scale(1.05);
}

.btn-outline-primary.rounded-pill:hover {
  background-color: #0d6efd;
  color: white;
}

.transition-all {
  animation: fadeIn 0.4s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(12px); }
  to   { opacity: 1; transform: translateY(0); }
}
</style>