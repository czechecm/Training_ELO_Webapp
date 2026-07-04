<script setup lang="ts">
import { ref, computed } from 'vue';
const titel = ref<string>('repo')
const repoName = ref<string>('Academy')
const input = ref<string>('')
const searchTextCount = ref<number>(0)
const limit: number = 10
const typeButton = ref<string>('success')


setTimeout(()=> {
        console.log("Change repoName")
        repoName.value = 'Academy Live';
        titel.value = 'foundRepo';
    }, 4000)

function startSearch():void {
    console.log("Suche wurde gestartet")
}

function inputChanged(event: any):void {
    console.log("Input Changed " + event);
    searchTextCount.value = event.length;
    if (event.length >= 10) {
        typeButton.value = 'danger'
    }
}

function clearSearch(event: any):void {
    typeButton.value = 'success'
    searchTextCount.value = 0
}

/*const searchTextCount = computed(()=> {
    return input.value.length
})*/

</script>
<template>
    <h2 v-bind:class="titel">Suche im Repository {{ repoName }}</h2>
    <h3><p>Suchbegriff: {{ input }}</p></h3>
    
    <el-input v-model="input" style="width: 240px" clearable placeholder="Suchbegriff"
        v-on:input="inputChanged" type="text" @clear="clearSearch"/>{{ searchTextCount }}/{{ limit }}
    
        <p></p>
    <el-button v-on:click="startSearch" v-bind:type="typeButton">Suche starten</el-button>
    <!--<el-button @click="startSearch" type="success">Suche starten</el-button>-->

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