<script setup lang="ts">
let repositoryName: string = 'unknown'
let foundRepositoryName: string = 'repNameError' //repName

function setRepositoryName(): void {
    const result = true;
    if (result) {
        repositoryName = 'Academy'
        foundRepositoryName = 'repName'
    }
}

setRepositoryName();
</script>
<template>
    <h3 v-bind:class="foundRepositoryName">Suche im Repository {{ repositoryName }}</h3>
</template>
<style scoped>
.repName {
    color: coral;
}
.repNameError {
    color: blue
}
</style>