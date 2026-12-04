<template>
  <q-card style="width: 300vh">
    <q-card-section class="row items-center justify-between">
      <div class="text-h6">Remove user trees from the selected samples</div>
      <q-btn icon="close" flat round dense @click="$emit('close')" />
    </q-card-section>
    <q-card-section class="q-gutter-md">
      <q-select outlined v-model="user" label="Select user" :options="getTreesFrom" />
      <div v-if="user && userTreeCount > 0" class="bg-warning text-dark q-pa-md rounded-borders">
        <q-icon name="warning" color="negative" />
        {{ warningMessage }}
      </div>
      <div class="row justify-center">
        <q-btn :disable="user === ''" color="primary" @click="triggerConfirm(removeUserTrees)" label="Remove Trees" />
      </div>
    </q-card-section>
  </q-card>
  <q-dialog v-model="confirmActionDial">
    <ConfirmAction :parent-action="confirmActionCallback" :target-name="name" />
  </q-dialog>
</template>
<script lang="ts">
import { mapState } from 'pinia';
import { PropType, defineComponent } from 'vue';

import api from '../../api/backend-api';
import { sample_t } from '../../api/backend-types';
import { useProjectStore } from '../../pinia/modules/project';
import { notifyError, notifyMessage } from '../../utils/notify';
import ConfirmAction from '../shared/ConfirmAction.vue';

export default defineComponent({
  name: 'DeleteUserTreesDial',
  emits: ['userTreeDeleted'],
  components: { ConfirmAction },
  props: {
    selectedSamples: {
      type: Object as PropType<sample_t[]>,
      required: true,
    },
  },
  data() {
    const confirmActionCallback: CallableFunction = () => {};
    return {
      confirmActionCallback,
      confirmActionDial: false,
      user: '',
    };
  },
  computed: {
    ...mapState(useProjectStore, ['name']),
    getTreesFrom() {
      const treesFrom = this.selectedSamples.map((sample) => sample.treesFrom).reduce((a: string[], b: string[]) => [...a, ...b], []);
      return [...new Set(treesFrom)];
    },
    userTreeCount() {
      if (!this.user) return 0;
      let count = 0;
      for (const sample of this.selectedSamples) {
        if (sample.treeByUser && sample.treeByUser[this.user]) {
          count += sample.treeByUser[this.user];
        }
      }
      return count;
    },
    warningMessage() {
      const plural = this.userTreeCount > 1 ? 's' : '';
      return this.$t('projectOptions.deleteUserTreesWarning', {
        count: this.userTreeCount,
        plural,
        user: this.user,
      });
    },
  },
  methods: {
    removeUserTrees() {
      for (const sample of this.selectedSamples) {
        api
          .deleteUserTrees(this.name, sample.sampleName, this.user)
          .then(() => {
             this.$emit('userTreeDeleted')
            notifyMessage({ message: `${this.user} trees are removed successfully` });
          })
          .catch((error) => {
            notifyError({ error, caller: 'removeUserTrees' });
          });
      }
    },
    triggerConfirm(method: CallableFunction) {
      if (this.getTreesFrom.length === 1) {
        notifyMessage({ message: `If you delete the trees of ${this.user}, you will have an empty sample`, type: 'warning', position: 'top' });
      }
      this.confirmActionCallback = method;
      this.confirmActionDial = true;
    },
  },
});
</script>
