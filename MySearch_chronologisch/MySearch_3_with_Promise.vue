<script setup lang="ts">
import { ref } from 'vue';
const archiveName = ref<string>('unknown') 

let repositoryName: string = 'unknown'
let foundRepositoryName: string = 'repNameError' //repName

function setRepositoryName(): void {
    const result = true;
    if (result) {
        repositoryName = 'Academy'
        foundRepositoryName = 'repName'
    }
}

const repName: Promise<string> = new Promise((resolve, error) => {
    setTimeout(() => {
        let result = true;
        if (result) {
            let repoName = "Academy";
            resolve(repoName);
        }
    }, 2000);
});

//setRepositoryName();
repName
.then((repoName) => {
    console.log("Repository name: " + repoName);
    repositoryName = repoName;
    archiveName.value = repoName;
})
</script>
<template>
    <h3 v-bind:class="foundRepositoryName">Search in Repository {{ repositoryName }} and now {{ archiveName }}</h3>
</template>
<style scoped>
.repName {
    color: coral;
}
.repNameError {
    color: blue
}
</style>