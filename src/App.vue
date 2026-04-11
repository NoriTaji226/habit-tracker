<script setup>
  import { ref, watch, onMounted } from 'vue'
  import HabitItem from './components/HabitItem.vue'
  import HabitList from './components/HabitList.vue'

  const newHabit = ref('')
  const habits = ref([
    { id: 1, name: '水を飲む', completed: false }, 
    { id: 2, name: '読書10分', completed: false }, 
    { id: 3, name: '筋トレ', completed: false}
    ])

  const addHabit = () => {
    const trimmedHabit = newHabit.value.trim()

    if(!trimmedHabit) return
    
    habits.value.push({
      id: Date.now(),
      name: trimmedHabit,
      completed: false
    })
    newHabit.value = ''
  }

  const toggleHabit =(id) => {
    const habit = habits.value.find(item => item.id === id)

    if (!habit) return
    habit.completed = !habit.completed
  }

   const deleteHabit = (id) => {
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
    (newHabits) => {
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
      <HabitList 
      :habits = "habits"
      @toggle="toggleHabit"
      @delete="deleteHabit"
      />
  </ul>

<!--  <ul>
      <HabitItem 
      v-for="item in habits" 
      :key="item.id"
      :item="item"
      @toggle="toggleHabit"
      @delete="deleteHabit"
      />
  </ul>
-->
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

ul {
  list-style: none;
  padding: 0;
}



</style>
