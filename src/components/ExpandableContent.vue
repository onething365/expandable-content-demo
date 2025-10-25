<!-- ExpandableContent.vue -->
<template>
  <div class="expandable-content">
    <div ref="contentRef" class="content" :class="{ collapsed: !isExpanded }">
      <slot></slot>
    </div>
    <button v-if="showToggle" @click="toggleExpanded" class="toggle-btn">
      {{ isExpanded ? '收起' : '展开' }}
    </button>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick, onUnmounted } from 'vue'

const contentRef = ref(null)
const isExpanded = ref(false)
const showToggle = ref(false)

const checkOverflow = () => {
  if (!contentRef.value) return

  const contentEl = contentRef.value

  // 先确保内容完全展开以测量真实高度
  contentEl.style.webkitLineClamp = 'unset'
  contentEl.style.maxHeight = 'none'
  contentEl.classList.remove('collapsed')

  // 使用 nextTick 确保样式已应用
  nextTick(() => {
    const fullHeight = contentEl.scrollHeight
    const lineHeight = parseInt(getComputedStyle(contentEl).lineHeight)

    // 恢复单行限制
    contentEl.classList.add('collapsed')
    contentEl.style.webkitLineClamp = '1'

    // 如果内容高度超过一行高度，说明需要展开按钮
    // 这里使用 1.5 倍行高作为阈值，避免因 padding 等因素导致的误判
    showToggle.value = fullHeight > lineHeight * 1.5

    // 如果不需要显示按钮，确保内容完全展开
    if (!showToggle.value) {
      isExpanded.value = true
    }
  })
}

const toggleExpanded = () => {
  isExpanded.value = !isExpanded.value
}

const handleResize = () => {
  checkOverflow()
}

onMounted(() => {
  nextTick(() => {
    checkOverflow()
    window.addEventListener('resize', handleResize)
  })
})

onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
})
</script>

<style scoped>
.expandable-content {
  width: 100%;
}

.content {
  line-height: 1.6;
  overflow: hidden;
  transition: all 0.3s ease;
}

.content.collapsed {
  display: -webkit-box;
  -webkit-line-clamp: 1;
  -webkit-box-orient: vertical;
  max-height: calc(1.6em * 1); /* 基于行高计算最大高度 */
}

.toggle-btn {
  padding: 6px 12px;
  margin-top: 8px;
  font-size: 0.9rem;
  color: white;
  background: #3498db;
  border: none;
  border-radius: 4px;
  transition: background 0.3s;
  cursor: pointer;
}

.toggle-btn:hover {
  background: #2980b9;
}
</style>
