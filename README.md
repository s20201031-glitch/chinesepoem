# chinesepoem
chinese poem
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>古詩小站 | 詩心不老</title>
  <meta name="description" content="古詩詞精選、搜尋、分類與賞析，支持深色模式與行動裝置。" />
  <link rel="stylesheet" href="styles.css" />
  <link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%2280%22 font-size=%2290%22>詩</text></svg>">
</head>
<body>
  <header class="site-header">
    <div class="brand">
      <h1>古詩小站</h1>
      <p class="tagline">詩心不老 · 與你共賞</p>
    </div>
    <div class="header-actions">
      <button id="themeToggle" aria-label="切換深色模式">🌗</button>
      <a class="gh-link" target="_blank" rel="noopener" href="https://github.com/你的帳號/你的倉庫">GitHub</a>
    </div>
  </header>

  <main class="container">
    <section class="controls">
      <div class="control-group">
        <label for="searchInput"><strong>搜尋：</strong></label>
        <input id="searchInput" type="search" placeholder="輸入標題、作者或內容片段…" />
      </div>

      <div class="control-group">
        <label for="dynastySelect"><strong>朝代：</strong></label>
        <select id="dynastySelect">
          <option value="">全部</option>
          <option value="先秦">先秦</option>
          <option value="漢">漢</option>
          <option value="唐">唐</option>
          <option value="宋">宋</option>
          <option value="元">元</option>
          <option value="明">明</option>
          <option value="清">清</option>
        </select>
      </div>

      <div class="control-group">
        <label for="lengthSelect"><strong>字數：</strong></label>
        <select id="lengthSelect">
          <option value="">不限</option>
          <option value="short">短詩（≤40字）</option>
          <option value="medium">中篇（41–120字）</option>
          <option value="long">長詩（>120字）</option>
        </select>
      </div>

      <div class="control-group">
        <label for="sortSelect"><strong>排序：</strong></label>
        <select id="sortSelect">
          <option value="default">預設</option>
          <option value="titleAsc">標題 A→Z</option>
          <option value="titleDesc">標題 Z→A</option>
          <option value="authorAsc">作者 A→Z</option>
          <option value="lengthAsc">字數少→多</option>
          <option value="lengthDesc">字數多→少</option>
        </select>
      </div>
    </section>

    <section id="stats" class="stats" aria-live="polite">
      共找到 0 首詩
    </section>

    <section id="poemList" class="poem-list" aria-live="polite">
      <!-- 卡片由 script.js 動態生成 -->
    </section>
  </main>

  <footer class="site-footer">
    <p>© 2025 古詩小站 · 僅供學習與交流</p>
  </footer>

  <!-- 詩詞詳情彈窗 -->
  <dialog id="poemDialog" class="poem-dialog">
    <form method="dialog">
      <button class="close-btn" aria-label="關閉">✕</button>
    </form>
    <article id="dialogContent">
      <!-- 由 script.js 動態注入 -->
    </article>
  </dialog>

  <script src="script.js"></script>
</body>
</html>
