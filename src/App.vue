<script setup>
import { ref } from 'vue'
import HelloCard from './components/HelloCard.vue'

<HelloCard title="Salom Vue!" />
</script>


<template>
	<div>
		<p>Son: {{ son }}</p>
		<button @click="oshirish">Oshirish</button>
	</div>
</template>
