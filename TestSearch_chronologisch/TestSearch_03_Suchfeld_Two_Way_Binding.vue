<script setup lang="ts">
import { ref } from 'vue';
const titel = ref<string>('repo')
const repoName = ref<string>('Academy')
const input = ref<string>('')

setTimeout(()=> {
        console.log("Change repoName")
        repoName.value = 'Academy Live';
        titel.value = 'foundRepo';
    }, 4000)

</script>
<template>
    <h2 v-bind:class="titel">Suche im Repository {{ repoName }} nach {{ input }}</h2>
    <el-input v-model="input" style="width: 240px" placeholder="Suchbegriff"/>

    <!--<h2>Suche im Repository {{ (repoName.length > 0) ? repoName : 'Cound not found' }}</h2>-->
</template>
<style scoped>
.repo {
    color: black
}
.foundRepo {
    color: coral
}
.notFoundRepo {
    color: blue
}
</style>