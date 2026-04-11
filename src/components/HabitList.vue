<script setup>
import HabitItem from './HabitItem.vue'
    defineProps({
        habits: Array
    })

const emit = defineEmits(['toggle', 'delete'])
</script>

<template>
<ul>
    <HabitItem
    v-for = "item in habits"
    :key = "item.id"
    :item = "item"
    @toggle = "emit('toggle', $event)"
    @delete = "emit('delete', $event)"
    />
</ul>
</template>

<style scoped>
ul{
    list-style: none;
    padding: 0;
}
</style>