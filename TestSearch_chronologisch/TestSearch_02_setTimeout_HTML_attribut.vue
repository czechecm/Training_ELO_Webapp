<script setup lang="ts">
import { ref } from 'vue';
//let repoName:string = ''
let titel: string = 'repo'
const repoName = ref<string>('')

function setRepoName(): void {
    //Logik zum Reponame lesen
    repoName.value = '--Academy--'
}
setRepoName()

/*new Promise((resolve, reject)=> {
    setTimeout(()=> {
        console.log("Change repoName")
        repoName.value = 'Academy';
    }, 4000)
});*/

setTimeout(()=> {
        console.log("Change repoName")
        //repoName.value = 'Academy';
        titel = 'foundRepo';
    }, 4000)

</script>
<template>
    <h2 v-bind:class="titel">Suche im Repository {{ repoName }}</h2>

    <h2>Suche im Repository {{ (repoName.length > 0) ? repoName : 'Cound not found' }}</h2>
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