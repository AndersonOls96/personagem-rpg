<script setup>
    import { computed } from 'vue';

    const props = defineProps({
        label:{
            type: String,
            required: true
        },
        value:{
            type: String,
            required: true
        },
        color: {
            type: String,
            validator: (value) => ['red', 'blue', 'green', 'yellow', 'purple'].includes(value)
        }
    })

    const colorMap = {
        red: 'bg-red-600 text-white',
        blue: 'bg-blue-600 text-white',
        green: 'bg-green-600 text-white',
        yellow: 'bg-yellow-400 text-gray-900',
        purple: 'bg-purple-600 text-white'

    }

    const colorClasses = computed(() => colorMap[props.color] || colorMap.blue)
</script>

<template>
    <div :class="[
        'flex flex-col items-center justify-center p-2 rounded-lg shadow-md transition-none duration-300 ease-in-out transform hover:scale-105', colorClasses
        ]"
    >
        <span class="text-xs font-semibold uppercase tracking-wider opacity-80">{{ label }}</span>
        <span class="text-2xl font-extrabold mt-1">{{ value }}</span>
    </div>
</template>