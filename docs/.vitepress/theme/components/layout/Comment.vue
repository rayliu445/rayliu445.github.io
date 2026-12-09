<template>
  <div class="comment-wrapper">
    <div ref="giscusContainer" class="giscus"></div>
  </div>
</template>

<script lang="ts" setup>
  import { onMounted, ref, watch } from 'vue';
  import { useData } from 'vitepress';

  // 定义属性
  const props = defineProps({
    commentConfig: Object,
  });

  const { isDark } = useData();
  const giscusContainer = ref<HTMLDivElement | null>(null);

  // 评论配置（来自 theme.ts 的 themeConfig.commentConfig.giscus）
  const config: Record<string, string> = props.commentConfig?.giscus ?? {};

  const enabled = () =>
    props.commentConfig?.type === 'giscus' && !!config.repo && !!config.repoId && !!config.categoryId;

  const currentTheme = () => (isDark.value ? 'dark' : 'light');

  // 加载 giscus 客户端脚本（SSR 阶段不执行）
  function renderGiscus() {
    const container = giscusContainer.value;
    if (!container || !enabled()) return;

    container.innerHTML = '';
    const script = document.createElement('script');
    script.src = 'https://giscus.app/client.js';
    script.async = true;
    script.crossOrigin = 'anonymous';

    const attrs: Record<string, string> = {
      'data-repo': config.repo,
      'data-repo-id': config.repoId,
      'data-category': config.category ?? 'Announcements',
      'data-category-id': config.categoryId,
      'data-mapping': config.mapping ?? 'pathname',
      'data-strict': config.strict ?? '0',
      'data-reactions-enabled': config.reactionsEnabled ?? '1',
      'data-emit-metadata': '0',
      'data-input-position': config.inputPosition ?? 'top',
      'data-theme': currentTheme(),
      'data-lang': config.lang ?? 'zh-CN',
      'data-loading': 'lazy',
    };
    Object.entries(attrs).forEach(([key, value]) => script.setAttribute(key, value));

    container.appendChild(script);
  }

  // 跟随站点明暗模式切换
  function syncTheme() {
    const iframe = giscusContainer.value?.querySelector<HTMLIFrameElement>('iframe.giscus-frame');
    if (iframe?.contentWindow) {
      iframe.contentWindow.postMessage({ giscus: { setConfig: { theme: currentTheme() } } }, 'https://giscus.app');
    } else {
      renderGiscus();
    }
  }

  onMounted(() => {
    renderGiscus();
  });

  watch(isDark, () => {
    syncTheme();
  });
</script>

<style scoped>
  .comment-wrapper {
    margin-top: 40px;
    padding-top: 24px;
    border-top: 1px solid var(--vp-c-divider);
  }
</style>
