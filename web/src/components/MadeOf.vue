<script setup lang="ts">
/** Which files of the repository a page is made of: for whoever wants to read on. */
defineProps<{ files: string[] }>()

const at = (file: string) =>
  `https://github.com/moostjs/atscript-java-demo/blob/main/src/main/${file.endsWith('.as') ? 'atscript' : 'java/com/example/teahouse'}/${file}`
</script>

<template>
  <p class="hint flex flex-wrap gap-x-$s">
    <span>Made of</span>
    <a v-for="file in files" :key="file" :href="at(file)" target="_blank" class="font-mono underline decoration-current/30">
      {{ file.split('/').pop() }}
    </a>
  </p>
</template>
