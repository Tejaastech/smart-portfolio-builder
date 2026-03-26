<template>
  <div :class="isDark ? 'bg-gray-900 text-white' : 'bg-white text-black'" class="p-6 min-h-screen">
    
    <h1 class="text-3xl font-bold text-center mb-4">
      Smart Portfolio Builder
    </h1>

    <!-- THEME SWITCH -->
    <div class="flex justify-end mb-4">
  <button 
    @click="toggleTheme"
    class="px-4 py-2 rounded bg-yellow-400 text-black font-semibold"
  >
    {{ isDark ? "☀️ Light" : "🌙 Dark" }}
  </button>
</div>

    <div class="grid md:grid-cols-2 gap-6 max-w-6xl mx-auto">

      <!-- FORM -->
      <div 
        :class="isDark ? 'bg-gray-800' : 'bg-gray-200'" 
        class="p-4 border rounded-xl shadow"
      >
        <h2 class="text-xl font-semibold mb-4">Enter Details</h2>

        <input 
          v-model="name" 
          class="w-full p-2 border mb-3 text-black rounded"
          placeholder="Your Name" 
        />

        <textarea 
          v-model="about" 
          class="w-full p-2 border mb-3 text-black rounded"
          placeholder="About You">
        </textarea>

        <input 
          v-model="skills" 
          class="w-full p-2 border text-black rounded"
          placeholder="Skills (comma separated)" 
        />

        <!-- PROJECT INPUT -->
        <div class="mt-4">
          <input 
            v-model="newProject"
            class="w-full p-2 border mb-2 text-black rounded"
            placeholder="Enter Project"
          />

          <button 
            @click="addProject"
            class="bg-blue-500 text-white px-4 py-2 rounded w-full"
          >
            Add Project
          </button>
        </div>

        <!-- PROJECT LIST -->
        <ul class="mt-3">
          <li 
            v-for="(project, index) in projects" 
            :key="index"
            class="flex justify-between bg-gray-700 p-2 rounded mb-2"
          >
            <span>{{ project }}</span>
            <button 
              @click="removeProject(index)"
              class="text-red-400"
            >
              ❌
            </button>
          </li>
        </ul>

        <!-- DOWNLOAD BUTTON -->
        <button 
          @click="downloadPortfolio"
          class="bg-green-500 text-white px-4 py-2 rounded w-full mt-4"
        >
          Download Portfolio
        </button>
      </div>

      <!-- PREVIEW -->
      <div 
        :class="isDark ? 'bg-gray-800' : 'bg-gray-200'" 
        class="p-4 border rounded-xl shadow"
      >
        <h2 class="text-xl font-semibold mb-4">Live Preview</h2>

        <h3 class="text-2xl font-bold">
          {{ name || "Your Name" }}
        </h3>

        <p class="mt-2">
          {{ about || "About will appear here..." }}
        </p>

        <p class="mt-2">
          {{ skills || "Skills will appear here..." }}
        </p>

        <!-- PROJECT PREVIEW -->
        <div class="mt-4">
          <h4 class="text-lg font-semibold">Projects</h4>

          <ul class="mt-2">
            <li 
              v-for="(project, index) in projects" 
              :key="index"
              class="bg-gray-700 p-2 rounded mb-2"
            >
              {{ project }}
            </li>
          </ul>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref("")
const about = ref("")
const skills = ref("")

const projects = ref([])
const newProject = ref("")

// THEME
const isDark = ref(true)

function toggleTheme() {
  isDark.value = !isDark.value
}

// PROJECT FUNCTIONS
function addProject() {
  if (newProject.value.trim() !== "") {
    projects.value.push(newProject.value)
    newProject.value = ""
  }
}

function removeProject(index) {
  projects.value.splice(index, 1)
}

// DOWNLOAD FUNCTION
function downloadPortfolio() {
  const htmlContent = `
  <html>
  <head>
    <title>${name.value}</title>
    <style>
      body { font-family: Arial; padding: 20px; }
      h1 { color: #333; }
      .section { margin-bottom: 20px; }
    </style>
  </head>
  <body>
    <h1>${name.value}</h1>

    <div class="section">
      <h2>About</h2>
      <p>${about.value}</p>
    </div>

    <div class="section">
      <h2>Skills</h2>
      <p>${skills.value}</p>
    </div>

    <div class="section">
      <h2>Projects</h2>
      <ul>
        ${projects.value.map(p => `<li>${p}</li>`).join("")}
      </ul>
    </div>
  </body>
  </html>
  `

  const blob = new Blob([htmlContent], { type: "text/html" })
  const link = document.createElement("a")

  link.href = URL.createObjectURL(blob)
  link.download = "portfolio.html"
  link.click()
}
</script>