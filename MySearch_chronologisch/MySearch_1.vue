<script setup lang="ts">
let repositoryName: string = 'unknown' 

function setRepositoryName(): void {
    repositoryName = "Academy";
}

setRepositoryName();

</script>
<template>
    <h3>Suche im Repository {{ repositoryName }}</h3>
</template>
<style scoped>
h3 {
    color: coral;
}
</style>