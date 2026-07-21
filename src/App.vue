<template>
  <div class="container">

    <h1>Employee Information System</h1>

    <EmployeeProfile
      :employee="employee"
      :image="employeeImage"
    />

    <h2>
      Employment Status:
      <span :class="employee.active ? 'active' : 'inactive'">
        {{ employee.active ? "Active" : "Inactive" }}
      </span>
    </h2>

    <h2>Completed Tasks: {{ completedTasks }}</h2>

    <button @click="completedTasks++">
      Complete Task
    </button>

    <button @click="undoTask">
      Undo Task
    </button>

    <ProjectList
      :employee="employee"
      :projects="projects"
    />

    <h2>
      Classification:
      {{ projects.length >= 5 ? "Senior Employee" : "Junior Employee" }}
    </h2>

  </div>
</template>

<script setup>
import EmployeeProfile from './components/EmployeeProfile.vue'
import ProjectList from './components/ProjectList.vue'

import employeeImage from './assets/employee.jpeg'

import { ref } from 'vue'

const completedTasks = ref(0)

function undoTask() {
  if (completedTasks.value > 0) {
    completedTasks.value--
  }
}

const employee = {
  name: "Dominggo Magdalena Concha",
  department: "Foreign Affairs",
  position: "Head Negotiator",
  id: "EMP-001",
  active: true
}

const projects = [
  "Payrolls Negotiation",
  "Terrorist Negotiation",
  "Hostage Negotation",
  "School Shooting Negotiation",
  "Organized Crime Negotation"
]
</script>
