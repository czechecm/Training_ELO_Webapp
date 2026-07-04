<script setup lang="ts">
import { ref, computed } from 'vue';
const titel = ref<string>('repo')
const repoName = ref<string>('Academy')
const input = ref<string>('')
const searchTextCount = ref<number>(0)
const limit: number = 10
const typeButton = ref<string>('success')

const sortKey = ref<string>('')
const sortAsc = ref<boolean>(true)

interface User {
    id: number
    name: string,
}
type Sord = {
    id: number,
    name: string,
    owner: User
}
const searchResult = ref<Sord[]>([])


setTimeout(()=> {
        console.log("Change repoName")
        repoName.value = 'Academy Live';
        titel.value = 'foundRepo';
    }, 4000)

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

function startSearch():void {
    setTimeout(()=> {
        console.log("Suche wurde gestartet")
        searchResult.value?.push({id: 1, name: "document_1", owner: {id: 1, name: "benutzer_1"}})
        searchResult.value?.push({id: 2, name: "document_2", owner: {id: 2, name: "benutzer_2"}})
        searchResult.value?.push({id: 3, name: "document_3", owner: {id: 3, name: "benutzer_3"}})
    }, 2000)
}

const sortBy = (key: string) => {
    if (sortKey.value === key) {
        sortAsc.value = !sortAsc.value
    }  else {
    sortKey.value = key
    sortAsc.value = true
  }
}

//wird ausgelöst, wenn in der Funktion ref-Variablen benutzt werden
const filteredSords = computed(()=> {
    console.log("computed 2");
    if (input.value) {
        console.log("computed 3")
    }
    //let result: Sord[] = [...searchResult.value] //den Fehler anschauen
    let result: Sord[] = [...searchResult.value ?? []]
    return result
})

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
    <p></p>
    <div class="table-container">
    <table v-if="filteredSords.length > 0">
        <thead>
            <tr>
            <th @click="sortBy('id')">Id  <span v-if="sortKey === 'id'">{{ sortAsc ? '▲' : '▼' }}</span></th>
            <th>Name <span v-if="sortKey === 'name'">{{ sortAsc ? '▲' : '▼' }}</span></th>
            <th>Owner  <span v-if="sortKey === 'owner'">{{ sortAsc ? '▲' : '▼' }}</span></th>
            </tr>
        </thead>
        <tbody>
            <tr v-for="sord in filteredSords" :key="sord.id">
                <td>{{ sord.id}}</td>
                <td>{{ sord.name }}</td>
                <td>{{ sord.owner.name}}</td>
            </tr>
        </tbody>
    </table>
    <h3 v-else>Kein Ergebnis</h3>
    </div>

    <!--<h2>Suche im Repository {{ (repoName.length > 0) ? repoName : 'Cound not found' }}</h2>-->
</template>
<style scoped>
.table-container {
  font-family: sans-serif;
  max-width: 800px;
  margin: 20px auto;
}
table {
  width: 100%;
  border-collapse: collapse;
}
th, td {
  padding: 12px;
  border: 1px solid #ddd;
  text-align: left;
}
th {
  background-color: #f4f4f4;
  cursor: pointer;
  user-select: none;
}
th:hover {
  background-color: #e9e9e9;
}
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