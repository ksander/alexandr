---
title: "Vue 3 Composition API: A Comprehensive Guide"
slug: "vue3-composition-api-guide"
date: "2025-08-09"
tags: ["vue", "javascript", "frontend", "composition-api", "typescript"]
summary: "Master Vue 3's Composition API with practical examples. Learn reactive data, computed properties, and lifecycle hooks."
---

# Vue 3 Composition API: A Comprehensive Guide

The Composition API is one of the most significant additions to Vue 3, offering a more flexible and powerful way to organize component logic. This guide will take you through everything you need to know to master this new approach.

## What is the Composition API?

The Composition API is an alternative to the Options API that provides:

- **Better logic reuse** - Share stateful logic between components
- **Better TypeScript support** - Full type inference
- **Better organization** - Group related logic together
- **Better performance** - Tree-shaking friendly

## Basic Setup

The Composition API centers around the `setup()` function or `<script setup>` syntax:

### Traditional Setup Function

```vue
<template>
  <div>
    <h1>{{ title }}</h1>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>

<script>
import { ref, computed } from 'vue'

export default {
  name: 'Counter',
  setup() {
    // Reactive data
    const count = ref(0)
    const title = ref('My Counter App')
    
    // Methods
    const increment = () => {
      count.value++
    }
    
    // Computed properties
    const doubleCount = computed(() => count.value * 2)
    
    // Return everything that should be available in template
    return {
      title,
      count,
      increment,
      doubleCount
    }
  }
}
</script>
```

### Script Setup Syntax (Recommended)

```vue
<template>
  <div>
    <h1>{{ title }}</h1>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Reactive data
const count = ref(0)
const title = ref('My Counter App')

// Methods
const increment = () => {
  count.value++
}

// Computed properties
const doubleCount = computed(() => count.value * 2)
</script>
```

## Reactive Data

### `ref()` - For Primitive Values

```vue
<script setup>
import { ref } from 'vue'

const message = ref('Hello World')
const count = ref(0)
const isVisible = ref(true)

// Access value with .value in JavaScript
console.log(count.value) // 0
count.value = 10

// In template, .value is not needed
</script>

<template>
  <div>
    <p>{{ message }}</p>
    <p>{{ count }}</p>
    <p v-if="isVisible">I'm visible!</p>
  </div>
</template>
```

### `reactive()` - For Objects and Arrays

```vue
<script setup>
import { reactive } from 'vue'

const user = reactive({
  name: 'John Doe',
  email: 'john@example.com',
  preferences: {
    theme: 'dark',
    language: 'en'
  }
})

const todos = reactive([
  { id: 1, text: 'Learn Vue 3', done: false },
  { id: 2, text: 'Build an app', done: false }
])

// Direct access, no .value needed
user.name = 'Jane Doe'
todos.push({ id: 3, text: 'Deploy app', done: false })
</script>

<template>
  <div>
    <h2>{{ user.name }}</h2>
    <p>{{ user.email }}</p>
    <p>Theme: {{ user.preferences.theme }}</p>
    
    <ul>
      <li v-for="todo in todos" :key="todo.id">
        {{ todo.text }}
      </li>
    </ul>
  </div>
</template>
```

## Computed Properties

Computed properties are cached and only re-evaluated when their dependencies change:

```vue
<script setup>
import { ref, computed } from 'vue'

const firstName = ref('John')
const lastName = ref('Doe')

// Read-only computed
const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`
})

// Writable computed
const fullNameWritable = computed({
  get() {
    return `${firstName.value} ${lastName.value}`
  },
  set(value) {
    [firstName.value, lastName.value] = value.split(' ')
  }
})

const todos = ref([
  { text: 'Learn Vue', done: true },
  { text: 'Build app', done: false },
  { text: 'Ship it', done: false }
])

const completedTodos = computed(() => {
  return todos.value.filter(todo => todo.done)
})

const remainingTodos = computed(() => {
  return todos.value.filter(todo => !todo.done)
})
</script>

<template>
  <div>
    <h2>{{ fullName }}</h2>
    <p>Completed: {{ completedTodos.length }}</p>
    <p>Remaining: {{ remainingTodos.length }}</p>
  </div>
</template>
```

## Watchers

Watch reactive data and perform side effects:

```vue
<script setup>
import { ref, watch, watchEffect } from 'vue'

const count = ref(0)
const message = ref('')

// Watch a single source
watch(count, (newValue, oldValue) => {
  console.log(`Count changed from ${oldValue} to ${newValue}`)
})

// Watch multiple sources
watch([count, message], ([newCount, newMessage], [oldCount, oldMessage]) => {
  console.log('Multiple values changed')
})

// Watch with options
watch(count, (newValue) => {
  // This will run immediately and on every change
  console.log('Count is:', newValue)
}, { immediate: true })

// watchEffect - automatically tracks dependencies
watchEffect(() => {
  // This will run whenever count or message changes
  console.log(`Count: ${count.value}, Message: ${message.value}`)
})

// watchEffect with cleanup
const stopWatcher = watchEffect((onInvalidate) => {
  // Setup
  const timer = setInterval(() => {
    console.log('Timer tick')
  }, 1000)
  
  // Cleanup function
  onInvalidate(() => {
    clearInterval(timer)
  })
})

// Stop the watcher when needed
// stopWatcher()
</script>
```

## Lifecycle Hooks

Use lifecycle hooks directly in setup:

```vue
<script setup>
import { 
  ref, 
  onMounted, 
  onUpdated, 
  onUnmounted,
  onBeforeMount,
  onBeforeUpdate,
  onBeforeUnmount
} from 'vue'

const data = ref(null)
const error = ref(null)

onBeforeMount(() => {
  console.log('Component is about to mount')
})

onMounted(async () => {
  console.log('Component mounted')
  
  try {
    // Fetch data when component mounts
    const response = await fetch('/api/data')
    data.value = await response.json()
  } catch (err) {
    error.value = err.message
  }
})

onBeforeUpdate(() => {
  console.log('Component is about to update')
})

onUpdated(() => {
  console.log('Component updated')
})

onBeforeUnmount(() => {
  console.log('Component is about to unmount')
  // Cleanup subscriptions, timers, etc.
})

onUnmounted(() => {
  console.log('Component unmounted')
})
</script>
```

## Composables - Reusable Logic

Create reusable stateful logic with composables:

```javascript
// composables/useCounter.js
import { ref, computed } from 'vue'

export function useCounter(initialValue = 0) {
  const count = ref(initialValue)
  
  const increment = () => count.value++
  const decrement = () => count.value--
  const reset = () => count.value = initialValue
  
  const isEven = computed(() => count.value % 2 === 0)
  const isPositive = computed(() => count.value > 0)
  
  return {
    count,
    increment,
    decrement,
    reset,
    isEven,
    isPositive
  }
}
```

```javascript
// composables/useFetch.js
import { ref, watchEffect } from 'vue'

export function useFetch(url) {
  const data = ref(null)
  const error = ref(null)
  const loading = ref(false)
  
  const fetchData = async () => {
    loading.value = true
    error.value = null
    
    try {
      const response = await fetch(url.value || url)
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`)
      }
      data.value = await response.json()
    } catch (err) {
      error.value = err.message
    } finally {
      loading.value = false
    }
  }
  
  // If url is reactive, refetch when it changes
  if (ref(url)) {
    watchEffect(fetchData)
  } else {
    fetchData()
  }
  
  return { data, error, loading, refetch: fetchData }
}
```

Using composables in components:

```vue
<script setup>
import { useCounter } from './composables/useCounter'
import { useFetch } from './composables/useFetch'

// Use counter composable
const { count, increment, decrement, isEven } = useCounter(10)

// Use fetch composable
const { data: users, loading, error } = useFetch('/api/users')
</script>

<template>
  <div>
    <div>
      <p>Count: {{ count }}</p>
      <p>Is even: {{ isEven }}</p>
      <button @click="increment">+</button>
      <button @click="decrement">-</button>
    </div>
    
    <div v-if="loading">Loading users...</div>
    <div v-else-if="error">Error: {{ error }}</div>
    <ul v-else>
      <li v-for="user in users" :key="user.id">
        {{ user.name }}
      </li>
    </ul>
  </div>
</template>
```

## TypeScript Support

The Composition API has excellent TypeScript support:

```vue
<script setup lang="ts">
import { ref, computed, PropType } from 'vue'

interface User {
  id: number
  name: string
  email: string
  role: 'admin' | 'user'
}

interface Todo {
  id: number
  text: string
  done: boolean
  assignee?: User
}

// Props with types
interface Props {
  initialTodos?: Todo[]
  currentUser: User
}

const props = withDefaults(defineProps<Props>(), {
  initialTodos: () => []
})

// Emits with types
interface Emits {
  todoAdded: [todo: Todo]
  todoCompleted: [id: number]
}

const emit = defineEmits<Emits>()

// Reactive data with types
const todos = ref<Todo[]>(props.initialTodos)
const newTodoText = ref<string>('')

// Computed with inferred types
const completedTodos = computed(() => 
  todos.value.filter(todo => todo.done)
)

const remainingCount = computed<number>(() => 
  todos.value.length - completedTodos.value.length
)

// Methods with types
const addTodo = (): void => {
  if (!newTodoText.value.trim()) return
  
  const newTodo: Todo = {
    id: Date.now(),
    text: newTodoText.value,
    done: false,
    assignee: props.currentUser
  }
  
  todos.value.push(newTodo)
  emit('todoAdded', newTodo)
  newTodoText.value = ''
}

const toggleTodo = (id: number): void => {
  const todo = todos.value.find(t => t.id === id)
  if (todo) {
    todo.done = !todo.done
    if (todo.done) {
      emit('todoCompleted', id)
    }
  }
}
</script>
```

## Advanced Patterns

### Provide/Inject

Share data across component tree without prop drilling:

```vue
<!-- Parent Component -->
<script setup>
import { provide, ref } from 'vue'

const theme = ref('dark')
const user = ref({ name: 'John', role: 'admin' })

// Provide values to descendants
provide('theme', theme)
provide('user', user)

const toggleTheme = () => {
  theme.value = theme.value === 'dark' ? 'light' : 'dark'
}
</script>
```

```vue
<!-- Child Component (any level deep) -->
<script setup>
import { inject } from 'vue'

// Inject values from ancestors
const theme = inject('theme')
const user = inject('user')

// With default values
const settings = inject('settings', { notifications: true })
</script>

<template>
  <div :class="theme">
    <h1>Welcome, {{ user.name }}!</h1>
  </div>
</template>
```

### Template Refs

Access DOM elements or component instances:

```vue
<script setup>
import { ref, onMounted } from 'vue'

// Template ref for DOM element
const inputRef = ref<HTMLInputElement>()

// Template ref for component
const childComponentRef = ref()

onMounted(() => {
  // Focus input when mounted
  inputRef.value?.focus()
  
  // Call method on child component
  childComponentRef.value?.someMethod()
})
</script>

<template>
  <div>
    <input ref="inputRef" type="text" />
    <ChildComponent ref="childComponentRef" />
  </div>
</template>
```

## Best Practices

1. **Use `<script setup>`** - Cleaner syntax and better performance
2. **Prefer `ref()` for primitives** - Use `reactive()` for objects
3. **Create composables** - Extract and reuse common logic
4. **Use TypeScript** - Better development experience
5. **Keep setup function organized** - Group related logic together
6. **Use computed for derived state** - Instead of methods for calculations
7. **Clean up side effects** - Use `onUnmounted` or `watchEffect` cleanup

## Migration from Options API

```vue
<!-- Options API -->
<script>
export default {
  data() {
    return {
      count: 0,
      message: 'Hello'
    }
  },
  computed: {
    doubleCount() {
      return this.count * 2
    }
  },
  methods: {
    increment() {
      this.count++
    }
  },
  mounted() {
    console.log('Component mounted')
  }
}
</script>
```

```vue
<!-- Composition API -->
<script setup>
import { ref, computed, onMounted } from 'vue'

const count = ref(0)
const message = ref('Hello')

const doubleCount = computed(() => count.value * 2)

const increment = () => count.value++

onMounted(() => {
  console.log('Component mounted')
})
</script>
```

The Composition API unlocks new possibilities for organizing and reusing logic in Vue applications. Start small, experiment with composables, and gradually adopt this powerful pattern in your projects! 🚀
