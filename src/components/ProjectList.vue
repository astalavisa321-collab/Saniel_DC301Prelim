<template>
  <div>
    <h2>Projects</h2>

    <p><strong>Employee:</strong> {{ employee.name }}</p>

    <ul>
      <li v-for="(project, index) in projects" :key="index">
        {{ project }}
      </li>
    </ul>
  </div>
</template>

<script setup>
defineProps({
  employee: Object,
  projects: Array
})
</script>
