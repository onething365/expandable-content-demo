<!-- App.vue -->
<template>
  <div id="app" class="container">
    <header>
      <h1>Vue3 内容展开收起组件</h1>
      <p class="description">智能检测内容是否超过一行，自动显示/隐藏展开收起按钮</p>
    </header>

    <div class="demo-section">
      <div class="card">
        <h2>短内容示例</h2>
        <ExpandableContent>
          <p>这是一段很短的内容，不会显示展开按钮。</p>
        </ExpandableContent>
      </div>

      <div class="card">
        <h2>长内容示例</h2>
        <ExpandableContent>
          <p>
            这是一段比较长的内容，当内容超过一行时会显示展开按钮。Vue 3 是一个流行的 JavaScript
            框架，用于构建用户界面。它设计为可以自底向上逐层应用，核心库只关注视图层，不仅易于上手，还便于与第三方库或既有项目整合。
          </p>
        </ExpandableContent>
      </div>

      <div class="card">
        <h2>超长内容示例</h2>
        <ExpandableContent>
          <p>
            这是一段非常长的内容，肯定会超过一行并显示展开按钮。Vue 3 引入了 Composition
            API，这是一个全新的 API 风格，可以更好地组织和复用组件逻辑。与 Options API
            相比，Composition API 提供了更灵活的代码组织方式，特别适合复杂组件的开发。此外，Vue 3
            在性能方面也有显著提升，包括更小的打包体积、更快的渲染速度和更好的 Tree-shaking 支持。
          </p>
        </ExpandableContent>
      </div>

      <div class="card">
        <h2>包含复杂内容</h2>
        <ExpandableContent>
          <div>
            <p>这是一个包含多个段落和样式的复杂内容：</p>
            <ul>
              <li>列表项一</li>
              <li>列表项二</li>
              <li>列表项三</li>
            </ul>
            <p>当这些内容超过一行时，会自动显示展开按钮。</p>
          </div>
        </ExpandableContent>
      </div>
    </div>
  </div>
</template>

<script setup></script>

<style>
* {
  padding: 0;
  margin: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  line-height: 1.6;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

header {
  margin-bottom: 40px;
  text-align: center;
}

h1 {
  margin-bottom: 10px;
  color: #2c3e50;
}

.description {
  font-size: 1.1rem;
  color: #7f8c8d;
}

.demo-section {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
  margin-bottom: 40px;
}

.card {
  padding: 25px;
  background: white;
  border-radius: 12px;
  box-shadow: 0 10px 20px rgb(0 0 0 / 10%);
  transition: transform 0.3s ease;
}

.card:hover {
  transform: translateY(-5px);
}

.card h2 {
  margin-bottom: 15px;
  font-size: 1.3rem;
  color: #3498db;
}
</style>
