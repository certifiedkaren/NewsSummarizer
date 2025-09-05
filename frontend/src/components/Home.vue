<script setup>
import { ref } from 'vue'
import Datepicker from 'vue3-datepicker'
const selected_date = ref(null)
const tabs = ['Search', 'Summarize']
const activeTab = ref('Search')
</script>

<template>
  <div class="min-h-screen text-white text-center">
    <h1 class="text-3xl pt-16">Find News Articles And Summarize</h1>
    <p class="text-lg pt-6">Summarize or find your desired web pages in seconds.</p>

    <div class="w-3/4 mx-auto">
      <div class="flex mx-auto mt-8 justify-center gap-2">
        <button
          v-for="tab in tabs"
          :key="tab"
          @click="activeTab = tab"
          :class="[
            'px-4 py-2 text-md font-medium focus:outline-none rounded-full transition-colors duration-200',
            activeTab === tab
              ? 'bg-purple-500 text-white'
              : 'bg-gray-700 text-gray-400 hover:bg-purple-500 hover:text-white',
          ]"
        >
          {{ tab }}
        </button>
      </div>

      <div class="mt-4 p-4 bg-[#1E1E1E] rounded-lg">
        <div v-if="activeTab === 'Search'">
          <!-- 
            add datepicker 
            -->
          <p class="text-purple-500 text-lg">Search for articles</p>
          <div class="flex justify-center items-center mt-4 gap-4">
            <label for="amount" class="text-white whitespace-nowrap">Amount:</label>
            <input
              type="number"
              id="amount"
              min="1"
              max="15"
              value="5"
              class="p-2 rounded bg-gray-700 text-white w-20"
            />

            <input
              type="text"
              placeholder="Search for news articles..."
              class="w-1/2 p-2 rounded bg-gray-700 text-white"
            />
          </div>
        </div>
        <div v-else-if="activeTab === 'Summarize'">
          <p class="text-white">This is the summarize page</p>
        </div>
      </div>
    </div>
  </div>
</template>
