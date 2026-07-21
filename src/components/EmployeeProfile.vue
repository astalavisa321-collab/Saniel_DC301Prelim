<template>
  <div class="profile">
    <h2>Employee Information</h2>

    <img :src="image" alt="Employee" width="250">

    <p><strong>Employee Name:</strong> {{ employee.name }}</p>
    <p><strong>Department:</strong> {{ employee.department }}</p>
    <p><strong>Position:</strong> {{ employee.position }}</p>
    <p><strong>Employee ID:</strong> {{ employee.id }}</p>
  </div>
</template>

<script setup>
defineProps({
  employee: Object,
  image: String
})
</script>
