<template>
  <q-card style="width: 300vh">
    <q-card-section class="row items-center justify-between">
      <div class="text-h6">Copy user trees to another user</div>
      <q-btn icon="close" flat round dense @click="$emit('close')" :disable="isProcessing" />
    </q-card-section>
    <q-card-section class="q-gutter-md">
      <div>
        <label class="text-subtitle2">From</label>
        <q-select outlined v-model="fromUser" label="Select user" :options="getTreesFrom" :disable="isProcessing" />
      </div>
      <div>
        <label class="text-subtitle2">To</label>
        <q-field outlined readonly :disable="isProcessing">
          <template v-slot:control>
            <div class="text-left">{{ toUser }}</div>
          </template>
        </q-field>
      </div>
      <div v-if="fromUser && fromUser !== toUser && overwriteCount > 0" class="bg-warning text-dark q-pa-md rounded-borders">

        <q-icon name="warning" color="negative" />
        {{ copyWarningMessage }}
      </div>
      <div v-if="fromUser === toUser && fromUser !== ''" class="bg-info text-white q-pa-md rounded-borders">
        <q-icon name="info" />
        Source and destination cannot be the same
      </div>
      <div v-if="isProcessing" class="row items-center justify-center q-pa-lg">
        <q-spinner size="40px" color="primary" />
        <div class="q-ml-md">
          <div class="text-subtitle1">Copying trees...</div>
          <div class="text-caption text-grey">This may take a few moments</div>
        </div>
      </div>
      <div v-else class="row justify-center">
        <q-btn 
          :disable="fromUser === '' || fromUser === toUser" 
          color="primary" 
          @click="copyUserTrees()" 
          label="Copy Trees" 
        />
      </div>
    </q-card-section>
  </q-card>
</template>

<script lang="ts">
import { mapState } from 'pinia';
import { PropType, defineComponent } from 'vue';

import api from '../../api/backend-api';
import { sample_t } from '../../api/backend-types';
import { useProjectStore } from '../../pinia/modules/project';
import { useUserStore } from '../../pinia/modules/user';
import { notifyError, notifyMessage } from '../../utils/notify';

export default defineComponent({
  name: 'CopyUserTreesDial',
  emits: ['userTreeCopied', 'close'],
  props: {
    selectedSamples: {
      type: Object as PropType<sample_t[]>,
      required: true,
    },
  },
  data() {
    return {
      fromUser: '',
      isProcessing: false,
      overwriteCount: 0,
    };
  },
  watch: {
    fromUser() {
      this.loadOverwriteCount();
    },
  },
  computed: {
    ...mapState(useProjectStore, ['name']),
    ...mapState(useUserStore, ['username']),
    getTreesFrom() {
      const treesFrom = this.selectedSamples.map((sample) => sample.treesFrom).reduce((a: string[], b: string[]) => [...a, ...b], []);
      return [...new Set(treesFrom)];
    },
    getToUsers() {
      const users = this.getTreesFrom;
      // Add current username if not already in the list
      if (this.username && !users.includes(this.username)) {
        return [...users, this.username];
      }
      return users;
    },
    toUser() {
      return this.username;
    },
    fromTreeCount() {
      if (!this.fromUser) return 0;
      let count = 0;
      for (const sample of this.selectedSamples) {
        if (sample.treeByUser && sample.treeByUser[this.fromUser]) {
          count += sample.treeByUser[this.fromUser];
        }
      }
      return count;
    },
    copyWarningMessage() {
      const plural = this.overwriteCount > 1 ? 's' : '';
      return this.$t('projectOptions.copyUserTreesWarning', {
        count: this.overwriteCount,
        plural,
        toUser: this.toUser,
      });
    },
  },
  methods: {
    loadOverwriteCount() {
      if (!this.fromUser || this.fromUser === this.toUser) {
        this.overwriteCount = 0;
        return;
      }
      const sampleNames = this.selectedSamples.map((sample) => sample.sampleName);
      const requestedFromUser = this.fromUser;
      api
        .countOverwrittenTrees(this.name, sampleNames, requestedFromUser, this.toUser)
        .then((response) => {
          if (requestedFromUser === this.fromUser) {
            this.overwriteCount = response.data.count;
          }
        })
        .catch((error) => {
          notifyError({ error, caller: 'countOverwrittenTrees' });
        });
    },

    copyUserTrees() {
      this.isProcessing = true;
      const sampleNames = this.selectedSamples.map((sample) => sample.sampleName);
      
      api
        .copyUserTrees(this.name, sampleNames, this.fromUser, this.username)
        .then(() => {
          this.isProcessing = false;
          this.$emit('userTreeCopied');
          notifyMessage({ message: `${this.fromTreeCount} trees from ${this.fromUser} copied to ${this.username}` });
        })
        .catch((error) => {
          this.isProcessing = false;
          notifyError({ error, caller: 'copyUserTrees' });
        });
    },
  },
});
</script>
