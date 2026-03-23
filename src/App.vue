<script setup>
  import { ref, watch, onMounted } from 'vue'

  const newHabit = ref('')
  const habits = ref([
    { id: 1, name: '水を飲む', completed: false }, 
    { id: 2, name: '読書10分', completed: false }, 
    { id: 3, name: '筋トレ', completed: false}
    ])

  const addHabit = () =>{
    const trimmedHabit = newHabit.value.trim()

    if(!trimmedHabit) return
    
    habits.value.push({
      id: Date.now(),
      name: trimmedHabit,
      completed: false
    })
    newHabit.value = ''
  }

  const toggleHabit =(id) =>{
    const habit = habits.value.find(item => item.id === id)

    if (!habit) return
    habit.completed = !habit.completed
  }

   const deleteHabit = (id) =>{
    habits.value = habits.value.filter(item => item.id !== id)
  }
 
  onMounted(() => {
    const savedHabits = localStorage.getItem('habits')

    if (savedHabits) {
      habits.value = JSON.parse(savedHabits)
    }
  })

  watch(
    habits, 
    (newHabits) =>{
    localStorage.setItem('habits', JSON.stringify(newHabits))
    },
    {deep: true}
  )

</script>

<template>
  <div class="container">
  <h1>習慣トラッカー</h1>

  <div class="input-area">
    <input
      v-model="newHabit"
      type="text"
      placeholder="習慣を入力する"
      @keyup.enter="addHabit"
    />
    <button @click="addHabit">追加</button>
  </div>

  <ul>
    <li
      v-for="item in habits"
      :key="item.id"
      :class="{ 'completed-item': item.completed }"
    >
      <span class="habit-name"
        :class="{ done: item.completed }"
      >
        {{ item.name }}
      </span>

      <div class="buttons">
        <button 
          :class="{ completedBtn: item.completed }"
          @click="toggleHabit(item.id)"
        >
          {{ item.completed ? '戻す' : '完了' }}
        </button>
        <button class="delete" @click="deleteHabit(item.id)">
          削除
        </button>
      </div>
    </li>
  </ul>
</div>
</template>
<style>
body {
  background: #f5f5f5;
  font-family: Arial, sans-serif;
}

.container {
  max-width: 400px;
  margin: 40px auto;
  padding: 20px;
  background: white;
  border-radius: 10px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

h1 {
  text-align: center;
  margin-bottom: 20px;
}

.input-area {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

input {
  flex: 1;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 6px;
}

input:focus {
  outline: none;
  border-color: #4caf50;
  box-shadow: 0 0 0 3px rgba(76, 175, 80, 0.15);
}

button {
  padding: 6px 10px;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  background: #4caf50;
  color: white;
}

button:hover{
  opacity: 0.8;
}

button.delete {
  background: transparent;
  color: #f44336;
}

button.delete:hover {
  background: rgba(244, 67, 54, 0.08);
}

ul {
  list-style: none;
  padding: 0;
}

li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px;
  margin-bottom: 8px;
  background: #fafafa;
  border-radius: 6px;
  transition: 0.2s;
}

li:hover {
  background: #f0f0f0;
}

li.completed-item {
  background: #f1f1f1;
}

li.completed-item:hover {
  background: #ebebeb;
}

.habit-name {
  flex: 1;
}

.buttons {
  display: flex;
  gap: 5px;
}

.completedBtn {
   background: #ccc;
   color: #666;
}
.done {
  text-decoration: line-through;
  color: gray;
}
</style>
