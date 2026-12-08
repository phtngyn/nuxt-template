<script setup lang="ts">
import { Button } from '@ui-sdk/vue/button'

const { x, y } = useMouse()
</script>

<template>
  <div class="p-4">
    <div>pos: {{ x }}, {{ y }}</div>
    <Button>Hello</Button>
  </div>
</template>
