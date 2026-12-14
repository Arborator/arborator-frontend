<template>
  <q-dialog :model-value="uploadDialModel" persistent>
    <q-card style="min-width: 70vw">
      <q-bar class="bg-primary text-white">
        <q-space />
        <q-btn v-close-popup="10" dense flat icon="close" @click="closeDialog()">
          <q-tooltip content-class="bg-white text-primary">close</q-tooltip>
        </q-btn>
      </q-bar>
      <q-card-section class="q-gutter-y-md">
        <q-tabs v-model="tab" dense class="text-grey" active-color="primary" indicator-color="primary" align="justify" narrow-indicator>
          <q-tab name="inputFile" icon="description" :label="$t('uploadSample.inputFile')" />
          <q-tab name="inputText" icon="title" :label="$t('uploadSample.inputText')" />
        </q-tabs>
        <q-tab-panels v-model="tab">
          <q-tab-panel name="inputFile">
            <q-file
              v-model="uploadSample.attachment.file"
              :label="$t('uploadSample.uploadFileLabel')"
              use-chips
              outlined
              :loading="uploadSample.submitting"
              multiple
              input-style="height:100px"
              @update:model-value="preprocess"
            >
              <template #prepend>
                <q-icon name="attach_file" />
              </template>
            </q-file>
          </q-tab-panel>
          <q-tab-panel class="q-gutter-md" name="inputText">
            <q-select outlined v-model="option" :label="$t('uploadSample.tokenizeSelect')" :options="tokenizeOptions" />
            <div v-if="option">
              <q-select
                v-if="option.value === 'plainText'"
                outlined
                :label="$t('uploadSample.languageSelect')"
                v-model="lang"
                :options="langOptions"
              />
              <div v-if="option.value === 'vertical'" class="text-body1">
                {{ $t('uploadSample.verticalHint') }}
              </div>
              <div v-if="option.value === 'horizontal'" class="text-body1">
                {{ $t('uploadSample.horizontalHint') }}
              </div>
            </div>
            <q-input outlined v-model="text" type="textarea" :label="$t('uploadSample.text')" />
            <q-input 
              outlined
              v-model="sampleName" 
              :label="$t('uploadSample.sampleName')"
              lazy-rules
              :rules="[value => !checkFilename(value) || checkFilename(value)]"
            />
          </q-tab-panel>
        </q-tab-panels>
        <q-separator />
        <div v-if="collaborativeMode" class="q-px-md q-gutter-sm">
          <q-radio v-model="importMode" val="username" label="Import with username" />
          <q-radio v-model="importMode" val="usernameDraft" label="Import with username draft" />
          <q-radio v-if="isSynchronized" v-model="importMode" val="usernameAndStageAll" label="Import with username and stage all" />
          <q-radio v-model="importMode" val="chosenName" :label="$t('uploadSample.importWithChosenName')" />
        </div>
        <q-input
          v-if="importMode === 'chosenName'"
          outlined
          dense
          class="q-px-md"
          v-model="customUserId"
          :label="$t('uploadSample.customUsername')"
          :error="!!customUserIdError"
          :error-message="customUserIdError"
        />
        <q-item>
          <q-item-section side top>
            <q-checkbox v-model="rtl" />
          </q-item-section>
          <q-item-section>
            <q-item-label>RTL configuration </q-item-label>
            <q-item-label caption>
              Apply Right To Left script configuration to the sample
            </q-item-label>
          </q-item-section>
        </q-item>
      </q-card-section>
      <q-card-section class="q-pa-md">
        <div class="row justify-center" v-if="tab === 'inputFile'">
          <q-btn
            no-caps
            color="primary"
            icon="cloud_upload"
            label="Upload sample"
            :loading="uploadSample.submitting"
            :disable="disableUploadBtn"
            @click="uploadSamples()"
          >
            <q-tooltip v-if="uploadSample.attachment.file.length == 0" content-class="text-white bg-primary">
              {{ $t('uploadSample.uploadFileTooltip') }}
            </q-tooltip>
          </q-btn>
        </div>
        <div v-else class="row justify-center">
          <q-btn 
            no-caps
            v-close-popup 
            :disable="!disableTokenizeBtn" 
            label="Tokenize"
            color="primary" 
            @click="tokenizeSample" 
            />
        </div>
      </q-card-section>
    </q-card>
  </q-dialog>
  <q-dialog v-model="hasNewFeatures">
    <DetectedTagSetDial 
      :new-feats="newFeatsList" 
      :new-pos="newPosList" 
      :new-rel="newRelationsList" 
      :new-misc="newMiscList"
      @reload-tags-list="reloadDetectedTagsList" 
    />
  </q-dialog>
</template>

<script lang="ts">
import { sentenceConllToJson } from 'conllup/lib/conll';
import { mapState } from 'pinia';
import { sample_t } from 'src/api/backend-types';
import { useProjectStore } from 'src/pinia/modules/project';
import { useUserStore } from 'src/pinia/modules/user';
import { notifyError, notifyMessage } from 'src/utils/notify';
import { PropType, defineComponent } from 'vue';

import api from '../../api/backend-api';
import { useModelWrapper } from '../../composables/modelWrapper.js';
import DetectedTagSetDial from './DetectedTagSetDial.vue';
import { checkFilename } from 'src/utils/misc';

export default defineComponent({
  components: {
    DetectedTagSetDial,
  },
  emits: ['uploaded:sample', 'update:uploadDial'],
  props: {
    uploadDial: {
      type: Boolean as PropType<boolean>,
      required: true,
    },
    samples: {
      type: Object as PropType<sample_t[]>,
      required: true,
    },
    syncGithubRepo: {
      type: String as PropType<string>,
      required: false,
    },
  },
  setup(props, { emit }) {
    return {
      uploadDialModel: useModelWrapper(props, emit, 'uploadDial'),
    };
  },
  data() {
    const uploadSample: {
      submitting: boolean;
      attachment: { name: string | null; file: File[] };
    } = {
      submitting: false,
      attachment: { name: null, file: [] },
    };
    const tokenizeOptions = [
      { value: 'plainText', label: this.$t('uploadSample.tokenizeOptions[0]') },
      { value: 'horizontal', label: this.$t('uploadSample.tokenizeOptions[1]') },
      { value: 'vertical', label: this.$t('uploadSample.tokenizeOptions[2]') },
    ];
    const option: { value: string; label: string } = { value: '', label: '' };
    const lang: { value: string; label: string } = { value: '', label: '' };
    const langOptions = [
      { value: 'en', label: this.$t('uploadSample.languageOptions[0]') },
      { value: 'fr', label: this.$t('uploadSample.languageOptions[1]') },
    ];
    const samplesWithoutSentIds: string[] = [];
    return {
      files: null,
      uploadSample,
      tab: 'inputFile',
      tokenizeOptions,
      option,
      text: '',
      langOptions,
      lang,
      sampleName: '',
      customUserId: '',
      warningMessage: '',
      generateNewSentIds: false,
      samplesWithoutSentIds,
      rtl: false,
      userId: 'username',
      importMode: 'username',
      featsList: [] as string[], 
      miscList: [] as string[],
      posList: [] as string[],
      relationsList: [] as string[],
      newFeatsList: [] as string[],
      newMiscList: [] as string[],
      newPosList: [] as string[],
      newRelationsList: [] as { value: string, index: number }[],
      checkFilename: checkFilename,
      isSynchronized: false,
      hasGithubAccess: false,
    };
  },

  computed: {
    ...mapState(useUserStore, ['username', 'reservedUserIds']),
    ...mapState(useProjectStore, ['blindAnnotationMode', 'collaborativeMode', 'annotationFeatures', 'isAllowdedToSync']),
    projectName(): string {
      return this.$route.params.projectname as string;
    },
    disableTokenizeBtn() {
      if (!this.isChosenNameValid) {
        return false;
      }
      if (this.option.value == 'plainText') {
        return this.text && !checkFilename(this.sampleName) && this.lang.value;
      } else {
        return this.text && !checkFilename(this.sampleName);
      }
    },
    disableUploadBtn() {
      if (!this.isChosenNameValid) {
        return true;
      }
      if (this.samplesWithoutSentIds.length > 0) {
        return !this.generateNewSentIds;
      }
      return this.uploadSample.attachment.file.length === 0;
    },
    customUserIdError(): string {
      if (this.importMode !== 'chosenName') {
        return '';
      }
      const customUserId = this.customUserId.trim();
      if (customUserId && this.reservedUserIds.includes(customUserId)) {
        return `${customUserId} ${this.$t('uploadSample.reservedUsernameError')}`;
      }
      return '';
    },
    isChosenNameValid(): boolean {
      return this.importMode !== 'chosenName'
        || (this.customUserId.trim() !== '' && this.customUserIdError === '');
    },

    hasNewFeatures() {
      return this.newFeatsList.length >  0 || this.newPosList.length > 0 || this.newRelationsList.length > 0 || this.newMiscList.length > 0;
    }
  },
  watch: {
    projectName: {
      immediate: true,
      handler() {
        this.loadSyncInfo();
      },
    },
  },
  methods: {
    loadSyncInfo() {
      api
        .getSynchronizedGithubRepository(this.projectName)
        .then((response) => {
          if (response.data && response.data.repositoryName) {
            this.isSynchronized = true;
            this.hasGithubAccess = response.data.hasGithubAccess ?? false;
          } else {
            this.isSynchronized = false;
            this.hasGithubAccess = false;
          }
        })
        .catch(() => {
          this.isSynchronized = false;
          this.hasGithubAccess = false;
        });
    },
    async preprocess() {
      this.warningMessage = '';
      this.samplesWithoutSentIds = [];

      for (const file of this.uploadSample.attachment.file) {
        if (file.name.split('.').pop() !== 'conllu') {
          this.warningMessage += `${file.name} is not a conllu file.\n`;
          this.uploadSample.attachment.file = [];
          this.$q.notify({
            message: this.warningMessage,
            position: 'top',
            color: 'warning',
            timeout: 5000,
            closeBtn: 'X',
          });
          return;
        }
        const content = await this.readFileContent(file);
        const sampleName = file.name.split('.conllu')[0];
        this.checkSentIdsErrors(content as string, sampleName);
      }
      if (this.samplesWithoutSentIds.length > 0) {
        this.triggerFormatErrors();
      }
    },
    async readFileContent(file: File) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = () => {
          const content = (reader as { result: string }).result;
          resolve(content);
        };
        reader.onerror = () => {
          reject();
        };
        reader.readAsText(file, 'UTF-8');
      });
    },
    checkSentIdsErrors(fileContent: string, sampleName: string) {
      const sentIds: any[] = [];
      const sentences = fileContent.replace(/[\r]/g, "").split(/\n\n/).filter((sentence) => sentence);
      for (const sentence of sentences) {
        const sentId = sentenceConllToJson(sentence)['metaJson']['sent_id'];
        if (sentId) {
          sentIds.push(sentId);
        }
      }
      if (sentences.length !== sentIds.length) this.samplesWithoutSentIds.push(sampleName);
    },
    triggerFormatErrors() {
      this.samplesWithoutSentIds.forEach((sampleName) => {
        this.warningMessage += `"${sampleName}" has sentences without sent_id.\n`;
      });
      this.warningMessage += ` Do want to generate sentences automatically`;
      this.$q.notify({
        message: this.warningMessage,
        position: 'top',
        color: 'warning',
        timeout: 5000,
        closeBtn: 'X',
        actions: [
          {
            label: 'Continue',
            handler: () => {
              this.generateNewSentIds = true;
            },
          },
          {
            label: 'Dismiss',
            handler: () => {
              this.uploadDialModel = false;
            },
          },
        ],
      });
    },
    commitNewSamples(new_samples: string[]) {
      const data = { new_samples: new_samples }
      if (new_samples.length > 0) {
        api
        .commitNewSamples(this.$route.params.projectname as string, data)
        .then((response) => {
          notifyMessage({ message: `${new_samples.length} new samples pushed to Github`});
        })
      }
    },
    uploadSamples() {
      const form = new FormData();
      if (!this.collaborativeMode) this.customUserId = 'validated';
      this.uploadSample.submitting = true;
      for (const file of this.uploadSample.attachment.file) {
        form.append('files', file);
        console.log ("======UploadDialog/uploadSamples======" + JSON.stringify(file));
      }
      form.append('userId', this.selectedUserId());
      form.append('rtl', JSON.stringify(this.rtl));
      form.append('importMode', this.importMode);
      if (this.generateNewSentIds) {
        form.append('samplesWithoutSentIds', JSON.stringify(this.samplesWithoutSentIds));
      }
      api
        .uploadSample(this.$route.params.projectname as string, form)
        .then((response) => {
          this.uploadSample.attachment.file = [];
          this.$emit('uploaded:sample'); // tell to the parent that a new sample was uploaded and to fetch all samples
          this.uploadDialModel = false;
          this.uploadSample.submitting = false;
          this.featsList = response.data.data.feats;
          this.miscList = response.data.data.misc;
          this.posList = response.data.data.pos;
          this.relationsList = response.data.data.relations;
          this.checkNewFeats();
          notifyMessage({ message: 'upload success' });
        })
        .catch((error) => {
          if (error.response) {
            error.message = error.response.data.message;
            notifyError({ error: error.message });
          }
          this.$emit('uploaded:sample'); 
          this.uploadSample.submitting = false;
          this.uploadDialModel = false;
        });
    },
    checkNewFeats() {
      const annotationUpos = this.annotationFeatures.UPOS;
      const annotationFeats = Object.values(this.annotationFeatures.FEATS).map(feat => feat.name);
      const annotationMisc = Object.values(this.annotationFeatures.MISC).map(misc => misc.name);
      const deprels = this.annotationFeatures.DEPREL;
      const joins = deprels.map(({ join }) => join || '');
      // Keep the separators in the split result:
      // [part1, join1, part2, join2, part3...]
      const splitRegex = new RegExp(`([${joins.filter(join => join).map(j => j.replace(/\\/g, '\\\\')).join('')}])`, 'g');

      this.newPosList = this.posList.filter(pos => !annotationUpos.includes(pos));
      this.newFeatsList = this.featsList.filter(feat => !annotationFeats.includes(feat));
      this.newMiscList = this.miscList.filter(misc => !annotationMisc.includes(misc));
      
      // Each part goes to the DEPREL slot of the separator before it, not to the slot of the same position:
      // in 'mod@appos', 'appos' belongs to the slot joined by '@' (deep), not the second one (subrel).
      // When several slots share a separator, the n-th part after it goes to the n-th of these slots.
      for (const relation of this.relationsList) {
        const pieces = relation.split(splitRegex);
        const seen: Record<string, number> = {};
        for (let k = 0; k < pieces.length; k += 2) {
          const subRel = pieces[k];
          const join = k === 0 ? '' : pieces[k - 1];
          seen[join] = (seen[join] ?? 0) + 1;
          if (!subRel) continue;
          // Find all DEPREL indices that use this join
          const slots = joins
            .map((slotJoin, slot) => slotJoin === join ? slot : -1)
            .filter(slot => slot >= 0);
          if (!slots.length) continue;
          const index = slots[Math.min(seen[join] - 1, slots.length - 1)];
          if (deprels[index].values.includes(subRel)) continue;
          if (!this.newRelationsList.some(rel => rel.value === subRel && rel.index === index))
            this.newRelationsList.push({ value: subRel, index: index });
        }
      }
    },
    tokenizeSample() {
      const data = {
        username: this.selectedUserId(),
        text: this.text.normalize('NFC'),
        option: this.option.value,
        lang: this.lang.value,
        rtl: this.rtl,
        sampleName: this.sampleName,
        importMode: this.importMode,
      };
      api
        .tokenizeSample(this.$route.params.projectname as string, data)
        .then((response) => {
          notifyMessage({ message: 'upload success' });
          this.$emit('uploaded:sample');
          this.uploadDialModel = false;
        })
        .catch((error) => {
          notifyError({ error, caller: 'tokenizeSample' });
        });
    },
    selectedUserId() {
      return this.importMode === 'chosenName' ? this.customUserId.trim() : this.username;
      // if (!this.collaborativeMode) {
      //   return 'validated';
      // }
      // return this.username;
    },
    closeDialog() {
      this.uploadDialModel = false;
      this.uploadSample.attachment.file = [];
    },
    reloadDetectedTagsList() {
      this.newFeatsList = [];
      this.newPosList = [];
      this.newRelationsList = [];
      this.newMiscList = [];
    }
  },
});
</script>

