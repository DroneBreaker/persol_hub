<template>
    <section class="bg-slate-400 h-screen">
      <AppHeader />
      
        <div class="max-w-7xl mx-auto py-4 sm:px-6 lg:px-2">
            <h1 class="text-gray-900 font-bold text-lg">Persol Group In-House Apps</h1>
            <p class="text-gray-900 text-md">Select an application to launch.</p>
        </div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-2 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
            <div class="shrink-0 -mx-4 sm:-mx-6 lg:-mx-2">
                <SearchBar
                    @input="searchQuery = $event.target.value"
                    @submit.prevent
                />
            </div>

            <!-- Category pills -->
            <div class="flex flex-wrap items-center gap-6" role="group" aria-label="Filter apps by category">
                <button
                    v-for="category in categories"
                    :key="category"
                    type="button"
                    @click="selectedCategory = category"
                    :class="[
                        'px-4 py-1.5 rounded-full text-sm font-medium transition-colors duration-150 cursor-pointer',
                        selectedCategory === category
                            ? 'bg-slate-900 text-white shadow-xs'
                            : 'bg-white text-slate-700 border border-slate-200 hover:bg-slate-100'
                    ]"
                >
                    {{ category }}
                </button>
            </div>
        </div>
    </section>
</template>

<script setup>
/**
 * IMPORTS
*/
  import { ref } from 'vue';
  import AppHeader from '../components/AppHeader.vue';
  import SearchBar from '../components/SearchBar.vue';

/**
 * STATE
*/
  const searchQuery = ref('');
  const selectedCategory = ref('All');
  const categories = ['All', 'HR', 'Finance', 'IT', 'Sales'];
</script>