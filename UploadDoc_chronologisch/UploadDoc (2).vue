<script setup lang="ts">
import '../jsLocales/all_locales'
import { ref } from 'vue';
import { ixService, logger, text } from '@elo/elo-base-lib';
import { EditInfoC, LockC } from '@elo/ix-client-typescript';

const repoName = ref<string | undefined>('')
const hello = ref<string>('')

async function setRepoValues() {
  try {
    logger.info('setRepoValue')
    const sord = await ixService.callIxEndpoint('checkoutSord', {
      objId: '1',
      editInfoZ: EditInfoC.mbSord,
      lockZ: LockC.NO
    })
    repoName.value = sord.sord!.name
    hello.value = text.getText('ACADEMY.TRAINING.UPLOADDOC.HELLO')


  } catch (error) {
    logger.error('Failed to set repo values ', error)
  }
}

setRepoValues()

</script>
<template>
  <h2>{{ hello }} in ELO Repository {{ repoName }}</h2>
</template>
<style scoped></style>
