<template>
  <q-btn 
    outline 
    color="primary" 
    no-caps 
    icon="fab fa-github" 
    label="Github Options" 
    @click="openGithubDialog()"
    :disable="!canAccessGithubOptions"
    :title="githubAccessTooltip"
  />
  
  <q-dialog v-model="isShowGithubDialog" style="backdrop-filter: blur(4px)">
    <q-card style="width: 90vw; max-width: 1000px; max-height: 95vh; border-radius: 12px; box-shadow: 0 10px 40px rgba(0,0,0,0.15)">
      <q-card-section class="bg-primary text-white q-pa-sm text-center" style="position: sticky; top: 0; z-index: 10;">
        <div class="text-h6 text-weight-bold">GITHUB OPTIONS</div>
        <q-btn icon="close" flat round dense v-close-popup size="md" style="position: absolute; right: 12px; top: 50%; transform: translateY(-50%);" />
      </q-card-section>

      <q-card-section class="bg-orange-1 text-orange-10 q-pa-md q-mt-md">
        <div class="row items-start no-wrap">
         <q-icon name="warning" size="20px" class="q-mr-sm q-mt-xs" />
         <div class="text-body2">
          {{ $t('github.concurrentModificationsWarning') }}
         </div>
        </div>
      </q-card-section>

      <q-card-section class="q-pa-md" style="overflow: hidden; flex-grow: 1">
        <div class="q-pa-md">
          <div v-if="isLoadingChanges" class="column items-center justify-center q-py-xl text-grey-7">
            <q-spinner color="primary" size="40px" />
            <div class="text-body1 q-mt-md">
              {{ $t('github.statusDialog.loadingStatus') }}
            </div>
          </div>
          <template v-else>
            <div class="text-h6 text-weight-bold q-mb-md text-grey-8">
              {{ $t('github.statusLabel').toUpperCase() }}
            </div>
            
            <div class="bg-blue-1 rounded-borders q-pa-sm q-mb-sm" style="border-left: 5px solid #667eea;">
              <div class="row items-center">
                <q-avatar 
                  icon="published_with_changes" 
                  size="32px" 
                  color="primary" 
                  text-color="white"
                />
                <div class="q-ml-sm">
                  <div v-if="changesNumber > 0" class="text-h6">
                    <span class="text-weight-bold">{{ changesNumber }}</span>
                    <span class="q-ml-sm">
                      <span v-if="changesNumber === 1">{{ $t('github.statusNotif[1]') }}</span>
                      <span v-else>{{ $t('github.statusNotif[2]') }}</span>
                    </span>
                  </div>
                  <div v-else class="text-h6 text-green-8 text-weight-bold">
                    {{ $t('github.statusNotif[3]') }}
                  </div>
                </div>
              </div>
            </div>

            <div v-if="statusEntries.length">
              <div class="text-body2 text-grey-8 q-mb-md">
                {{ $t('github.statusDialog.selection', { selected: selectedSamples.length, total: statusEntries.length }) }}
              </div>
              <div class="row q-gutter-md q-mb-lg">
                <q-btn flat no-caps :label="$t('github.statusDialog.selectAll')" @click="selectAll()" />
                <q-btn flat no-caps :label="$t('github.statusDialog.clearSelection')" @click="clearSelection()" />
              </div>

              <q-list bordered separator class="rounded-borders q-mb-lg">
                <q-item v-for="(sample, index) in statusEntries" :key="sample.sample_name" class="github-status-item items-start">
                  <q-item-section side>
                    <q-checkbox v-model="selectedSamples" :val="sample.sample_name" size="lg" />
                  </q-item-section>
                  <q-item-section class="sample-details">
                    <q-item-label :class="{ 'text-weight-600 text-body1': true, 'text-red': isConflictingSample(sample.sample_name) }">{{ sample.sample_name }}</q-item-label>
                    <q-item-label caption :class="{ 'q-mt-sm': true, 'text-red text-weight-600': isConflictingSample(sample.sample_name) }" v-if="isConflictingSample(sample.sample_name)">
                      {{ $t('github.statusDialog.willBeOverwritten') }}
                    </q-item-label>
                    <q-item-label caption class="q-mt-sm" v-else>
                      <q-badge outline color="primary" :label="statusLabel(sample.status)" />
                    </q-item-label>
                    <div v-if="sample.staged_list && sample.staged_list.length" class="q-mt-md">
                      <div class="row items-center q-mb-sm">
                        <span class="text-subtitle2 text-weight-bold text-positive">Sentences staged for push</span>
                        <q-badge color="positive" text-color="white" :label="`${sample.staged_list.length}`" class="q-ml-sm" />
                        <q-btn
                          unelevated
                          round
                          dense
                          size="sm"
                          color="positive"
                          text-color="white"
                          class="q-ml-sm"
                          :icon="stagedSamples[sample.sample_name] ? 'expand_more' : 'expand_less'"
                          @click="stagedSamples[sample.sample_name] = !stagedSamples[sample.sample_name]"
                        >
                          <q-tooltip>{{ stagedSamples[sample.sample_name] ? 'Show staged sentences' : 'Hide staged sentences' }}</q-tooltip>
                        </q-btn>
                      </div>
                      <div v-show="!stagedSamples[sample.sample_name]" class="staged-list column q-gutter-sm">

                        <div 
                          v-for="staged in sample.staged_list" 
                          :key="`${staged.sent_id}_${staged.tree_user_id}`" 
                          class="staged-card row items-center no-wrap rounded-borders transition-all"
                          style="background: linear-gradient(135deg, #f5f7fa 0%, #e8eef5 100%); border-left: 4px solid var(--q-primary);"
                        >
                          <div class="row items-center no-wrap staged-card-content">
                            <div class="row items-center q-gutter-xs">
                              <span class="text-caption text-weight-bold text-primary staged-sentence">Sentence {{ staged.sent_id }}</span>
                            </div>
                            <div class="text-caption text-grey-8 staged-meta">
                              <strong>{{ staged.staged_by }}</strong>
                              <span class="text-grey-6 q-ml-sm">
                                {{ formatDate(staged.staged_at) }}
                              </span>
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                  </q-item-section>
                  <q-item-section avatar class="sample-actions">
                    <div class="row q-gutter-sm">
                      <q-btn size="md" flat icon="open_in_full" @click="selectedModifiedSamples[index] = true">
                        <q-tooltip>{{ $t('github.statusDialog.showChanges') }}</q-tooltip>
                      </q-btn>
                      <q-btn size="md" flat icon="restore" @click="confirmResetSamples([sample.sample_name])">
                        <q-tooltip>{{ $t('github.statusDialog.resetOne') }}</q-tooltip>
                      </q-btn>
                      <q-dialog v-model="selectedModifiedSamples[index]">
                        <q-card style="min-width: 60vw; height: 70vh;" class="column no-wrap">
                          <q-card-section class="bg-primary text-white q-pa-sm row items-center justify-between col-auto">
                            <div class="text-h6 text-weight-bold">{{ sample.sample_name }}</div>
                            <q-btn icon="close" flat round dense v-close-popup size="md" />
                          </q-card-section>
                    
                          <q-separator />

                          <q-card-section class="col scroll">
                            <pre v-html="highlightedDiff(sample.diff)" style="font-size: 13px; margin: 0; white-space: pre-wrap; word-break: break-word;" />
                          </q-card-section>
                        </q-card>
                      </q-dialog>
                    </div>
                  </q-item-section>
                </q-item>
              </q-list>

              <div class="q-mb-lg">
                <q-input 
                  outlined 
                  v-model="message" 
                  :label="$t('github.statusDialog.commitInput')"
                  :disable="!statusEntries.length"
                  class="q-mb-lg"
                />
                <div class="row q-gutter-md justify-center">
                  <q-btn 
                    no-caps 
                    flat 
                    color="primary"
                    :disable="!selectedSamples.length || isSubmitting" 
                    :label="$t('github.statusDialog.resetSelected')" 
                    @click="confirmResetSamples([...selectedSamples])" 
                  />
                  <q-btn 
                    no-caps 
                    color="primary"
                    :disable="!canPush" 
                    :loading="isSubmitting" 
                    :label="$t('github.statusDialog.pushSelected')" 
                    @click="commitChanges()" 
                  />
                </div>
              </div>
            </div>
            <div v-else class="text-grey-7 text-center q-pa-md">
              <div class="text-h6">{{ $t('github.statusNotif[3]') }}</div>
            </div>
          </template>
        </div>
      </q-card-section>

      <q-separator />

      <q-card-section class="q-pt-lg q-pb-md q-px-md q-gutter-sm row justify-center" style="gap: 16px;">
        <q-btn
          unelevated
          :color="checkPulls ? 'positive' : 'grey-5'"
          :disable="!checkPulls || isCheckingPulls"
          :loading="isCheckingPulls"
          style="border-radius: 8px; text-transform: none; padding: 8px 16px; font-weight: 500; font-size: 13px; min-width: 120px;"
          @click="pullChanges()"
          class="action-btn"
        >
          <q-icon name="ion-md-git-pull-request" size="18px" class="q-mr-sm" />
          Pull
        </q-btn>

        <q-btn
          unelevated
          :color="changesNumber > 0 ? 'primary' : 'grey-5'"
          :disable="changesNumber === 0"
          style="border-radius: 8px; text-transform: none; padding: 8px 16px; font-weight: 500; font-size: 13px; min-width: 120px;"
          @click="isShowGithubDialog = false; isShowPullRequestDialog = true"
          class="action-btn"
        >
          <q-icon name="ion-md-git-merge" size="18px" class="q-mr-sm" />
          Pull Request
        </q-btn>

        <q-btn
          unelevated
          color="negative"
          style="border-radius: 8px; text-transform: none; padding: 8px 16px; font-weight: 500; font-size: 13px; min-width: 120px;"
          @click="isShowGithubDialog = false; triggerConfirm(deleteSynchronization)"
          class="action-btn"
        >
          <q-icon name="cancel_presentation" size="18px" class="q-mr-sm" />
          {{ $t('github.removeSync[0]') }}
        </q-btn>
      </q-card-section>
    </q-card>
  </q-dialog>

  <q-dialog v-model="isShowPullRequestDialog" persistent>
    <GithubPullRequestDialog :projectName="projectName" :repositoryName="repositoryName" @created="isShowPullRequestDialog = false" />
  </q-dialog>
  <q-dialog v-model="confirmActionDial">
    <ConfirmAction 
      :parent-action="confirmActionCallback" 
      :target-name="projectName"
      :message="confirmActionMessage"
      :warning-message="confirmActionWarningMessage"
      :hint="confirmActionHint"
      :label="confirmActionLabel"
    />
  </q-dialog>
</template>

<script lang="ts">
import { AxiosError } from 'axios';
import { mapState } from 'pinia';

import { useGithubStore } from 'src/pinia/modules/github';
import { useProjectStore } from 'src/pinia/modules/project';
import { useTreesStore } from 'src/pinia/modules/trees';
import { useUserStore } from 'src/pinia/modules/user';
import { notifyError, notifyMessage } from 'src/utils/notify';
import { PropType, defineComponent } from 'vue';

import api from '../../api/backend-api';
import GithubPullRequestDialog from './GithubPullRequestDialog.vue';
import ConfirmAction from '../shared/ConfirmAction.vue';

export default defineComponent({
  components: {
    GithubPullRequestDialog,
    ConfirmAction,
  },
  name: 'GithubOptions',
  emits: ['remove', 'pulled'],
  props: {
    projectName: {
      type: String as PropType<string>,
      required: true,
    },
    repositoryName: {
      type: String as PropType<string>,
      required: true,
    },
  },
  data() {
    const confirmActionCallback = null as unknown as CallableFunction;
    const modifiedSamples = [] as any[];
    return {
      isShowGithubDialog: false,
      isShowPullRequestDialog: false,
      confirmActionDial: false,
      confirmActionCallback,
      confirmActionMessage: '',
      confirmActionWarningMessage: '',
      confirmActionHint: '',
      confirmActionLabel: '',
      checkPulls: false,
      isCheckingPulls: false,
      isLoadingChanges: false,
      changesNumber: 0,
      modifiedSamples,
      statusEntries: [] as any[],
      selectedSamples: [] as string[],
      selectedModifiedSamples: [] as boolean[],
      stagedSamples: {} as Record<string, boolean>,
      pullAffectedSamples: [] as any[],
      message: '',
      isSubmitting: false,
      isSynchronized: false,
      hasGithubAccess: false,
    };
  },
  computed: {
    ...mapState(useGithubStore, ['reloadCommits']),
    ...mapState(useUserStore, ['username']),
    ...mapState(useProjectStore, ['isAdmin']),
    repositoryLink() {
      return `https://github.com/${this.repositoryName}`;
    },
    canPush() {
      return this.selectedSamples.length > 0 && this.message.trim().length > 0 && !this.isSubmitting;
    },
    canAccessGithubOptions() {
      return this.isSynchronized && this.hasGithubAccess;
    },
    githubAccessTooltip() {
      if (!this.isSynchronized) {
        return 'Project is not synchronized with GitHub';
      }
      if (!this.hasGithubAccess) {
        return 'You do not have push access to the GitHub repository';
      }
      return '';
    },
  },
  mounted() {
    this.getChanges();
    this.loadSyncInfo();
  },
  watch: {
    reloadCommits() {
      this.getChanges();
    },
    projectName() {
      this.loadSyncInfo();
    },
    isShowGithubDialog(newVal) {
      if (newVal) {
        this.loadSyncInfo();
      }
    },
  },
  methods: {
    openGithubDialog() {
      this.isShowGithubDialog = true;
      this.getPulls(true);
      this.getChanges();
    },
    loadSyncInfo() {
      api
        .getSynchronizedGithubRepository(this.projectName)
        .then((response) => {
          if (response.data) {
            this.isSynchronized = true;
            this.hasGithubAccess = response.data.hasGithubAccess ?? false;
          } else {
            this.isSynchronized = false;
            this.hasGithubAccess = false;
          }
        })
        .catch((error) => {
          const axiosError = error as AxiosError;
          if (axiosError.response?.status === 404 || axiosError.response?.status === 401) {
            this.isSynchronized = false;
            this.hasGithubAccess = false;
            return;
          }
          notifyError({ error, caller: 'GithubOptions.loadSyncInfo' });
          this.isSynchronized = false;
          this.hasGithubAccess = false;
        });
    },
    getChanges() {
      this.isLoadingChanges = true;
      api
        .getChanges(this.projectName)
        .then((response) => {
          this.modifiedSamples = response.data;
          this.changesNumber = this.modifiedSamples.length;
          this.resetLocalState(this.modifiedSamples);
        })
        .catch((error) => {
          const axiosError = error as AxiosError;

          if (axiosError.response?.status === 404) {
            this.modifiedSamples = [];
            this.changesNumber = 0;
            this.checkPulls = false;
            this.statusEntries = [];
            this.selectedSamples = [];
            return;
          }

          notifyError({ error, caller: 'GithubOptions.getChanges' });
        })
        .finally(() => {
          this.isLoadingChanges = false;
        });
    },
    resetLocalState(samples: any[]) {
      this.statusEntries = [...samples];
      this.selectedModifiedSamples = new Array(samples.length).fill(false);
      this.selectedSamples = samples.map((sample) => sample.sample_name);
      if (this.checkPulls) {
        this.getPullAffectedSamples();
      }
    },
    selectAll() {
      this.selectedSamples = this.statusEntries.map((sample) => sample.sample_name);
    },
    clearSelection() {
      this.selectedSamples = [];
    },
    getPulls(silent = false) {
      this.isCheckingPulls = true;
      api
        .checkPull(this.projectName)
        .then((response) => {
          this.checkPulls = response.data;
          if (this.checkPulls) {
            notifyMessage({ message: 'New changes are available. Please pull the latest updates.' });
            this.getPullAffectedSamples();
            return;
          }

          if (!silent && !this.checkPulls && this.isAdmin) {
            notifyMessage({ message: `You don't have changes to pull` });
          }
        })
        .catch((error) => {
          notifyError({ error, caller: 'getPulls' });
        })
        .finally(() => {
          this.isCheckingPulls = false;
        });
    },
    commitChanges() {
      this.isSubmitting = true;
      const githubMessage = this.message + ': committed by ArboratorGrew';
      const data = { commitMessage: githubMessage, sampleNames: this.selectedSamples };
      api
        .commitChanges(this.projectName, data)
        .then(() => {
          const githubStore = useGithubStore();
          const pushedAt = new Date().toISOString();
          const pushedEntries = this.statusEntries
            .filter((sample) => this.selectedSamples.includes(sample.sample_name))
            .flatMap((sample) => sample.staged_list || []);
          githubStore.markTreesAsPushed(pushedEntries, this.username, pushedAt);
          notifyMessage({ message: this.$t('github.statusDialog.commitMessage') + `"${this.repositoryName}"` });
          this.getChanges();
          this.message = '';
        })
        .catch((error) => {
          notifyError({ error, caller: 'Error while committing changes' });
        })
        .finally(() => {
          this.isSubmitting = false;
        });
    },
    resetSamples(sampleNames: string[]) {
      this.isSubmitting = true;
      api
        .resetChanges(this.projectName, { sampleNames })
        .then(() => {
          const githubStore = useGithubStore();
          const treesStore = useTreesStore();

          githubStore.reloadCommits += 1;
          treesStore.reloadTrees = true;
          notifyMessage({ message: this.$t('github.statusDialog.resetMessage') });
          return api.getChanges(this.projectName);
        })
        .then((response) => {
          this.modifiedSamples = response.data;
          this.changesNumber = this.modifiedSamples.length;
          this.resetLocalState(this.modifiedSamples);
        })
        .catch((error) => {
          notifyError({ error, caller: 'Error while resetting changes' });
        })
        .finally(() => {
          this.isSubmitting = false;
        });
    },
    deleteSynchronization() {
      api
        .deleteSynchronization(this.projectName)
        .then(() => {
          this.$emit('remove');
        })
        .catch((error) => {
          notifyError({ error, caller: 'deleteSynchronization' });
        });
    },
    pullChanges() {
      api
        .pullChanges(this.projectName)
        .then(() => {
          this.checkPulls = false;
          notifyMessage({ message: `The changes from ${this.repositoryName} are pulled in ${this.projectName}` });
          this.$emit('pulled');
        })
        .catch((error) => {
          notifyError({ error, caller: 'pullChanges' });
        });
    },
    statusLabel(status: string) {
      return this.$t(`github.statusDialog.statuses.${status}`);
    },
    highlightedDiff(diff: string) {
      return diff
        .split('\n')
        .map(line => {
          if (line.startsWith('-')) {
            return `<span class="text-red">${line}</span>`;
          } else if (line.startsWith('+')) {
            return `<span class="text-green">${line}</span>`;
          } else {
            return line;
          }
        })
        .join('\n');
    },
    formatDate(dateString: string) {
      if (!dateString) return '';
      const date = new Date(dateString);
      return date.toLocaleString('fr-FR', { 
        year: 'numeric', 
        month: '2-digit', 
        day: '2-digit', 
        hour: '2-digit', 
        minute: '2-digit' 
      });
    },
    confirmResetSamples(sampleNames: string[]) {
      const changesToReset = this.statusEntries
        .filter((sample) => sampleNames.includes(sample.sample_name))
        .reduce((total, sample) => total + Number(sample.changes_number || 0), 0);

      if (!changesToReset || this.isSubmitting) {
        return;
      }

      this.confirmActionCallback = () => {
        this.resetSamples(sampleNames);
      };
      this.confirmActionMessage = '';
      this.confirmActionWarningMessage = this.$t('github.statusDialog.resetConfirmMessage', {
        count: changesToReset,
        plural: changesToReset > 1 ? 's' : '',
      }) as string;
      this.confirmActionHint = this.$t('github.statusDialog.resetConfirmHint', {
        projectName: this.projectName,
      }) as string;
      this.confirmActionLabel = this.$t('github.statusDialog.resetConfirmLabel') as string;
      this.confirmActionDial = true;
    },
    getPullAffectedSamples() {
      api
        .pullPreview(this.projectName)
        .then((response) => {
          this.pullAffectedSamples = Array.isArray(response.data) ? response.data : [];
          console.log('Pull affected samples:', this.pullAffectedSamples);
        })
        .catch((error) => {
          console.error('Error fetching pull preview:', error);
          this.pullAffectedSamples = [];
        });
    },
    isConflictingSample(sampleName: string): boolean {
      const isLocallyModified = this.statusEntries.some(s => s.sample_name === sampleName);
      const isRemotelyModified = this.pullAffectedSamples.some(s => s.sample_name === sampleName);
      const isConflict = isLocallyModified && isRemotelyModified;
      if (isConflict) {
        console.log(`${sampleName} is a conflict: local=${isLocallyModified}, remote=${isRemotelyModified}`);
      }
      return isConflict;
    },
    triggerConfirm(method: CallableFunction) {
      this.confirmActionMessage = '';
      this.confirmActionWarningMessage = `${this.$t('github.removeSync[1]')} "${this.repositoryName}"`;
      this.confirmActionDial = true;
      this.confirmActionCallback = method;
    },
  },
});
</script>

<style lang="stylus" scoped>
pre
  background #f5f5f5
  padding 16px
  border-radius 6px
  overflow-x auto

.action-btn
  transition all 0.3s ease
  &:hover
    transform translateY(-2px)
    box-shadow 0 6px 16px rgba(0, 0, 0, 0.15)

.github-status-item
  width 100%

.sample-details
  flex 1 1 auto
  min-width 0

.sample-actions
  margin-left auto
  align-self flex-start

.staged-card
  cursor default
  transition all 0.2s cubic-bezier(0.4, 0, 0.2, 1)
  border-radius 8px
  padding 6px 10px
  display flex
  width 100%
  box-sizing border-box
  
  &:hover
    background linear-gradient(135deg, #eef2f9 0%, #e0e8f0 100%) !important
    box-shadow 0 4px 12px rgba(102, 126, 234, 0.15)
    transform translateX(4px)
    
  &:active
    transform translateX(2px)

.staged-list
  align-items flex-start
  width 100%
  max-width 520px

.staged-card-content
  width 100%
  justify-content space-between
  gap 8px
  white-space nowrap

.staged-meta
  white-space nowrap

.staged-sentence
  white-space nowrap

// Animations
.transition-all
  transition all 0.3s ease
</style>
