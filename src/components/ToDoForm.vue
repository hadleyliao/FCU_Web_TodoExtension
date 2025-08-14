<template>
  <form @submit.prevent="onSubmit">
    <label for="new-todo-input">
      What needs to be done?
    </label>
    <input
      type="text"
      id="new-todo-input"
      name="new-todo"
      autocomplete="off"
      v-model.lazy.trim="label"
    />
    <button type="submit">
      Add
    </button>
  </form>
</template>

<script>
export default {
  name: 'ToDoForm',
  data() {
    return {
      label: ''
    };
  },
  methods: {
    onSubmit() {
      if (this.label === '') {
        return;
      }
      this.$emit('item-added', this.label);
      this.label = '';
    }
  }
};
</script>