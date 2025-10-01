<script setup>
const props = defineProps({
  isOpen: {
    type: Boolean,
    required: true,
  },
});

const emit = defineEmits(['close']);
</script>

<template>
  <teleport to="body">
    <div v-if="isOpen" class="fixed w-full h-full">
      <!-- overlay -->
      <div class="absolute top-0 left-0 w-full h-full bg-zinc-900/70" />
      <!-- modal -->
      <div
        class="absolute flex flex-col items-start top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 bg-zinc-900/90 p-4 rounded-md z-10"
      >
        <button
          class="self-end bg-zinc-800 hover:bg-zinc-700 cursor-pointer hover:border-zinc-200 text-white p-2 rounded-md ml-2"
          @click="emit('close')"
        >
          X
        </button>
        <slot />
      </div>
    </div>
  </teleport>
</template>

<style scoped></style>
