<script setup>
    import { computed, ref } from 'vue'
    import StatBadge from './StatBadge.vue';

    const props = defineProps({
        nome: String,
        classe: String,
        nivel: Number,
        hp: Number,
        maxHp: Number,
        avatarUrl: String
    })

    const hpPercentage = computed(() =>(props.hp / props.maxHp) * 100)

    const hpBarColor = computed(() =>{
        if (hpPercentage.value > 60) return 'bg-green-50'
        if (hpPercentage.value > 30) return 'bg-yellow-500'    
    
    })
</script>

<template>
    <div class="max-w-sm mx-auto bg-gray-800 rounded-xl shadow-2xl overflow-hidden md:max-w-lg transition duration-500 hover:shadow-red-500/50">
        <div class="md:flex">
            <div class="md:shrink-0 p-6 flex flex-col items-center bg-gray-900">
                <img class="h-24 w-24 object-cover rounded-full border-4 border-red-500" :src="avatarUrl" :alt="`Avatar de ${nome}`">
                <div class="mt-4 text-center">
                    <div class="uppercase tracking-wider text-xl font-bold text-white">{{ nome }}</div>
                    <p class="text-sm text-red-400">{{ classe }} - Nível {{ nivel }}</p>
                </div>
            </div>

            <div class="p-6 flex-grow">
                <div class="mb-4">
                    <div class="flex justify-between text-sm font-medium text-gray-300">
                        <span>HP: {{ hp }} / {{ maxHp }}</span>
                        <span>{{ hpPercentage.toFixed(0) }}%</span>
                    </div>
                    <div class="w-full bg-gray-700 rounded-full h-3 mt-1">
                        <div 
                            class="h-3 rounded-full transition-all duration-500"
                            :class="hpBarColor"
                            :style="{ width: hpPercentage + '%' }"
                        ></div>
                    </div>
                </div>

                <div class="grid grid-cols-2 gap-4 mb-6">
                    <StatBadge label="Nivel" :value="nivel" color="green"/>
                    <StatBadge label="Classe" :value="classe" color="yellow" />
                </div>
            </div>
        </div>
    </div>
</template>