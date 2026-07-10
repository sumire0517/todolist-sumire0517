<script setup lang="ts">
import { ref } from 'vue'

interface Task { 
  name: string
  todo: boolean
} 

const tasks = ref<Task[]>([ 
  { name: '料理', todo: false }, 
  { name: '課題', todo: true } 
]) 

const newTaskName = ref('') 
const newTaskTodo = ref(false) 


const addTask = () => { 
    if (tasks.value.some((task) => task.name === newTaskName.value)) return
    if (newTaskName.value != '' && newTaskTodo.value !== undefined) {
        tasks.value.push({ name: newTaskName.value, todo: newTaskTodo.value }) 
        newTaskName.value = '' 
        newTaskTodo.value = false 
    }
} 

const deleteTask = (name: string, todo: boolean) => {
  tasks.value = tasks.value.filter((task) => task.name !== name)
  tasks.value.push({ name: name, todo: !todo })
}
</script>

<template>
    <label>
        名前
        <input v-model="newTaskName" type="text" />
    </label> 
  <button @click="addTask">追加</button>
  <div>ToDoList</div>
  <ul>
    <li v-for="task in tasks" :key="task.name">
      <div v-if="task.todo == false" > {{ task.name }}</div>
      <div v-if="task.todo == false"><button @click="deleteTask(task.name, task.todo)">完了</button></div>
    </li>
  </ul>

  <div>Done</div>
  <ul>
    <li v-for="task in tasks" :key="task.name">
      <div v-if="task.todo == true"> {{ task.name }}</div>
      
    </li>
  </ul>


</template>

<style></style>