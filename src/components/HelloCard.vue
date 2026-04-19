<template>
	<div>
		<h1>{{ title }}</h1>
		<button @click="count++">Clicked: {{ count }}</button>
	</div>
</template>

<script setup>


import { ref } from 'vue'

defineProps({ title: String })
const count = ref(0)
</script>
