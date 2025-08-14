<template>
  <div id="app">
    <h1>My To-Do List</h1>
    <to-do-form @item-added="addItem"></to-do-form>
    <h2 id="list-summary" ref="listSummary" tabindex="-1">{{ listSummary }}</h2>
    <ul>
      <li v-for="item in ToDoItems" :key="item.id">
        <to-do-item
          :label="item.label"
          :done="item.done"
          :id="item.id"
          @item-toggled="updateDoneStatus"
          @item-deleted="deleteItem"
          @item-edited="editItem"
        ></to-do-item>
      </li>
    </ul>
  </div>
</template>

<script>
import ToDoForm from './components/ToDoForm.vue';
import ToDoItem from './components/ToDoItem.vue';
import { nanoid } from 'nanoid';

export default {
  name: 'App',
  components: {
    ToDoForm,
    ToDoItem
  },
  data() {
    return {
      ToDoItems: [
        { id: "todo-" + nanoid(), label: "Learn Vue", done: false },
        { id: "todo-" + nanoid(), label: "Create a Vue project", done: true },
        { id: "todo-" + nanoid(), label: "Have a coffee", done: true },
        { id: "todo-" + nanoid(), label: "Tell the world", done: false },
      ]
    };
  },
  computed: {
    listSummary() {
      const finishedItems = this.ToDoItems.filter(item => item.done).length;
      return `${finishedItems} out of ${this.ToDoItems.length} items completed`;
    }
  },
  methods: {
    addItem(label) {
      this.ToDoItems.push({ id: "todo-" + nanoid(), label, done: false });
    },
    updateDoneStatus(id) {
      const item = this.ToDoItems.find(item => item.id === id);
      item.done = !item.done;
    },
    deleteItem(id) {
      this.ToDoItems = this.ToDoItems.filter(item => item.id !== id);
      this.$refs.listSummary.focus();
    },
    editItem({ id, newLabel }) {
      const item = this.ToDoItems.find(item => item.id === id);
      item.label = newLabel;
    }
  }
};
</script>

<style>
/* Add some basic styling */
</style>
