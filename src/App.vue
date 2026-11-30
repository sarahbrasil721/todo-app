<script setup lang="ts">

import { ref, computed, watch } from 'vue';

interface Task {
  id: number;
  text: string;
  done: boolean;
}


// NOVO: nome da "gaveta" onde as tarefas ficam guardadas no navegador
const STORAGE_KEY = 'todo-tasks';

// NOVO: lê as tarefas salvas. Se não houver nada (ou der erro), devolve lista vazia.
function loadTasks(): Task[] {
  try {
    const saved = localStorage.getItem(STORAGE_KEY);
    return saved ? JSON.parse(saved) : [];
  } catch {
    return [];
  }
}




const newTask = ref('');
// newTask = ref('') guarda o texto digitado no input.
// ATUALIZADO: a lista já nasce com o que estava salvo
const tasks = ref<Task[]>(loadTasks());




// ATUALIZADO: o próximo id continua a partir do maior id existente
// (antes começava sempre em 1, o que repetiria ids depois de recarregar)
let nextId = tasks.value.reduce((max, task) => Math.max(max, task.id), 0) + 1;

// NOVO: sempre que a lista mudar, salva no localStorage
watch(
  tasks,
  (newTasks) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(newTasks));
  },
  { deep: true },
);

const totalCount = computed(() => tasks.value.length);


 
const completedCount = computed(() => tasks.value.filter((task) => task.done).length);
 
const summary = computed(() => {
  if (totalCount.value === 0) return 'Nenhuma tarefa por enquanto';
  return `${completedCount.value} de ${totalCount.value} concluídas`;
});


function addTask() {
  const text = newTask.value.trim();
  if (text) {
    tasks.value.push({ id: nextId++, text, done: false });
    newTask.value = '';
  }
} 


function removeTask(id: number) {
  tasks.value = tasks.value.filter((task) => task.id !== id);
}
</script>




<template>
  <div class="todo-container">
    <h1>Minha ToDo List</h1>

    <div class="input-section">
      <input v-model="newTask" @keyup.enter="addTask" placeholder="Digite uma nova tarefa" />
      <button @click="addTask">Adicionar</button>
    </div> 
    

    <p class="summary">{{ summary }}</p>


    <ul>

      <li v-for="task in tasks" :key="task.id">

        <label class="task-label">
          <input type="checkbox" v-model="task.done" />

          <span :class="{ done: task.done }">{{ task.text }}</span>
        </label>
        <button @click="removeTask(task.id)">Remover</button>
      </li>
    </ul>
  </div>
</template>



<style scoped lang="css">



.todo-container {
  max-width: 400px;
  margin: 50px auto;
  font-family: Arial, sans-serif;
  text-align: center;
}
.input-section {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}
input {
  flex: 1;
  padding: 8px;
}
button {
  padding: 8px 12px;
  cursor: pointer;
}

.summary {
  color: #666;
  margin-bottom: 20px;
}

ul {
  list-style: none;
  padding: 0;
}
li {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
}


.task-label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.done {
  text-decoration: line-through;
  color: #999;
}
</style>