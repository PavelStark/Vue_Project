<template>
  <div class="container">
    <div class="task">
      <!-- title -->
      <div class="title">
        <h1> To Do List</h1>
      </div>
      <!-- form -->
      <div class="form">
        <input
          type="text"
          placeholder="New Task"
          v-model="newTask"
          @keyup.enter="addTask"
        />
        <button @click="addTask"><i class="fas fa-plus"></i></button>
      </div>
      <!-- task lists -->
      <div class="taskItems">
        <ul>
          <task-item
            v-for="(task, index) in localTasks"
            :key="task.id"
            :task="task"
            @remove="removeTask(index)"
            @complete="completeTask(task)"
          ></task-item>
        </ul>
      </div>
      <!-- buttons -->
      <div class="clearBtns">
        <button @click="clearCompleted">Clear completed</button>
        <button @click="clearAll">Clear all</button>
      </div>
      <!-- pending task -->
      <div class="pendingTasks">
        <span>Pending Tasks: {{ incomplete }}</span>
      </div>
    </div>
  </div>
</template>

<script>
import TaskItem from "./Task-item";

export default {
  name: "Task",
  props: ["tasks"],
  components: { TaskItem },
  data() {
    return {
      newTask: "",
      localTasks: JSON.parse(JSON.stringify(this.tasks)), // Kopie
    };
  },
  computed: {
    incomplete() {
      return this.localTasks.filter((t) => !t.completed).length;
    },
  },
  methods: {
    emitUpdate() {
      this.$emit("update-tasks", this.localTasks);
    },
    addTask() {
      if (this.newTask) {
        this.localTasks.push({
          id: Date.now(),
          title: this.newTask,
          completed: false,
        });
        this.newTask = "";
        this.emitUpdate();
      }
    },
    clearCompleted() {
      this.localTasks = this.localTasks.filter((t) => !t.completed);
      this.emitUpdate();
    },
    clearAll() {
      this.localTasks = [];
      this.emitUpdate();
    },
    completeTask(task) {
      task.completed = !task.completed;
      this.emitUpdate();
    },
    removeTask(index) {
      this.localTasks.splice(index, 1);
      this.emitUpdate();
    },
  },
};
</script>
