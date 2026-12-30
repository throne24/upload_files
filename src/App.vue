<script setup>
import { onBeforeUnmount, onMounted } from 'vue'
import { RouterLink, RouterView } from 'vue-router'
import ToastStack from './components/ToastStack.vue'
import beianIcon from './assets/beian-icon.png'

// 防止把文件拖到页面空白处时，浏览器直接打开文件
function blockWindowDrop(event) {
  event.preventDefault()
}

onMounted(() => {
  window.addEventListener('dragover', blockWindowDrop)
  window.addEventListener('drop', blockWindowDrop)
})

onBeforeUnmount(() => {
  window.removeEventListener('dragover', blockWindowDrop)
  window.removeEventListener('drop', blockWindowDrop)
})
</script>

<template>
  <div class="page">
    <header class="site-head">
      <RouterLink class="brand" to="/files" aria-label="返回文件库">
        <span class="logo" aria-hidden="true">易</span>
        <h1>易传</h1>
      </RouterLink>
      <nav class="main-nav" aria-label="主导航">
        <RouterLink class="nav-link" to="/files">文件库</RouterLink>
        <RouterLink class="nav-link" to="/manage">管理台</RouterLink>
      </nav>
    </header>

    <RouterView />

    <footer class="site-foot">
      <span>© 纷乱世界不了解</span>
      <a
        class="filing-link"
        href="https://beian.miit.gov.cn"
        target="_blank"
        rel="noopener noreferrer"
      >粤ICP备2026217738号</a>
      <a
        class="filing-link police-link"
        href="https://beian.mps.gov.cn/#/query/webSearch?code=44538102000179"
        target="_blank"
        rel="noreferrer"
      >
        <img :src="beianIcon" alt="" aria-hidden="true" />
        <span>粤公网安备44538102000179号</span>
      </a>
    </footer>
  </div>

  <ToastStack />
</template>
