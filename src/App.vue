<template>
  <div class="min-h-screen bg-gray-100 py-6 flex flex-col justify-center sm:py-12">
    <div class="relative py-3 sm:max-w-xl sm:mx-auto">
      <div class="absolute inset-0 bg-gradient-to-r from-cyan-400 to-light-blue-500 shadow-lg transform -skew-y-6 sm:skew-y-0 sm:-rotate-6 sm:rounded-3xl"></div>
      <div class="relative px-4 py-10 bg-white shadow-lg sm:rounded-3xl sm:p-20">
        <div class="max-w-md mx-auto">
          <div>
            <img src="/vite.svg" class="h-7 sm:h-8" alt="Vite logo" />
          </div>
          <div class="divide-y divide-gray-200">
            <div class="py-8 text-base leading-6 space-y-4 text-gray-700 sm:text-lg sm:leading-7">
              <h1 class="text-2xl font-bold text-gray-900 mb-4">
                Vue 3 + TypeScript + Tailwind CSS
              </h1>
              <p>项目已成功创建！包含以下特性：</p>
              <ul class="list-disc space-y-2 ml-4">
                <li>Vue 3 Composition API</li>
                <li>TypeScript 支持</li>
                <li>ESLint 代码检查</li>
                <li>Tailwind CSS 样式框架</li>
                <li>Vite 构建工具</li>
              </ul>
              <div class="pt-6">
                <button 
                  @click="count++"
                  class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded transition-colors"
                >
                  点击次数: {{ count }}
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const count = ref<number>(0)
</script>