<template>
  <div>
    <div v-if="!isEditing">
      <input
        type="checkbox"
        :id="id"
        :checked="isDone"
        @change="$emit('item-toggled', id)"
      />
      <label :for="id">{{ label }}</label>
      <div>
        <button type="button" @click="toggleEdit" ref="editButton">
          Edit
        </button>
        <button type="button" @click="$emit('item-deleted', id)">
          Delete
        </button>
      </div>
    </div>
    <to-do-item-edit-form
      v-else
      :id="id"
      :label="label"
      @item-edited="itemEdited"
      @edit-cancelled="editCancelled"
    ></to-do-item-edit-form>
  </div>
</template>

<script>
import ToDoItemEditForm from './ToDoItemEditForm.vue';

export default {
  name: 'ToDoItem',
  components: {
    ToDoItemEditForm
  },
  props: {
    label: {
      type: String,
      required: true
    },
    done: {
      type: Boolean,
      default: false
    },
    id: {
      type: String,
      required: true
    }
  },
  data() {
    return {
      isEditing: false,
      isDone: this.done
    };
  },
  methods: {
    toggleEdit() {
      this.isEditing = !this.isEditing;
    },
    itemEdited(newLabel) {
      this.$emit('item-edited', { id: this.id, newLabel });
      this.isEditing = false;
      this.focusEditButton();
    },
    editCancelled() {
      this.isEditing = false;
      this.focusEditButton();
    },
    focusEditButton() {
      this.$nextTick(() => {
        const editButton = this.$refs.editButton;
        editButton.focus();
      });
    }
  }
};
</script>