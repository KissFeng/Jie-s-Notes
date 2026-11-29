<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'

interface QuestionOption {
  key: string
  text: string
}

interface QuestionItem {
  id: string
  section: string
  type: string
  number: number
  question: string
  answer: string
  analysis?: string
  options?: QuestionOption[]
}

interface KpEntry {
  key: string
  title: string
  docUrl: string
  summary: string
  questionIds: string[]
}

const props = withDefaults(
  defineProps<{
    kp?: string
    ids?: string
    title?: string
    course?: 'architecture' | 'mobile'
  }>(),
  {
    course: 'architecture',
  }
)

const COURSE_CONFIG = {
  architecture: {
    questionsUrl: '/data/architecture-questions.json',
    kpUrl: '/data/architecture-kp.json',
    quizUrl: '/exercises/architecture-quiz.html',
  },
  mobile: {
    questionsUrl: '/data/mobile-app-questions.json',
    kpUrl: '/data/mobile-app-kp.json',
    quizUrl: '/exercises/mobile-app-quiz.html',
  },
} as const

// Module-level cache per course so all <Kp> instances share one fetch
const dataCache: Record<
  string,
  {
    questionsPromise?: Promise<QuestionItem[]>
    kpPromise?: Promise<Record<string, KpEntry>>
  }
> = {}

function getCache(courseKey: string) {
  if (!dataCache[courseKey]) dataCache[courseKey] = {}
  return dataCache[courseKey]
}

function loadQuestions(courseKey: 'architecture' | 'mobile'): Promise<QuestionItem[]> {
  const cache = getCache(courseKey)
  if (!cache.questionsPromise) {
    cache.questionsPromise = fetch(COURSE_CONFIG[courseKey].questionsUrl)
      .then((r) => (r.ok ? r.json() : []))
      .catch(() => [])
  }
  return cache.questionsPromise
}

function loadKpMap(courseKey: 'architecture' | 'mobile'): Promise<Record<string, KpEntry>> {
  const cache = getCache(courseKey)
  if (!cache.kpPromise) {
    cache.kpPromise = fetch(COURSE_CONFIG[courseKey].kpUrl)
      .then((r) => (r.ok ? r.json() : {}))
      .catch(() => ({}))
  }
  return cache.kpPromise
}

const quizUrl = computed(() => COURSE_CONFIG[props.course].quizUrl)

const allQuestions = ref<QuestionItem[]>([])
const kpMap = ref<Record<string, KpEntry>>({})
const loaded = ref(false)
const showModal = ref(false)
const showHover = ref(false)
const revealed = ref<Record<string, boolean>>({})

const kpInfo = computed(() => (props.kp ? kpMap.value[props.kp] : undefined))

const targetIds = computed<string[]>(() => {
  if (props.ids) {
    return props.ids
      .split(',')
      .map((s) => s.trim())
      .filter(Boolean)
  }
  return kpInfo.value?.questionIds || []
})

const matchedQuestions = computed(() => {
  if (!targetIds.value.length || !allQuestions.value.length) return []
  const set = new Set(targetIds.value)
  return allQuestions.value.filter((q) => set.has(q.id))
})

const modalTitle = computed(() => props.title || kpInfo.value?.title || '关联真题')

function openModal() {
  showHover.value = false
  showModal.value = true
}

function closeModal() {
  showModal.value = false
}

function toggleAnswer(id: string) {
  revealed.value[id] = !revealed.value[id]
}

function onKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && showModal.value) {
    closeModal()
  }
}

onMounted(async () => {
  const [qs, map] = await Promise.all([loadQuestions(props.course), loadKpMap(props.course)])
  allQuestions.value = qs
  kpMap.value = map
  loaded.value = true
  window.addEventListener('keydown', onKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', onKeydown)
})
</script>

<template>
  <span
    class="kp-wrap"
    @mouseenter="showHover = true"
    @mouseleave="showHover = false"
  >
    <span
      class="kp-trigger"
      role="button"
      tabindex="0"
      @click="openModal"
      @keydown.enter.prevent="openModal"
      @keydown.space.prevent="openModal"
    >
      <slot />
    </span>

    <span v-if="showHover && loaded && matchedQuestions.length > 0" class="kp-tooltip">
      📌 关联 {{ matchedQuestions.length }} 道真题 · 点击查看
    </span>

    <Teleport to="body">
      <div v-if="showModal" class="kp-backdrop" @click.self="closeModal">
        <div class="kp-modal" role="dialog" aria-modal="true">
          <div class="kp-modal-header">
            <div class="kp-modal-title-wrap">
              <span class="kp-modal-title">📌 {{ modalTitle }}</span>
              <span class="kp-badge">共 {{ matchedQuestions.length }} 题</span>
            </div>
            <button class="kp-close" type="button" aria-label="关闭" @click="closeModal">✕</button>
          </div>

          <div class="kp-modal-body">
            <div v-if="!loaded" class="kp-empty">正在加载关联题目...</div>
            <div v-else-if="matchedQuestions.length === 0" class="kp-empty">暂无关联题目</div>
            <div v-else class="kp-q-list">
              <div v-for="q in matchedQuestions" :key="q.id" class="kp-q-card">
                <div class="kp-q-meta">
                  <span class="kp-q-tag">{{ q.section }}</span>
                  <span class="kp-q-num">第 {{ q.number }} 题</span>
                </div>
                <div class="kp-q-stem">{{ q.question }}</div>
                <ul v-if="q.options && q.options.length" class="kp-q-options">
                  <li v-for="opt in q.options" :key="opt.key">
                    <span class="kp-opt-key">{{ opt.key }}.</span> {{ opt.text }}
                  </li>
                </ul>
                <div class="kp-q-actions">
                  <button
                    class="kp-toggle-btn"
                    type="button"
                    @click="toggleAnswer(q.id)"
                  >
                    {{ revealed[q.id] ? '收起答案' : '显示答案与解析' }}
                  </button>
                </div>
                <div v-if="revealed[q.id]" class="kp-q-answer">
                  <div><strong>参考答案：</strong><span class="kp-ans-text">{{ q.answer }}</span></div>
                  <div v-if="q.analysis" class="kp-ans-analysis">
                    <strong>解析：</strong>{{ q.analysis }}
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="kp-modal-footer">
            <a :href="quizUrl" target="_blank" class="kp-quiz-link">
              前往做题版实战演练 →
            </a>
          </div>
        </div>
      </div>
    </Teleport>
  </span>
</template>

<style scoped>
.kp-wrap {
  position: relative;
  display: inline;
}

.kp-trigger {
  border-bottom: 1.5px dashed var(--vp-c-brand-1);
  padding-bottom: 1px;
  cursor: pointer;
  transition: background-color 0.15s ease, color 0.15s ease;
  border-radius: 2px;
}

.kp-trigger:hover {
  background-color: var(--vp-c-brand-soft);
  color: var(--vp-c-brand-1);
}

.kp-tooltip {
  position: absolute;
  left: 50%;
  bottom: calc(100% + 6px);
  transform: translateX(-50%);
  white-space: nowrap;
  z-index: 40;
  padding: 4px 10px;
  font-size: 12px;
  line-height: 1.4;
  font-weight: 500;
  color: var(--vp-c-text-1);
  background: var(--vp-c-bg-elv);
  border: 1px solid var(--vp-c-border);
  border-radius: 6px;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.15);
  pointer-events: none;
}

@media (hover: none) {
  .kp-tooltip {
    display: none;
  }
}

.kp-backdrop {
  position: fixed;
  inset: 0;
  z-index: 200;
  background: rgba(0, 0, 0, 0.55);
  backdrop-filter: blur(2px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 16px;
}

.kp-modal {
  width: 100%;
  max-width: 720px;
  max-height: 84vh;
  background: var(--vp-c-bg);
  border: 1px solid var(--vp-c-border);
  border-radius: 12px;
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.kp-modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 14px 18px;
  border-bottom: 1px solid var(--vp-c-divider);
  background: var(--vp-c-bg-soft);
}

.kp-modal-title-wrap {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-wrap: wrap;
}

.kp-modal-title {
  font-size: 16px;
  font-weight: 600;
  color: var(--vp-c-text-1);
}

.kp-badge {
  font-size: 12px;
  padding: 2px 8px;
  border-radius: 999px;
  background: var(--vp-c-brand-soft);
  color: var(--vp-c-brand-1);
  font-weight: 500;
}

.kp-close {
  border: none;
  background: transparent;
  color: var(--vp-c-text-2);
  font-size: 18px;
  line-height: 1;
  padding: 4px 8px;
  cursor: pointer;
  border-radius: 6px;
}

.kp-close:hover {
  background: var(--vp-c-default-soft);
  color: var(--vp-c-text-1);
}

.kp-modal-body {
  padding: 16px 18px;
  overflow-y: auto;
  flex: 1;
}

.kp-empty {
  text-align: center;
  color: var(--vp-c-text-2);
  padding: 32px 0;
}

.kp-q-list {
  display: flex;
  flex-direction: column;
  gap: 14px;
}

.kp-q-card {
  border: 1px solid var(--vp-c-divider);
  border-radius: 10px;
  padding: 14px;
  background: var(--vp-c-bg-soft);
}

.kp-q-meta {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
  font-size: 12px;
}

.kp-q-tag {
  padding: 2px 8px;
  border-radius: 4px;
  background: var(--vp-c-default-soft);
  color: var(--vp-c-text-1);
  font-weight: 500;
}

.kp-q-num {
  color: var(--vp-c-text-2);
}

.kp-q-stem {
  font-size: 14px;
  line-height: 1.6;
  color: var(--vp-c-text-1);
  white-space: pre-wrap;
}

.kp-q-options {
  list-style: none;
  padding: 0;
  margin: 10px 0 0;
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 13.5px;
  color: var(--vp-c-text-2);
}

.kp-opt-key {
  font-weight: 600;
  color: var(--vp-c-text-1);
}

.kp-q-actions {
  margin-top: 10px;
}

.kp-toggle-btn {
  font-size: 12.5px;
  padding: 4px 10px;
  border-radius: 6px;
  border: 1px solid var(--vp-c-brand-1);
  background: transparent;
  color: var(--vp-c-brand-1);
  cursor: pointer;
  transition: all 0.15s ease;
}

.kp-toggle-btn:hover {
  background: var(--vp-c-brand-soft);
}

.kp-q-answer {
  margin-top: 10px;
  padding: 10px 12px;
  border-radius: 8px;
  background: var(--vp-c-bg);
  border: 1px solid var(--vp-c-divider);
  font-size: 13.5px;
  line-height: 1.6;
  color: var(--vp-c-text-1);
  white-space: pre-wrap;
}

.kp-ans-text {
  color: var(--vp-c-brand-1);
  font-weight: 600;
}

.kp-ans-analysis {
  margin-top: 6px;
  color: var(--vp-c-text-2);
}

.kp-modal-footer {
  padding: 12px 18px;
  border-top: 1px solid var(--vp-c-divider);
  display: flex;
  justify-content: flex-end;
  background: var(--vp-c-bg-soft);
}

.kp-quiz-link {
  font-size: 13px;
  font-weight: 500;
  color: var(--vp-c-brand-1);
  text-decoration: none;
}

.kp-quiz-link:hover {
  text-decoration: underline;
}
</style>
