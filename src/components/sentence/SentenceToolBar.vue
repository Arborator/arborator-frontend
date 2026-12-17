<template>

  <q-bar class="row items-center custom-frame1">
    <span class="text-grey" style="padding-left: 10px">{{ index + 1 }}</span>
    <q-chip class="text-center" :color="$q.dark.isActive ? 'grey' : ''" dense> {{ sentenceData.sent_id }} </q-chip>&nbsp;&nbsp;&nbsp;
    <q-input
      v-if="!isAudio() || !hasAlign() || !openTabUser || audioHidden"
      v-model="recentTreeText"
      :style="openTabUser === '' ? 'width: 100%' : 'width: 65%'"
      class="row items-center justify-center"
      v-bind="$attrs"
      readonly
      borderless
    >
    </q-input>
    <q-space />

    <template v-if="openTabUser !== ''">
      <q-btn
        v-if="openTabUser === 'github' && collaborativeMode && isAdmin && hasGithubAccess && isSynchronized"
        flat
        round
        dense
        color="positive"
        icon="check"
        @click="acceptGithubReferenceTree"
      >
        <q-tooltip>Accept GitHub tree</q-tooltip>
      </q-btn>

      <q-btn
        v-if="openTabUser === 'github' && collaborativeMode && isAdmin && hasGithubAccess && isSynchronized"
        flat
        round
        dense
        color="negative"
        icon="delete"
        @click="ignoreGithubReferenceTree()"
      >
        <q-tooltip>Ignore GitHub tree</q-tooltip>
      </q-btn>

      <q-btn
        v-if="isLoggedIn"
        flat
        round
        dense
        icon="link"
        :disable="openTabUser === ''"
        @click="saveAndShareLink"
      >
        <q-tooltip>{{ $t('sentenceCard.copyAndShareLink') }}</q-tooltip>
      </q-btn>

      <q-btn
        v-if="isLoggedIn && blindAnnotationLevel <= 3 && !isAdmin"
        flat
        round
        dense
        icon="assessment"
        :disable="openTabUser === ''"
        @click="openStatisticsDialog"
      >
        <q-tooltip>{{ $t('sentenceCard.annotationErrors') }}</q-tooltip>
      </q-btn>

      <q-btn
        v-if="isAdmin && blindAnnotationMode"
        flat
        round
        dense
        icon="linear_scale"
        :disable="!canEditCurrentTree"
        @click="saveTree('base_tree')"
      >
        <q-tooltip>{{ $t('sentenceCard.saveBaseTree') }}</q-tooltip>
      </q-btn>

      <q-btn v-if="isBernardCaron" flat round dense icon="face" :disable="!canEditCurrentTree" @click="saveTree(EMMETT)">
        <q-tooltip>Save as Emmett</q-tooltip>
      </q-btn>

      <q-btn v-if="canShowSaveAsUsernameOrOthersDraft" flat round dense icon="save" @click="saveTree(username)">
        <q-tooltip>
          {{ $t('sentenceCard.saveTree[0]') }} {{ openTabUser }} {{ $t('sentenceCard.saveTree[1]') }}
          <b> {{ username }} </b>
        </q-tooltip>
      </q-btn>

      <q-btn
        v-if="canShowSaveDraftOnly"
        flat
        round
        dense
        icon="save"
        @click="saveTree('')"
      >
        <q-tooltip>Save {{ openTabUser }}</q-tooltip>
      </q-btn>

      <q-btn
        v-if="canShowSaveAsUsernameForOwnDraft"
        flat
        round
        dense
        icon="save_as"
        @click="saveDraftAndAsUsername()"
      >
        <q-tooltip>Save draft as {{ username }}</q-tooltip>
      </q-btn>

      <q-btn 
        v-if="canSaveTreeInProject && collaborativeMode && isAdmin && hasGithubAccess && isSynchronized && !isOwnDraftUser(openTabUser) && !isDraftUser(openTabUser)" 
        flat 
        round 
        dense 
        icon="cloud_upload" 
        :disable="!canStageCurrentTree"
        @click="saveTreeWithGitAdd"
      >
        <q-tooltip>
          {{ stageTooltip }}
        </q-tooltip>
      </q-btn>

      <q-btn
        v-if="canSaveTreeInProject && collaborativeMode && isAdmin && hasGithubAccess && isSynchronized && !isOwnDraftUser(openTabUser) && !isDraftUser(openTabUser)"
        flat
        round
        dense
        icon="cloud_off"
        :disable="!canUnstageCurrentTree"
        @click="unstageCurrentTree"
      >
        <q-tooltip>
          {{ unstageTooltip }}
        </q-tooltip>
      </q-btn>

      <q-btn
        v-if="canSaveTreeInProject && (openTabUser === username || isAdmin) && !isOthersDraft(openTabUser)"
        flat
        round
        dense
        icon="bookmark"
        :disable="openTabUser === ''"
      >
        <TagsMenu
          :sampleName="(sentenceData.sample_name as string)"
          :reactive-sentences-obj="reactiveSentencesObj"
          :sentence-bus="sentenceBus"
          :open-tab-user="openTabUser"
          :sentence="sentenceData"
        />
        <q-tooltip>{{ $t('sentenceCard.addTag') }}</q-tooltip>
      </q-btn>

      <q-btn
        v-if="isAdmin && blindAnnotationMode && !isOthersDraft(openTabUser)"
        flat
        round
        dense
        icon="filter_9_plus"
        :disable="!canEditCurrentTree"
        @click="openMultiEditDialog"
      >
        <q-tooltip>{{ $t('sentenceCard.multiEditDial') }}</q-tooltip>
      </q-btn>

      <q-btn-dropdown :disable="openTabUser === ''" icon="more_vert" flat dense>
        <q-list>
          <q-item v-if="canSaveTreeInProject && canEditCurrentTree" v-close-popup clickable @click="openMetaDialog()">
            <q-item-section avatar>
              <q-avatar icon="edit" color="primary" text-color="white" />
            </q-item-section>
            <q-item-section>
              <q-item-label>
                {{ $t('sentenceCard.editMetadata') }}
              </q-item-label>
            </q-item-section>
          </q-item>

          <q-item v-close-popup clickable @click="openConllDialog()">
            <q-item-section avatar>
              <q-avatar icon="format_list_numbered" color="primary" text-color="white" />
            </q-item-section>
            <q-item-section>
              <q-item-label>{{ $t('sentenceCard.treeConll') }}</q-item-label>
            </q-item-section>
          </q-item>

          <q-item v-if="isLoggedIn && canEditCurrentTree" v-close-popup clickable @click="openTableConllDialog()">
            <q-item-section avatar>
              <q-avatar icon="table_chart" color="primary" text-color="white" />
            </q-item-section>
            <q-item-section>
              <q-item-label>{{ $t('sentenceCard.editTableConll') }}</q-item-label>
            </q-item-section>
          </q-item>

          <q-item v-if="!blindAnnotationMode" v-close-popup clickable @click="toggleDiffMode()">
            <q-item-section avatar>
              <q-avatar icon="ion-git-network" color="primary" text-color="white" />
            </q-item-section>
            <q-item-section>
              <q-item-label
                >{{ diffMode ? $t('sentenceCard.diffMode[1]') : $t('sentenceCard.diffMode[0]') }}
                {{ $t('sentenceCard.diffMode[2]') }}
              </q-item-label>
            </q-item-section>
          </q-item>
          <q-item v-if="isLoggedIn && openTabUser !== '' && openTabUser !== 'github'" v-close-popup clickable @click="createDraftFromCurrentTree()">
            <q-item-section avatar>
              <q-avatar icon="edit_note" color="secondary" text-color="white" />
            </q-item-section>
            <q-item-section>
              <q-item-label>Add draft from current tree</q-item-label>
            </q-item-section>
          </q-item>
          <q-item v-if="isOwnDraftUser(openTabUser) || (isAdmin && isDraftUser(openTabUser))" v-close-popup clickable @click="deleteCurrentDraft()">
            <q-item-section avatar>
              <q-avatar icon="delete" color="negative" text-color="white" />
            </q-item-section>
            <q-item-section>
              <q-item-label>Delete current draft</q-item-label>
            </q-item-section>
          </q-item>
          <q-item v-if="canChangeSegmentation && canEditCurrentTree" v-close-popup clickable @click="chooseSegmentationOption('MERGE')">
            <q-item-section avatar>
              <q-avatar icon="merge_type" color="primary" text-color="white" />
            </q-item-section>
            <q-item-section>
              <q-item-label>  {{ $t('sentenceSegmentation.segmentationOptions[1]') }}</q-item-label>
            </q-item-section>
          </q-item>
          <q-item v-if="canChangeSegmentation && canEditCurrentTree" v-close-popup clickable @click="chooseSegmentationOption('SPLIT')">
            <q-item-section avatar>
              <q-avatar icon="content_cut" color="primary" text-color="white" />
            </q-item-section>
            <q-item-section>
              <q-item-label> {{ $t('sentenceSegmentation.segmentationOptions[0]') }} </q-item-label>
            </q-item-section>
          </q-item>

          <q-item v-close-popup clickable @click="exportSVG()">
            <q-item-section avatar>
              <q-avatar icon="ion-md-color-palette" color="primary" text-color="white" />
            </q-item-section>
            <q-item-section>
              <q-item-label>{{ $t('sentenceCard.treeSVG') }}</q-item-label>
            </q-item-section>
          </q-item>

          <q-item v-close-popup clickable @click="exportPNG()">
            <q-item-section avatar>
              <q-avatar icon="image" color="primary" text-color="white" />
            </q-item-section>
            <q-item-section>
              <q-item-label>{{ $t('sentenceCard.treePNG') }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-btn-dropdown>
      <q-btn
        v-if="canSaveTreeInProject"
        flat
        round
        dense
        icon="undo"
        :disable="openTabUser === '' || !canEditCurrentTree || !canUndo"
        :class="'undo-button'"
        @click="undo()"
      >
      </q-btn>
      <q-btn
        v-if="canSaveTreeInProject"
        flat
        round
        dense
        icon="ion-redo"
        :disable="openTabUser === '' || !canEditCurrentTree || !canRedo"
        :class="'redo-button'"
        @click="redo()"
      >
      </q-btn>
    </template>
  </q-bar>
  <template>
    <SentenceSegmentation
      v-if="showSentSegmentationDial"
      :sentence-bus="sentenceBus"
      :reactive-sentences-obj="reactiveSentencesObj"
      :user-id="openTabUser"
      :sample-name="(sentenceData.sample_name as string)"
      :segmentation-option="sentenceSegmentationOption"
      @closed="showSentSegmentationDial = false"
    />
  </template>
   <AudioPlayer v-if="isAudio() && openTabUser !== ''"
     :reactive-sentences-obj="(reactiveSentencesObj as reactive_sentences_obj_t)"
     :index="index"
    >
    </AudioPlayer>
    <videoBtn v-if="isVideo() && openTabUser !== ''"
      :reactive-sentences-obj="(reactiveSentencesObj as reactive_sentences_obj_t)"
      :index="index"
    ></videoBtn>
</template>

<script lang="ts">
import TagsMenu from './TagsMenu.vue';
import SentenceSegmentation from './SentenceSegmentation.vue';
import AudioPlayer from './AudioPlayer.vue';
import videoBtn from './videoBtn.vue';

import  { sentenceConllToJson } from 'conllup/lib/conll';

import { mapState, mapWritableState, mapActions } from 'pinia';
import { grewSearchResultSentence_t } from 'src/api/backend-types';
import { useProjectStore } from 'src/pinia/modules/project';
import { useUserStore } from 'src/pinia/modules/user';
import { useGithubStore } from 'src/pinia/modules/github';
import { useTreesStore } from 'src/pinia/modules/trees';
import { notifyError, notifyMessage } from 'src/utils/notify';

import { reactive_sentences_obj_t, sentence_bus_t } from 'src/types/main_types';
import { defineComponent, PropType } from 'vue';

import api from '../../api/backend-api';


export default defineComponent({
  name: 'sentenceToolBar',
  components: {
    TagsMenu,
    SentenceSegmentation,
    AudioPlayer,
    videoBtn,
  },
  props: {
    sentenceBus: {
      type: Object as PropType<sentence_bus_t>,
      required: true,
    },
    reactiveSentencesObj: {
      type: Object as PropType<reactive_sentences_obj_t>,
      required: true,
    },
    index: {
      type: Number as PropType<number>,
      required: true,
    },
    blindAnnotationLevel: {
      type: Number as PropType<number>,
      required: true,
    },
    openTabUser: {
      type: String as PropType<string>,
      required: true,
    },
    sentenceData: {
      type: Object as PropType<grewSearchResultSentence_t>,
      required: true,
    },
    parentOnSave: {
      type: Function as PropType<CallableFunction>,
      required: true,
    },
    parentOnCreateDraft: {
      type: Function as PropType<CallableFunction>,
      required: false,
      default: undefined,
    },
    parentOnDeleteDraft: {
      type: Function as PropType<CallableFunction>,
      required: false,
      default: undefined,
    },
    canUndo: {
      type: Boolean as PropType<boolean>,
      required: true,
    },
    canRedo: {
      type: Boolean as PropType<boolean>,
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
    githubComparisonStatus: {
      type: String as PropType<string>,
      required: false,
      default: undefined,
    }
  },
  data() {
    return {
      EMMETT: 'emmett.strickland',
      showSentSegmentationDial: false,
      sentenceSegmentationOption: 'SPLIT' as 'SPLIT' | 'MERGE',
    }
  },
  computed: {
    ...mapWritableState(useGithubStore, ['reloadCommits']),
    ...mapState(useGithubStore, ['stagedTrees']),
    ...mapWritableState(useTreesStore, ['reloadTrees']),
    ...mapState(useTreesStore, ['audioHidden']),
    ...mapState(useProjectStore, [
      'isAdmin',
      'blindAnnotationMode',
      'canSaveTreeInProject',
      'diffMode',
      'diffUserId',
      'collaborativeMode'
    ]),
    ...mapState(useUserStore, ['username', 'isLoggedIn']),
    ...mapState(useTreesStore, ['sortedSentIds']),
    isBernardCaron() {
      return this.username === 'bernard.l.caron' || this.username === 'kirianguiller';
    },
    recentTreeText() {
      if (this.openTabUser === '') {
        return this.sentenceData.sentence;
      }
      else {
        const sentenceJson = sentenceConllToJson(this.reactiveSentencesObj[this.openTabUser].exportConll());
        return this.generateNewMetaText(sentenceJson).text;
      }
    },
    canChangeSegmentation() {
      return this.isAdmin && this.$route.params.samplename !== undefined // sentence segmentation option is available only in the sample view and only for admin
    },
    canEditCurrentTree() {
      return this.openTabUser === this.username || this.isOwnDraftUser(this.openTabUser);
    },
    canShowSaveAsUsername() {
      return !!this.openTabUser
        && this.openTabUser !== 'github'
        && !this.isOwnDraftUser(this.openTabUser)
        && this.canSaveTreeInProject
        && this.collaborativeMode;
    },
    canShowSaveAsUsernameOrOthersDraft() {
      return this.canShowSaveAsUsername;
    },
    canShowSaveDraftOnly() {
      return this.isOwnDraftUser(this.openTabUser)
        && this.canSaveTreeInProject
        && this.collaborativeMode;
    },
    canShowSaveAsUsernameForOwnDraft() {
      return this.isOwnDraftUser(this.openTabUser)
        && this.canSaveTreeInProject
        && this.collaborativeMode;
    },
    currentTreeStagingInfo() {
      if (!this.openTabUser || this.openTabUser === 'validated' || this.openTabUser === 'github') {
        return undefined;
      }

      const stagingKey = `${this.sentenceData.sent_id}_${this.openTabUser}`;
      return this.stagedTrees[stagingKey];
    },
    activeSentenceStaging() {
      const sentPrefix = `${this.sentenceData.sent_id}_`;
      const activeEntry = Object.entries(this.stagedTrees).find(([key, info]) => {
        return key.startsWith(sentPrefix) && info.status === 'staged';
      });

      if (!activeEntry) {
        return undefined;
      }

      const [key, info] = activeEntry;
      return {
        ...info,
        treeUserId: key.slice(sentPrefix.length),
      };
    },
    canStageCurrentTree() {
      if (this.githubComparisonStatus === 'same') {
        return false;
      }

      const canStageByOwnership = !this.activeSentenceStaging || this.activeSentenceStaging.by === this.username;
      if (!canStageByOwnership) {
        return false;
      }

      if (this.currentTreeStagingInfo?.status === 'pushed' && !this.hasUnsavedChanges) {
        return false;
      }

      return true;
    },
    canUnstageCurrentTree() {
      return this.currentTreeStagingInfo?.status === 'staged';
    },
    stageTooltip() {
      if (this.githubComparisonStatus === 'same') {
        return 'No changes compared to GitHub';
      }

      if (this.currentTreeStagingInfo?.status === 'pushed' && !this.hasUnsavedChanges) {
        return 'Tree already pushed to GitHub and unchanged';
      }

      if (!this.activeSentenceStaging || this.activeSentenceStaging.by === this.username) {
        return 'Save & stage for next GitHub push';
      }

      return `This sentence is already staged by ${this.activeSentenceStaging.by}`;
    },
    unstageTooltip() {
      if (!this.currentTreeStagingInfo || this.currentTreeStagingInfo.status !== 'staged') {
        return 'Tree is not staged';
      }

      return `Unstage tree staged by ${this.currentTreeStagingInfo.by}`;
    },
    pushedUserForSentence() {
      const sentPrefix = `${this.sentenceData.sent_id}_`;
      const pushedEntry = Object.entries(this.stagedTrees)
        .find(([key, info]) => key.startsWith(sentPrefix) && info.status === 'pushed');

      if (!pushedEntry) {
        return '';
      }

      return pushedEntry[0].slice(sentPrefix.length);
    },
    hasUnsavedChanges() {
      if (!this.openTabUser || this.openTabUser === 'validated' || this.openTabUser === 'github') {
        return false;
      }

      const localServerTree = this.sentenceData.conlls[this.openTabUser];
      const reactiveTree = this.reactiveSentencesObj[this.openTabUser];
      if (!localServerTree || !reactiveTree) {
        return false;
      }

      return reactiveTree.exportConll() !== localServerTree.trim();
    },
  },
  methods: {
    ...mapActions(useTreesStore, ['generateNewMetaText']),
    openStatisticsDialog() {
      this.sentenceBus.emit('open:statisticsDialog', {
        userId: this.openTabUser,
      });
    },
    openMultiEditDialog() {
      this.sentenceBus.emit('open:openMultiEditDialog', {
        userId: this.openTabUser,
      });
    },
    exportSVG() {
      this.sentenceBus.emit('export:SVG', { userId: this.openTabUser });
    },
    exportPNG() {
      this.sentenceBus.emit('export:PNG', { userId: this.openTabUser });
    },
    openConllDialog() {
      this.sentenceBus.emit('open:conlluDialog', { userId: this.openTabUser });
    },
    openTableConllDialog() {
      this.sentenceBus.emit('open:tableConlluDialog', { userId: this.openTabUser });
    },
    openMetaDialog() {
      this.sentenceBus.emit('open:metaDialog', { userId: this.openTabUser });
    },
    undo() {
      if (this.openTabUser !== '') {
        this.sentenceBus.emit('action:undo', {
          userId: this.openTabUser,
        });
      }
    },
    redo() {
      if (this.openTabUser !== '') {
        this.sentenceBus.emit('action:redo', {
          userId: this.openTabUser,
        });
      }
    },
    toggleDiffMode() {
      this.diffMode = !this.diffMode;
      if (!this.diffUserId) {
        this.diffUserId = this.openTabUser;
      }
    },
    isOwnDraftUser(userId: string) {
      return !!userId && userId.startsWith(`${this.username}_draft`);
    },
    isDraftUser(userId: string) {
      return !!userId && userId.includes('_draft');
    },
    isOthersDraft(userId: string) {
      return this.isDraftUser(userId) && !this.isOwnDraftUser(userId);
    },
    createDraftFromCurrentTree() {
      if (this.parentOnCreateDraft) {
        this.parentOnCreateDraft();
      }
    },
    deleteCurrentDraft() {
      if (this.parentOnDeleteDraft) {
        this.parentOnDeleteDraft();
      }
    },
    saveTree(mode: string) {
      this.parentOnSave(mode);
    },
    saveDraftAndAsUsername() {
      // First save the draft itself, then save as username
      this.parentOnSave('');
      setTimeout(() => {
        this.parentOnSave(this.username);
      }, 100);
    },
    saveTreeWithGitAdd() {
      this.parentOnSave('', { gitAdd: true });
    },
    unstageCurrentTree() {
      const currentTreeStagingInfo = this.currentTreeStagingInfo;

      if (!this.sentenceData.sample_name || !this.openTabUser || !currentTreeStagingInfo || currentTreeStagingInfo.status !== 'staged') {
        return;
      }

      api
        .unstageTree(this.$route.params.projectname as string, {
          sample_name: this.sentenceData.sample_name,
          sent_id: this.sentenceData.sent_id,
          tree_user_id: this.openTabUser,
        })
        .then(() => {
          const githubStore = useGithubStore();
          githubStore.clearStaging(this.sentenceData.sent_id, this.openTabUser);
          this.reloadCommits += 1;
          notifyMessage({
            position: 'top',
            message: 'Tree unstaged',
            icon: 'cloud_off',
            type: 'positive',
          });
        })
        .catch((error) => {
          notifyError({ error, caller: 'SentenceToolBar.unstageCurrentTree' });
        });
    },
    ignoreGithubReferenceTree(showNotification = true, keepTreeUserId = '') {
      if (!this.sentenceData.sample_name) {
        return;
      }

      api
        .deleteGithubReferenceTree(this.$route.params.projectname as string, this.sentenceData.sample_name, {
          sentId: this.sentenceData.sent_id,
          keepTreeUserId,
        })
        .then(() => {
          this.reloadCommits += 1;
          this.reloadTrees = true;
          if (showNotification) {
            notifyMessage({
              position: 'top',
              message: 'GitHub tree ignored for this sentence',
              icon: 'delete',
              type: 'positive',
            });
          }
        })
        .catch((error) => {
          notifyError({ error, caller: 'SentenceToolBar.ignoreGithubReferenceTree' });
        });
    },
    acceptGithubReferenceTree() {
      if (!this.sentenceData.sample_name || !this.reactiveSentencesObj.github) {
        return;
      }

      const targetUser = this.pushedUserForSentence || this.username;
      if (!targetUser) {
        notifyError({ error: 'No user found to accept this GitHub tree', caller: 'SentenceToolBar.acceptGithubReferenceTree' });
        return;
      }

      const sourceConll = this.reactiveSentencesObj.github.exportConll();
      const updatedConll = sourceConll
        .split('\n')
        .map((line: string) => {
          if (line.startsWith('# user_id =')) {
            return `# user_id = ${targetUser}`;
          }
          if (line.startsWith('# timestamp =')) {
            return `# timestamp = ${Math.round(Date.now())}`;
          }
          return line;
        })
        .join('\n');

      api
        .updateTree(this.$route.params.projectname as string, this.sentenceData.sample_name, {
          conll: updatedConll,
          userId: targetUser,
          updateCommit: true,
          sentId: this.sentenceData.sent_id,
          pinToGithub: true,
        })
        .then(() => {
          this.ignoreGithubReferenceTree(false, targetUser);
          notifyMessage({
            position: 'top',
            message: `GitHub tree accepted as ${targetUser}`,
            icon: 'cloud_done',
            type: 'positive',
          });
        })
        .catch((error) => {
          notifyError({ error, caller: 'SentenceToolBar.acceptGithubReferenceTree' });
        });
    },
    chooseSegmentationOption(option: 'SPLIT' | 'MERGE') {
      this.showSentSegmentationDial = true;
      this.sentenceSegmentationOption = option;
    },
    isAudio() {
      const [conllData] = Object.values(this.sentenceData.conlls)
      const soundUrl= conllData.match(/sound_url = (.*?)\n/)
      return soundUrl !== null
    },
    hasAlign(){
      const [conllData] = Object.values(this.sentenceData.conlls)
      const Align = conllData.match(/(?:AlignBegin|WordAlignmentBegin)=(\d+)\|(?:AlignEnd|WordAlignmentEnd)=(\d+)(?:\||\n|$)/)
      return Align !== null
    },
    isVideo() {
      const [conllData] = Object.values(this.sentenceData.conlls)
      const videoUrl= conllData.match(/video_url = (.*?)\n/)
      return videoUrl !== null
    },
    saveAndShareLink() {
      const projectname = this.$route.params.projectname;
      const samplename = this.$route.params.samplename;
      const sentId = encodeURIComponent(this.sentenceData.sent_id);
      
      const url = `${window.location.origin}/#/${projectname}/${samplename}?sent=${sentId}`;
      navigator.clipboard.writeText(url.toString()).then(() => {
        this.$q.notify({ type: 'positive', message: 'link copied in your clipboard' });
      }).catch((err) => {
        this.$q.notify({ type: 'negative', message: 'linkCopyError :' + err.toString() });
      });
    }
  }
});
</script>
