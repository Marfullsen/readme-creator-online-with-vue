<script setup>
import { computed, ref } from 'vue'

const project = ref({
  name: 'My awesome project',
  tagline: 'A short, memorable description',
  description: 'Describe what your project does, who it is for, and why it is useful.',
  technologies: 'Vue, Vite, Pinia',
  installation: 'npm install\nnpm run dev',
  usage: 'Open the app and start building your documentation.',
  repository: '',
  license: 'MIT'
})

const markdown = computed(() => {
  const name = project.value.name || 'Untitled project'
  const repoLink = project.value.repository ? `\n\n[View repository](${project.value.repository})` : ''
  return `# ${name}\n\n${project.value.tagline}\n\n## About\n\n${project.value.description}${repoLink}\n\n## Technologies\n\n${project.value.technologies}\n\n## Installation\n\n\`\`\`bash\n${project.value.installation}\n\`\`\`\n\n## Usage\n\n${project.value.usage}\n\n## License\n\n${project.value.license}`
})

const copyStatus = ref('Copy Markdown')
async function copyMarkdown() {
  try { await navigator.clipboard.writeText(markdown.value); copyStatus.value = 'Copied!' }
  catch { copyStatus.value = 'Copy failed' }
  window.setTimeout(() => { copyStatus.value = 'Copy Markdown' }, 1800)
}
function downloadMarkdown() {
  const blob = new Blob([markdown.value], { type: 'text/markdown;charset=utf-8' })
  const url = URL.createObjectURL(blob)
  const link = document.createElement('a')
  link.href = url
  link.download = 'README.md'
  link.click()
  URL.revokeObjectURL(url)
}
</script>

<template>
  <main class="studio">
    <header class="topbar">
      <a class="brand" href="/" aria-label="README Creator home"><span class="brand-mark">R</span><span>README Creator</span></a>
      <div class="topbar-actions">
        <button class="button button-secondary" type="button" @click="copyMarkdown">{{ copyStatus }}</button>
        <button class="button button-primary" type="button" @click="downloadMarkdown">Download README</button>
      </div>
    </header>
    <section class="workspace">
      <aside class="editor-pane">
        <div class="pane-heading"><div><p class="eyebrow">Project details</p><h1>Build your README</h1></div><span class="saved-indicator"><span></span> Live</span></div>
        <div class="field-grid">
          <label class="field field-wide"><span>Project name</span><input v-model="project.name" type="text"></label>
          <label class="field field-wide"><span>Tagline</span><input v-model="project.tagline" type="text"></label>
          <label class="field field-wide"><span>About</span><textarea v-model="project.description" rows="4"></textarea></label>
          <label class="field field-wide"><span>Technologies</span><input v-model="project.technologies" type="text"></label>
          <label class="field"><span>Repository URL</span><input v-model="project.repository" type="url" placeholder="https://github.com/"></label>
          <label class="field"><span>License</span><select v-model="project.license"><option>MIT</option><option>Apache-2.0</option><option>GPL-3.0</option><option>BSD-3-Clause</option><option>Unlicensed</option></select></label>
          <label class="field field-wide"><span>Installation</span><textarea v-model="project.installation" rows="3"></textarea></label>
          <label class="field field-wide"><span>Usage</span><textarea v-model="project.usage" rows="3"></textarea></label>
        </div>
      </aside>
      <aside class="preview-pane">
        <div class="preview-toolbar"><span class="preview-dot"></span><span>README.md</span></div>
        <article class="document-preview">
          <h1>{{ project.name || 'Untitled project' }}</h1><p class="tagline">{{ project.tagline }}</p>
          <h2>About</h2><p>{{ project.description }}</p><a v-if="project.repository" class="repo-link" :href="project.repository" target="_blank">View repository</a>
          <h2>Technologies</h2><p>{{ project.technologies }}</p>
          <h2>Installation</h2><pre>{{ project.installation }}</pre>
          <h2>Usage</h2><p>{{ project.usage }}</p>
          <h2>License</h2><p>{{ project.license }}</p>
        </article>
      </aside>
    </section>
  </main>
</template>

<style scoped>
:global(*) { box-sizing: border-box; }
:global(:root) { font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif; }
:global(body) { margin: 0; min-width: 320px; background: #f6f7fb; color: #17181c; }
.studio { min-height: 100vh; }.topbar { height:72px; display:flex; align-items:center; justify-content:space-between; padding:0 32px; background:rgba(255,255,255,.92); border-bottom:1px solid #e8e9ef; }.brand { display:flex; align-items:center; gap:10px; color:#17181c; font-weight:750; text-decoration:none; }.brand-mark { width:36px; height:36px; display:grid; place-items:center; border-radius:10px; background:#5b5ce2; color:white; }.topbar-actions { display:flex; gap:10px; }.button { height:40px; border-radius:9px; border:1px solid transparent; padding:0 16px; font:inherit; font-size:14px; font-weight:700; cursor:pointer; }.button-primary { background:#5b5ce2; color:white; }.button-secondary { background:white; border-color:#dfe1e8; color:#34363d; }
.workspace { min-height:calc(100vh - 72px); display:grid; grid-template-columns:minmax(420px,44%) 1fr; }.editor-pane { padding:42px clamp(24px,4vw,64px); border-right:1px solid #e8e9ef; background:white; }.pane-heading { display:flex; justify-content:space-between; margin-bottom:30px; }.eyebrow { margin:0 0 6px; color:#777b8d; font-size:12px; font-weight:800; text-transform:uppercase; letter-spacing:.12em; }h1 { margin:0; font-size:clamp(28px,3vw,38px); letter-spacing:-.035em; }.saved-indicator { display:inline-flex; align-items:center; gap:7px; color:#6d7080; font-size:13px; }.saved-indicator span { width:7px; height:7px; border-radius:50%; background:#29a66a; }.field-grid { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:18px; }.field { display:flex; flex-direction:column; gap:8px; }.field-wide { grid-column:1/-1; }.field span { color:#4d4f5a; font-size:13px; font-weight:750; }input,textarea,select { width:100%; border:1px solid #dedfe7; border-radius:10px; background:#fbfbfd; color:#17181c; font:inherit; font-size:14px; outline:none; }input,select { height:44px; padding:0 13px; }textarea { resize:vertical; padding:12px 13px; line-height:1.55; }input:focus,textarea:focus,select:focus { border-color:#7778e8; background:white; box-shadow:0 0 0 3px rgba(91,92,226,.10); }
.preview-pane { min-width:0; background:#f1f2f6; padding:32px clamp(20px,4vw,56px); }.preview-toolbar { height:42px; max-width:760px; margin:0 auto -1px; display:flex; align-items:center; gap:8px; padding:0 14px; border:1px solid #e1e2e8; border-bottom:0; border-radius:12px 12px 0 0; background:#fafafd; color:#777b8d; font-size:12px; font-weight:700; }.preview-dot { width:8px; height:8px; border-radius:50%; background:#b9bbc7; }.document-preview { max-width:760px; min-height:650px; margin:0 auto; padding:clamp(34px,5vw,58px); border:1px solid #e1e2e8; border-radius:0 0 12px 12px; background:white; box-shadow:0 16px 40px rgba(29,32,49,.07); }.document-preview h1 { font-size:clamp(34px,5vw,48px); }.document-preview .tagline { margin:12px 0 38px; color:#777b8d; font-size:17px; }.document-preview h2 { margin:34px 0 10px; padding-bottom:8px; border-bottom:1px solid #ececf1; font-size:20px; }.document-preview p { color:#50525e; line-height:1.75; }.document-preview pre { overflow-x:auto; padding:16px; border-radius:9px; background:#f5f5f8; }.repo-link { color:#5b5ce2; font-weight:700; }
@media(max-width:980px){.workspace{grid-template-columns:1fr}.editor-pane{border-right:0;border-bottom:1px solid #e8e9ef}}@media(max-width:620px){.topbar{height:auto;min-height:68px;padding:12px 16px}.brand>span:last-child{display:none}.topbar-actions .button-secondary{display:none}.button-primary{padding:0 12px}.editor-pane{padding:28px 16px}.field-grid{grid-template-columns:1fr}.field-wide{grid-column:auto}.preview-pane{padding:20px 12px}.document-preview{padding:28px 22px}}
</style>
