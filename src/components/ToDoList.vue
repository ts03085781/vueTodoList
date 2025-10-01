<script setup>
import Modal from './Modal.vue';
import { ref, reactive, computed, onMounted, onUnmounted } from 'vue';

const todoList = reactive([]);
const todo = ref('');
const isModalOpen = ref(false);
const editTodoIndex = ref(null);
const editTodoValue = ref('');
const isAddModalOpen = ref(false);

const addTodo = () => {
  todoList.push(todo.value);
  todo.value = '';
  isAddModalOpen.value = false;
};

const removeTodo = index => {
  todoList.splice(index, 1);
};

const editTodo = index => {
  editTodoIndex.value = index;
  isModalOpen.value = true;
};

const handleEditTodo = () => {
  todoList[editTodoIndex.value] = editTodoValue.value;
  isModalOpen.value = false;
};

onMounted(() => {
  todoList = JSON.parse(localStorage.getItem('todoList')) || [];
});

onUnmounted(() => {
  localStorage.setItem('todoList', JSON.stringify(todoList));
});
</script>

<template>
  <div class="bg-zinc-900/90 shadow-xl p-8 rounded-2xl w-[500px] max-w-[500px]">
    <h1 class="text-2xl font-bold mb-4">ToDoList</h1>

    <ul class="mb-4">
      <li
        class="flex flex-col bg-zinc-800 p-2 rounded-md mb-4"
        v-for="(todo, index) in todoList"
        :key="index"
      >
        <p class="mb-4 text-left">{{ todo }}</p>
        <div class="flex items-center gap-2 self-end">
          <button
            class="bg-red-500 hover:bg-red-400 cursor-pointer text-white p-2 rounded-md"
            @click="removeTodo(index)"
          >
            Remove
          </button>
          <button
            class="bg-blue-500 hover:bg-blue-400 cursor-pointer text-white p-2 rounded-md"
            @click="editTodo(index)"
          >
            Edit
          </button>
        </div>
      </li>
    </ul>

    <button
      class="bg-zinc-800 hover:bg-zinc-700 cursor-pointer hover:border-zinc-200 text-white p-2 rounded-md ml-2"
      @click="isAddModalOpen = true"
    >
      {{ todoList.length ? 'Add Todo' : 'Add First Todo' }}
    </button>
  </div>
  <Modal :isOpen="isModalOpen" @close="isModalOpen = false">
    <div class="flex flex-col items-center">
      <h2>Edit Todo</h2>
      <textarea
        name="editTodoValue"
        class="border border-gray-200 p-2 rounded-md mb-4 w-full"
        type="textarea"
        v-model="editTodoValue"
      />
      <button
        class="bg-blue-500 hover:bg-blue-400 cursor-pointer text-white p-2 rounded-md"
        @click="handleEditTodo"
      >
        Edit
      </button>
    </div>
  </Modal>

  <Modal :isOpen="isAddModalOpen" @close="isAddModalOpen = false">
    <div class="flex items-center gap-2 mb-4">
      <textarea
        name="todo"
        placeholder="Add a new todo"
        type="textarea"
        v-model="todo"
        @keyup.enter="addTodo"
        class="bg-zinc-700 text-white p-2 rounded-md"
      />
      <button
        class="bg-zinc-800 hover:bg-zinc-700 cursor-pointer hover:border-zinc-200 text-white p-2 rounded-md ml-2"
        @click="addTodo"
      >
        Add
      </button>
    </div>
  </Modal>
</template>

<style scoped></style>
