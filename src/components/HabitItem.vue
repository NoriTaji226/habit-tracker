<script setup>
    defineProps({
        item: Object
    })

    const emit = defineEmits(['toggle', 'delete'])
</script>

<template>
    <li :class="{'completed-item': item.completed}">
        <span class="habit-name" :class="{done: item.completed}">
            {{ item.name }}
        </span>
        <div class="buttons">
            <button :class="{ completedBtn: item.completed }"
            @click="emit('toggle', item.id)"
            >
                {{ item.completed ? '戻す' : '完了' }}
            </button>
            <button class="delete"
            @click="emit('delete', item.id)"
            >
                削除
            </button>
        </div>
    </li>
</template>

<style scoped>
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

.completedBtn {
   background: #ccc;
   color: #666;
}
.done {
  text-decoration: line-through;
  color: gray;
}

</style>