<template>
  <div class="row q-pa-md">
    <Breadcrumbs :height="30" :font-size="16" />
  </div>
  <div class="row q-pa-sm q-gutter-sm items-center">
    <q-space />
    <div class="col-auto">
      <q-separator vertical />
      <q-btn no-caps v-if="config === 'ud' && !blindAnnotationMode" color="primary" :label="$t('advancedFilter.validateAllTrees')" @click="validateAllTrees()">
        <q-tooltip>
          {{ $t('advancedFilter.validateAllTreesTooltip') }}
        </q-tooltip>
      </q-btn>
    </div>
    <div class="col-auto" v-if="isLoggedIn && !blindAnnotationMode">
      <q-separator vertical />
      <div class="row items-center q-gutter-sm no-wrap">
        <q-btn 
          no-caps
          :disable="!pendingModifications.size"
          color="primary"
          @click="saveAllTreesAs(username)"
        >
          <div class="row items-center no-wrap">
            <div class="text-center">{{ $t('advancedFilter.savePendingTrees') }}</div>
            <q-badge v-if="pendingModifications.size > 0" color="red" class="q-ml-sm" floating>
              {{ pendingModifications.size }}
            </q-badge>
          </div>
        </q-btn>

        <div v-if="collaborativeMode && isAdmin && hasGithubAccess && isSynchronized">
          <q-btn no-caps no-wrap color="primary" :disable="hasStagedByOthers" @click="stageAllTreesForUser(username)">
            <div class="row items-center no-wrap">
              <div class="text-center">Stage all</div>
              <q-badge v-if="stageableCount > 0 && stagedAllSampleName !== sampleName" color="red" class="q-ml-sm" floating>
                {{ stageableCount }}
              </q-badge>
            </div>
          </q-btn>
          <q-tooltip>{{ stageAllTooltip }}</q-tooltip>
        </div>
        <!-- <q-btn
          v-if="collaborativeMode && isAdmin && hasGithubAccess && isSynchronized"
          no-caps
          color="primary"
          @click="stageAllTreesForUser(username)"
        >
          Save & Stage all
          <q-tooltip>Stage all {{ username }} trees in this sample for next GitHub push</q-tooltip>
        </q-btn> -->
      </div>
    </div>
    <div class="col-auto">
      <q-btn 
        flat 
        color="primary" 
        :icon="showAdvancedFilters ? 'expand_less' : 'expand_more'"
        @click="toggleAdvancedFilters"
      >
        {{ $t('advancedFilter.filter') }}
      </q-btn>
    </div>
    <div class="col-auto" v-if="hasActiveFilters">
      <q-btn flat color="primary" icon="filter_alt_off" :label="$t('advancedFilter.clearAll')" @click="clearAll()" />
    </div>
  </div>
  <div class="q-pa-md" v-show="showAdvancedFilters">
    <div class="row q-gutter-sm items-center q-pb-md" style="flex-wrap: wrap;">
      <div class="col-12 col-sm-2">
        <q-input 
          v-model="textFilter" 
          :label="$t('advancedFilter.textFilter')" 
          outlined 
          dense 
          color="primary"
        ></q-input>
      </div>
      <div class="col-12 col-sm-auto">
        <q-input 
          v-model="sentIdFilter" 
          outlined 
          dense 
          :label="$t('advancedFilter.sentIdFilter')"
          clearable
        >
          <template v-slot:append v-if="sentIdFilter">
            <q-icon name="close" @click.stop="sentIdFilter = ''" class="cursor-pointer" />
          </template>
        </q-input>
      </div>
      <!-- Tags filter temporarily disabled (not reactive yet)
      <div class="col-12 col-sm-1">
        <q-select
          outlined
          dense
          v-model="selectedTags"
          use-chips
          multiple
          option-value="value"
          label="Tags"
          :options="userTags"
          emit-value
          @focus="getUsersTags()"
        >
          <template class="q-pa-md" v-slot:option="scope">
            <div class="row q-pa-xs">
              <q-chip v-bind="scope.itemProps" size="sm" :label="scope.opt.value" />
            </div>
            <q-separator />
          </template>
        </q-select>
      </div>
      -->
      <div class="col-12 col-sm-1">
        <q-select
          outlined
          dense
          v-model="order"
          :options="orderOptions"
          :label="$t('advancedFilter.orderLength')"
          @update:model-value="orderFilteredTrees(order)"
         />
      </div>
      <div class="col-12 col-sm-auto" v-if="isSynchronized">
        <q-checkbox v-model="filterNotStaged" label="Not staged" color="primary" />
      </div>
      <div class="col-12 col-sm-auto" v-if="isSynchronized">
        <q-checkbox v-model="filterNotPushed" label="Not pushed" color="primary" />
      </div>
    </div>
      <div v-show="showAdvancedFilters" v-for="(filter, index) in listFilters" :key="index" class="advanced-filter-row q-pt-md">
        <div class="row q-gutter-md q-pt-md items-center">
          <div class="col-12 col-md-2">
            <q-select
              outlined
              dense
              v-model="filter.setUsers"
              multiple
              :options="userIds"
              use-chips
              stack-label
              :label="$t('advancedFilter.users')"
            />
        </div>
        <q-btn-dropdown outline split color="primary" :label="filter.operator.label">
          <q-list v-for="operator of filterOperators">
            <q-item clickable @click="filter.operator = operator">
              <q-item-section>{{ operator.label }}</q-item-section>
            </q-item>
          </q-list>
        </q-btn-dropdown>
        <q-btn-dropdown outline split color="primary" :label="filter.choice.label">
          <q-list v-for="choice of filterChoices">
            <q-item clickable @click="filter.choice = choice">
              <q-item-section>{{ choice.label }}</q-item-section>
            </q-item>
          </q-list>
        </q-btn-dropdown>
        <q-select
          v-if="filter.choice.val == 'diff'"
          class="col-2"
          dense
          outlined
          v-model="filter.diffSetFeatures"
          multiple
          :options="featuresSet"
          use-chips
          stack-label
          :label="$t('grewSearch.showDiffFaturesSelect')"
        >
          <q-tooltip>{{ $t('grewSearch.showDiffFeaturesTooltip') }}</q-tooltip>
        </q-select>
        <q-btn v-if="index != 0" outline size="md" color="primary" icon="delete" @click="removeRow(index)" />
        <q-btn v-if="index == listFilters.length - 1 && index < 3" outline size="md" color="primary" icon="add" @click="addRow()" />
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { sentenceConllToJson } from 'conllup/lib/conll';
import { mapActions, mapState, mapWritableState } from 'pinia';
import { useGithubStore } from 'src/pinia/modules/github';
import { useProjectStore } from 'src/pinia/modules/project';
import { useTagsStore } from 'src/pinia/modules/tags';
import { useTreesStore } from 'src/pinia/modules/trees';
import { useUserStore } from 'src/pinia/modules/user';
import { notifyError, notifyMessage } from 'src/utils/notify';
import { debounce } from 'quasar';

import { defineComponent, PropType } from 'vue';
import { api } from 'src/boot/axios';
import Breadcrumbs from 'src/layouts/Breadcrumbs.vue';

function normalizeConllForComparison(conll: string): string {
  return conll
    .split('\n')
    .filter((line: string) => !line.startsWith('# user_id =') && !line.startsWith('# timestamp ='))
    .join('\n')
    .trim();
}

interface filter_t {
  setUsers: string[];
  operator: element_t;
  choice: element_t;
  diffSetFeatures: string[];
}
interface element_t {
  val: string;
  label: string;
}

export default defineComponent({
  name: 'AdvancedFilter',
  emits: ['trees-saved', 'advanced-filters-toggled'],
  components: {
    Breadcrumbs,
  },
  props: {
    parentOnValidate: {
      type: Function as PropType<CallableFunction>,
      required: true,
    },
    hasGithubAccess: {
      type: Boolean as PropType<boolean>,
      required: false,
      default: false,
    },
    isSynchronized: {
      type: Boolean as PropType<boolean>,
      required: false,
      default: false,
    },
    githubReferenceTrees: {
      type: Object as PropType<{ [sentId: string]: string }>,
      required: false,
      default: () => ({}),
    },
  },
  data() {
    const filterOperators: element_t[] = [
      { val: 'have', label: this.$t('advancedFilter.filterOperators[0]') },
      { val: 'not_have', label: this.$t('advancedFilter.filterOperators[1]') },
    ];
    const filterChoices: element_t[] = [
      { val: 'tree', label: this.$t('advancedFilter.filterChoices[0]') },
      { val: 'diff', label: this.$t('advancedFilter.filterChoices[1]') },
    ];
    const listFilters: filter_t[] = [];
   
    return {
      selectedUsers: [],
      filterChoices,
      filterOperators,
      listFilters,
      order: 'initial',
      orderOptions: ['initial', 'ascending', 'descending'],
      showAdvancedFilters: false,
      filterNotPushed: false,
      filterNotStaged: false,
      stagedAllSampleName: '',
    };
  },
  computed: {
    ...mapState(useProjectStore, ['featuresSet', 'name', 'config', 'blindAnnotationMode', 'collaborativeMode', 'isAdmin']),
    ...mapState(useTreesStore, ['trees', 'filteredTrees', 'numberOfTreesPerUser', 'numberOfTrees', 'userIds', 'sortedSentIds']),
    ...mapState(useTagsStore, ['userTags']),
    ...mapWritableState(useTreesStore, [
      'textFilter',
      'sentIdFilter',
      'usersToHaveTree',
      'usersToNotHaveTree',
      'usersToHaveDiffs',
      'usersToNotHaveDiffs',
      'featuresSetForDiffs',
      'featuresSetForNotDiffs',
      'selectedTags',
      'pendingModifications',
      'filterNotPushed',
      'filterNotStaged',
    ]),
    ...mapWritableState(useGithubStore, ['reloadCommits']),
    ...mapState(useUserStore, ['isLoggedIn', 'username']),
    ...mapState(useGithubStore, ['stagedTrees']),
    hasStagedByOthers(): boolean {
      const sentPrefixes = Object.keys(this.trees).map((sentId) => `${sentId}_`);
      return Object.entries(this.stagedTrees).some(
        ([key, info]) =>
          info.status === 'staged'
          && info.by !== this.username
          && sentPrefixes.some((prefix) => key.startsWith(prefix))
      );
    },
    stageableCount(): number {
      if (!this.username) {
        return 0;
      }
      let count = 0;
      for (const [sentId, sentence] of Object.entries(this.trees)) {
        const userConll = sentence.conlls?.[this.username];
        if (!userConll) {
          continue;
        }
        if (this.stagedTrees[`${sentId}_${this.username}`]?.status === 'staged') {
          continue;
        }
        const githubConll = this.githubReferenceTrees[sentId];
        if (!githubConll || normalizeConllForComparison(userConll) !== normalizeConllForComparison(githubConll)) {
          count++;
        }
      }
      return count;
    },
    stageAllTooltip(): string {
      return this.hasStagedByOthers
        ? 'Stage all is disabled: other users already have staged trees in this sample'
        : `Stage all ${this.username} trees in this sample for next GitHub push`;
    },
    sampleName() {
      return this.$route.params.samplename as string;
    },
    userIdsWithValidated() {
      const idf = ['validated'];
      if (this.username && !idf.includes(this.username)) {
        idf.push(this.username);
      }
      return idf;
    },
    isNonCollaborativeMode() {
      return !this.collaborativeMode;
    },
    hasActiveFilters(): boolean {
      return (
        !!this.textFilter ||
        !!this.sentIdFilter ||
        this.order !== 'initial' ||
        this.filterNotStaged ||
        this.filterNotPushed ||
        this.listFilters.some((filter) => filter.setUsers.length > 0 || filter.diffSetFeatures.length > 0)
      );
    },
    SaveAs(): { [key: string]: boolean } {
      const btn: { [key: string]: boolean } = {};
      
      for (const user of this.userIdsWithValidated) {
        if (!this.isAdmin) {
          btn[user] = user === this.username;
        } else if (this.isNonCollaborativeMode) {
          btn[user] = user === 'validated';
        } else {
          btn[user] = true;
        }
      }
      
      return btn;
    },
  },
  watch: {
    textFilter: debounce(function(this: any) {
      this.applyFilterTrees();
    }, 500),
    sentIdFilter: debounce(function(this: any) {
      this.applyFilterTrees();
    }, 500),
    listFilters: {
      handler: debounce(function(this: any) {
        this.applyAdvancedFilter();
      }, 100),
      deep: true,
    },
    filterNotPushed() {
      this.applyFilterTrees();
    },

    filterNotStaged() {
      this.applyFilterTrees();
    },

  },
  mounted() {
    this.clearAll();
  },
  methods: {
    ...mapActions(useTreesStore, ['applyFilterTrees', 'getUsersTags', 'orderFilteredTrees', 'emptyPendingModification']),
    applyAdvancedFilter() {
      this.initializeFilters();
      for (const filter of this.listFilters) {
        if (filter.choice.val === 'tree' && filter.operator.val === 'have') {
          this.usersToHaveTree = filter.setUsers;
        }
        if (filter.choice.val === 'tree' && filter.operator.val === 'not_have') {
          this.usersToNotHaveTree = filter.setUsers;
        }
        if (filter.choice.val === 'diff' && filter.operator.val === 'have') {
          this.usersToHaveDiffs = filter.setUsers;
          this.featuresSetForDiffs = filter.diffSetFeatures;
        }
        if (filter.choice.val === 'diff' && filter.operator.val === 'not_have') {
          this.usersToNotHaveDiffs = filter.setUsers;
          this.featuresSetForNotDiffs = filter.diffSetFeatures;
        }
      }
      this.applyFilterTrees();
    },
    clearAll() {
      this.textFilter = '';
      this.sentIdFilter = '';
      this.selectedTags = [];
      this.order = 'initial';
      this.initializeFilters();
      this.applyFilterTrees();
      this.orderFilteredTrees(this.order);
      this.listFilters = [];
      this.addRow();
      this.filterNotPushed = false;
      this.filterNotStaged = false;
    },
    addRow() {
      this.listFilters.push({
        setUsers: [],
        operator: this.filterOperators[0],
        choice: this.filterChoices[0],
        diffSetFeatures: [],
      });
      this.$nextTick(() => {
        const filterRows = document.querySelectorAll('.advanced-filter-row');
        if (filterRows.length > 0) {
          filterRows[filterRows.length - 1].scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        }
      });
    },
    removeRow(index: number) {
      this.listFilters.splice(index, 1);
    },
    initializeFilters() {
      this.usersToHaveTree = [];
      this.usersToNotHaveTree = [];
      this.usersToNotHaveDiffs = [];
      this.usersToHaveDiffs = [];
      this.featuresSetForDiffs = [];
      this.featuresSetForNotDiffs = [];
    },
    saveAllTrees() {
      const data = {
        conllGraph: [...this.pendingModifications.values()].map((sentence) => sentence.conll).join('\n\n')
      };
      api
        .saveAllTrees(this.name, this.sampleName, data)
        .then(() => {
          notifyMessage({ position: 'top', message: 'Saved on the server', icon: 'save' });
          this.emptyPendingModification();
          this.$emit('trees-saved');
        })
        .catch((error) => {
          notifyError({ error: `Error happened while saving trees ${error}` });
        });
    },
    saveAllTreesAs(saveAs: string) {
      this.savePendingTreesAs(saveAs)
        .then(() => {
          notifyMessage({ 
            position: 'top', 
            message: 'Saved on the server', 
            icon: 'save' 
          });
          this.emptyPendingModification();
          this.$emit('trees-saved');
        })
        .catch((error) => {
          notifyError({ error: `Error happened while saving trees ${error}` });
        });
    },
    savePendingTreesAs(saveAs: string) {
      const modifiedSentences = [...this.pendingModifications.values()];
      const savePromises = modifiedSentences.map((sentence) => {
        const conllsentences = sentence.conll.split('\n');
        const updatedConll = conllsentences.map((sentenceLine: string) => {
          if (sentenceLine.startsWith('# user_id =')) {
            return `# user_id = ${saveAs}`;
          }
          if (sentenceLine.startsWith('# timestamp =')) {
            return `# timestamp = ${Math.round(Date.now())}`;
          }
          return sentenceLine;
        }).join('\n');

        const sentId = sentenceConllToJson(updatedConll).metaJson.sent_id as string;

        return api.updateTree(this.name, sentence.sampleName, {
          conll: updatedConll,
          userId: saveAs,
          updateCommit: true,
          sentId,
        });
      });

      return Promise.all(savePromises);
    },
    stageAllTreesForUser(treeUserId: string) {
      const saveThenStage = this.pendingModifications.size > 0
        ? this.savePendingTreesAs(treeUserId)
        : Promise.resolve([]);

      saveThenStage
        .then(() => {
          this.emptyPendingModification();
          return api.stageSample(this.name, {
            sample_name: this.sampleName,
            tree_user_id: treeUserId,
          });
        })
        .then((response) => {
          const stagedCount = response?.data?.staged_count ?? 0;
          this.reloadCommits += 1;
          this.stagedAllSampleName = this.sampleName;
          notifyMessage({
            position: 'top',
            message: `Saved & staged ${stagedCount} trees for ${treeUserId}`,
            icon: 'cloud_upload',
            type: 'positive',
          });
          this.$emit('trees-saved');
        })
        .catch((error) => {
          notifyError({ error: `Error happened while save & stage trees ${error}` });
        });
    },
    validateAllTrees() {
      this.parentOnValidate();
    },
    toggleAdvancedFilters() {
      this.showAdvancedFilters = !this.showAdvancedFilters;
      this.$emit('advanced-filters-toggled', this.showAdvancedFilters);
    }
  },
});
</script>
