<template>
  <div :class="isDark ? 'bg-gray-900 text-white' : 'bg-white text-black'" class="p-6 min-h-screen">
    
    <h1 class="text-3xl font-bold text-center mb-4">
      Smart Portfolio Builder
    </h1>

    <!-- THEME -->
    <div class="flex justify-end mb-4">
      <button @click="toggleTheme" class="px-4 py-2 rounded bg-yellow-400 text-black font-semibold">
        {{ isDark ? "☀️" : "🌙" }}
      </button>
    </div>

    <div class="grid md:grid-cols-2 gap-6 max-w-6xl mx-auto">

      <!-- FORM -->
      <div :class="isDark ? 'bg-gray-800' : 'bg-gray-200'" class="p-4 border rounded-xl shadow">
        <h2 class="text-xl font-semibold mb-4">Enter Details</h2>

        <input v-model="name" class="w-full p-2 border mb-3 text-black rounded" placeholder="Your Name" />
        <textarea v-model="about" class="w-full p-2 border mb-3 text-black rounded" placeholder="About You"></textarea>

        <!-- CONTACT -->
        <div class="grid grid-cols-2 gap-3 mb-3">
          <input v-model="email" class="p-2 border text-black rounded" placeholder="Email" />
          <input v-model="phone" class="p-2 border text-black rounded" placeholder="Phone" />
        </div>

        <div class="grid grid-cols-2 gap-3 mb-3">
          <input v-model="linkedin" class="p-2 border text-black rounded" placeholder="LinkedIn URL" />
          <input v-model="education" class="p-2 border text-black rounded" placeholder="Education" />
        </div>

        <input v-model="skills" class="w-full p-2 border mb-3 text-black rounded" placeholder="Skills (comma separated)" />
        <textarea v-model="experience" class="w-full p-2 border mb-3 text-black rounded" placeholder="Experience"></textarea>

        <!-- IMAGE -->
        <input type="file" @change="uploadImage" class="mb-3" />

        <!-- PROJECT -->
        <input v-model="newProject" class="w-full p-2 border mb-2 text-black rounded" placeholder="Enter Project" />
        <button @click="addProject" class="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded w-full">
          Add Project
        </button>

        <ul class="mt-3">
          <li v-for="(project, index) in projects" :key="index"
            class="flex justify-between bg-gray-700 p-2 rounded mb-2">
            <span>{{ project }}</span>
            <button @click="removeProject(index)" class="text-red-400">❌</button>
          </li>
        </ul>

        <button @click="downloadPortfolio" class="bg-green-500 hover:bg-green-600 text-white px-4 py-2 rounded w-full mt-4">
          Download Portfolio
        </button>
      </div>

      <!-- PREVIEW -->
      <div :class="isDark ? 'bg-gray-800' : 'bg-gray-200'" class="p-4 border rounded-xl shadow">
        <h2 class="text-xl font-semibold mb-4">Live Preview</h2>

        <img v-if="imageUrl" :src="imageUrl"
          class="w-32 h-32 rounded-full mb-3 object-cover border-4 border-blue-500 shadow-lg" />

        <h3 class="text-2xl font-bold">{{ name || "Your Name" }}</h3>

        <!-- CONTACT -->
        <div class="mt-2 text-sm">
          <p v-if="email"><b>Email:</b> {{ email }}</p>
          <p v-if="phone"><b>Phone:</b> {{ phone }}</p>
          <p v-if="linkedin" class="text-blue-400"><b>LinkedIn:</b> {{ linkedin }}</p>
        </div>

        <!-- ABOUT -->
        <div class="mt-3">
          <h4 class="font-semibold">About</h4>
          <p>{{ about || "About will appear here..." }}</p>
        </div>

        <!-- SKILLS -->
        <div class="mt-3">
          <h4 class="font-semibold mb-1">Skills</h4>
          <span v-for="(skill, index) in skillList" :key="index"
            class="bg-blue-500 px-2 py-1 rounded mr-2 text-sm">
            {{ skill }}
          </span>
        </div>

        <!-- EDUCATION -->
        <div class="mt-3" v-if="education">
          <h4 class="font-semibold">Education</h4>
          <p>{{ education }}</p>
        </div>

        <!-- EXPERIENCE -->
        <div class="mt-3" v-if="experience">
          <h4 class="font-semibold">Experience</h4>
          <p>{{ experience }}</p>
        </div>

        <!-- PROJECTS -->
        <div class="mt-4">
          <h4 class="text-lg font-semibold">Projects</h4>
          <ul class="mt-2">
            <li v-for="(project, index) in projects" :key="index"
              class="bg-gray-700 p-2 rounded mb-2">
              {{ project }}
            </li>
          </ul>
        </div>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const name = ref("")
const about = ref("")
const skills = ref("")
const email = ref("")
const phone = ref("")
const linkedin = ref("")
const education = ref("")
const experience = ref("")
const projects = ref([])
const newProject = ref("")
const imageUrl = ref("")

const isDark = ref(true)
function toggleTheme() {
  isDark.value = !isDark.value
}

const skillList = computed(() => {
  return skills.value.split(',').map(s => s.trim()).filter(Boolean)
})

function addProject() {
  if (newProject.value.trim()) {
    projects.value.push(newProject.value)
    newProject.value = ""
  }
}

function removeProject(index) {
  projects.value.splice(index, 1)
}

async function uploadImage(event) {
  const file = event.target.files[0]
  const formData = new FormData()
  formData.append("file", file)
  formData.append("upload_preset", "portfolio_upload")

  const res = await fetch("https://api.cloudinary.com/v1_1/dpzym97kp/image/upload", {
    method: "POST",
    body: formData
  })

  const data = await res.json()
  imageUrl.value = data.secure_url
}

function downloadPortfolio() {
  const htmlContent = `
  <html>
  <head>
    <title>${name.value}</title>
    <style>
      body { font-family: Arial; background:#f5f5f5; display:flex; justify-content:center; padding:40px; }
      .card { background:white; padding:30px; border-radius:10px; max-width:500px; width:100%; box-shadow:0 0 15px rgba(0,0,0,0.1);}
      img { width:120px; height:120px; border-radius:50%; margin-bottom:15px; }
      .skills span { background:#007bff; color:white; padding:5px 10px; margin:3px; border-radius:5px; font-size:12px;}
    </style>
  </head>
  <body>
    <div class="card">
      ${imageUrl.value ? `<img src="${imageUrl.value}" />` : ""}
      <h1>${name.value}</h1>

      <p><b>Email:</b> ${email.value}</p>
      <p><b>Phone:</b> ${phone.value}</p>
      <p><b>LinkedIn:</b> ${linkedin.value}</p>

      <h2>About</h2>
      <p>${about.value}</p>

      <h2>Skills</h2>
      <div class="skills">
        ${skills.value.split(',').map(s => `<span>${s.trim()}</span>`).join("")}
      </div>

      <h2>Education</h2>
      <p>${education.value}</p>

      <h2>Experience</h2>
      <p>${experience.value}</p>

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