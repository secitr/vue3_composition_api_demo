<template>
    <div class="todo-container">
        <h1>Vue3 Composition API Demo</h1>
        <h2>Todo List</h2>

        <div class="add-todo">
            <input v-model="newTodo" @keyup.enter="addTodo" placeholder="Enter a new todo..." class="todo-input" />
            <button @click="addTodo" class="add-btn">Add</button>
        </div>

        <div class="filters">
            <button @click="filter = 'all'" :class="{ active: filter === 'all' }">
                All ({{ todos.length }})
            </button>
            <button @click="filter = 'active'" :class="{ active: filter === 'active' }">
                Active ({{ activeTodosCount }})
            </button>
            <button @click="filter = 'completed'" :class="{ active: filter === 'completed' }">
                Completed ({{ completedTodosCount }})
            </button>
        </div>

        <ul class="todo-list">
            <li v-for="todo in filteredTodos" :key="todo.id" class="todo-item">
                <span :class="{ completed: todo.completed }">{{ todo.text }}</span>
                <button v-if="!todo.completed" @click="completeTodo(todo.id)" class="complete-btn">
                    Complete
                </button>
                <button @click="removeTodo(todo.id)" class="delete-btn">Delete</button>
            </li>
        </ul>

        <p v-if="filteredTodos.length === 0" class="empty-state">
            No todos to display
        </p>

        <button v-if="completedTodosCount > 0" @click="clearCompleted" class="clear-btn">
            Clear Completed
        </button>
    </div>
</template>

<script>
import { ref, computed } from 'vue'

export default {
    name: 'TodoList',
    setup() {
        const newTodo = ref('')
        const todos = ref([])
        const filter = ref('all')
        const nextId = ref(1)

        const filteredTodos = computed(() => {
            if (filter.value === 'active') {
                return todos.value.filter(todo => !todo.completed)
            } else if (filter.value === 'completed') {
                return todos.value.filter(todo => todo.completed)
            }
            return todos.value
        })

        const activeTodosCount = computed(() => {
            return todos.value.filter(todo => !todo.completed).length
        })

        const completedTodosCount = computed(() => {
            return todos.value.filter(todo => todo.completed).length
        })

        // Methods
        const addTodo = () => {
            if (newTodo.value.trim()) {
                todos.value.push({
                    id: nextId.value++,
                    text: newTodo.value,
                    completed: false
                })
                newTodo.value = ''
            }
        }

        const removeTodo = (id) => {
            todos.value = todos.value.filter(todo => todo.id !== id)
        }

        const completeTodo = (id) => {
            const todo = todos.value.find(todo => todo.id === id)
            if (todo) {
                todo.completed = true
            }
        }

        const clearCompleted = () => {
            todos.value = todos.value.filter(todo => !todo.completed)
        }

        return {
            newTodo,
            todos,
            filter,
            filteredTodos,
            activeTodosCount,
            completedTodosCount,
            addTodo,
            removeTodo,
            completeTodo,
            clearCompleted
        }
    }
}
</script>

<style scoped>
.todo-container {
    max-width: 600px;
    margin: 0 auto;
    padding: 20px;
}

h1 {
    color: #42b983;
    margin-bottom: 30px;
}

.add-todo {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
}

.todo-input {
    flex: 1;
    padding: 10px;
    font-size: 16px;
    border: 2px solid #ddd;
    border-radius: 4px;
}

.todo-input:focus {
    outline: none;
    border-color: #42b983;
}

.add-btn {
    padding: 10px 20px;
    background-color: #42b983;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 16px;
}

.add-btn:hover {
    background-color: #35a372;
}

.filters {
    display: flex;
    gap: 10px;
    margin-bottom: 20px;
}

.filters button {
    padding: 8px 16px;
    background-color: #f0f0f0;
    border: 2px solid #ddd;
    border-radius: 4px;
    cursor: pointer;
}

.filters button.active {
    background-color: #42b983;
    color: white;
    border-color: #42b983;
}

.todo-list {
    list-style: none;
    padding: 0;
}

.todo-item {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 12px;
    margin-bottom: 8px;
    background-color: #f9f9f9;
    border-radius: 4px;
    border: 1px solid #eee;
}

.todo-item input[type="checkbox"] {
    width: 20px;
    height: 20px;
    cursor: pointer;
}

.todo-item span {
    flex: 1;
    text-align: left;
}

.todo-item span.completed {
    text-decoration: line-through;
    color: #999;
}

.complete-btn {
    padding: 6px 12px;
    background-color: #42b983;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

.complete-btn:hover {
    background-color: #35a372;
}

.delete-btn {
    padding: 6px 12px;
    background-color: #ff6b6b;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

.delete-btn:hover {
    background-color: #ee5a52;
}

.empty-state {
    color: #999;
    font-style: italic;
    margin: 40px 0;
}

.clear-btn {
    margin-top: 20px;
    padding: 10px 20px;
    background-color: #ff6b6b;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

.clear-btn:hover {
    background-color: #ee5a52;
}
</style>
