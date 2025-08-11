<template>
  <div id="app">
    <task v-bind:tasks="tasks" @update-tasks="updateTasks"></task>
  </div>
</template>

<script>
import Task from "./components/Task.vue";

export default {
  name: "App",
  components: { Task },
  data() {
    return {
      tasks: JSON.parse(localStorage.getItem("tasks")) || [],
    };
  },
  methods: {
    updateTasks(updatedTasks) {
      this.tasks = updatedTasks;
      localStorage.setItem("tasks", JSON.stringify(this.tasks));
    },
  },
};
</script>
