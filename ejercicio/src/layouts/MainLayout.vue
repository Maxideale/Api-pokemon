<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated>
      <div class="flex items-center w-full">
        <q-btn flat round icon="menu" aria-label="Menu" @click="toggleLeftDrawer" />
        <div class="flex justify-between flex-grow items-center pr-4">
          <span class="text-2xl font-semibold">POKEMON</span>
          <span>Maximiliano Dealessandris</span>
        </div>
      </div>
    </q-header>

    <q-page-container> <router-view /> </q-page-container>
  </q-layout>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const leftDrawerOpen = ref(false);

function toggleLeftDrawer() {
  leftDrawerOpen.value = !leftDrawerOpen.value;
}
</script>
