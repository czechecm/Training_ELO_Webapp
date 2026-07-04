<script setup lang="ts">
let repoName:string = ''

function setRepoName(): void {
    //Logik zum Reponame lesen
    repoName = ''
}

setRepoName()
</script>
<template>
    <h2>Suche im Repository {{ repoName }}</h2>
    <h2>Suche im Repository {{ (repoName.length > 0) ? repoName : 'Cound not found' }}</h2>
</template>
<style scoped>

</style>