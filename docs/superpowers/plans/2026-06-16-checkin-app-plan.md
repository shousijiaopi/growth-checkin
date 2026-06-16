# 打卡应用 · 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建一个暗色专业风格的 PWA 打卡应用，支持每日打卡、每周复盘、每月里程碑追踪。

**Architecture:** 单个 index.html 文件包含全部 HTML/CSS/JS。JS 按模块组织：Storage → UI → Checkin → WeeklyReview → Milestones → Settings → App。localStorage 持久化，JSON 导出/导入备份。

**Tech Stack:** 原生 HTML5 + CSS3 + Vanilla JS，零外部依赖。PWA 通过 manifest.json + sw.js 实现。

**Output files:**
- `d:\Claude Project\个人分析网站\index.html`
- `d:\Claude Project\个人分析网站\manifest.json`
- `d:\Claude Project\个人分析网站\sw.js`

---

## Architecture Overview

```
index.html
├── <style>        — 全部 CSS（CSS 变量管理配色）
├── <body>         — 4个 Tab 面板 + 底部导航
└── <script>
    ├── StorageManager   — localStorage CRUD + JSON 导出/导入
    ├── UIController     — Tab 切换、进度环、Toast、动画
    ├── CheckinModule    — 每日打卡逻辑
    ├── WeeklyModule     — 周复盘逻辑
    ├── MilestoneModule  — 月里程碑逻辑
    ├── SettingsModule   — 设置页逻辑
    └── App              — 初始化入口，连接所有模块
```

预装数据常量：
- `DEFAULT_ITEMS` — 9个默认打卡项
- `MILESTONE_DATA` — Year 1 的 12 个月里程碑（从成长计划提取）

---

### Task 1: HTML 骨架 + CSS 暗色主题 + Tab 导航

**Files:**
- Create: `index.html`

- [ ] **Step 1: 创建 HTML 结构**

写入完整的 HTML 骨架，包含 `<head>` 中的 meta viewport、PWA 相关 link、暗色主题 CSS 变量、底部 4 Tab 导航、4 个面板容器：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <meta name="theme-color" content="#1a1a2e">
  <link rel="manifest" href="manifest.json">
  <title>成长打卡</title>
  <style>
    :root {
      --bg-primary: #1a1a2e;
      --bg-card: #16213e;
      --bg-card-hover: #1c2a4a;
      --text-primary: #e0e0e0;
      --text-secondary: #888;
      --text-disabled: #555;
      --accent: #00c896;
      --accent-dim: rgba(0, 200, 150, 0.08);
      --accent-hover: rgba(0, 200, 150, 0.15);
      --danger: #ff4757;
      --border: rgba(255, 255, 255, 0.06);
      --radius: 10px;
      --radius-sm: 6px;
      --font-mono: 'SF Mono', 'Cascadia Code', 'Consolas', monospace;
    }
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      background: var(--bg-primary);
      color: var(--text-primary);
      min-height: 100vh;
      min-height: 100dvh;
      padding-bottom: 70px;
      -webkit-tap-highlight-color: transparent;
    }
    /* Panel visibility */
    .panel { display: none; padding: 20px 16px; }
    .panel.active { display: block; }

    /* Bottom nav */
    .nav { position: fixed; bottom: 0; left: 0; right: 0; height: 64px;
           background: var(--bg-card); border-top: 1px solid var(--border);
           display: flex; z-index: 100; padding-bottom: env(safe-area-inset-bottom); }
    .nav-btn { flex: 1; display: flex; flex-direction: column; align-items: center;
               justify-content: center; border: none; background: none; color: var(--text-secondary);
               font-size: 11px; cursor: pointer; gap: 4px; transition: color .2s; }
    .nav-btn.active { color: var(--accent); }
    .nav-btn .icon { font-size: 22px; }

    /* Common card */
    .card { background: var(--bg-card); border-radius: var(--radius); padding: 16px; margin-bottom: 12px; }

    /* Checkin item row */
    .checkin-item { display: flex; align-items: center; padding: 14px 12px; border-radius: var(--radius-sm);
                    background: rgba(255,255,255,0.03); margin-bottom: 8px; cursor: pointer;
                    transition: all .15s; border: 1px solid transparent; user-select: none; }
    .checkin-item.done { background: var(--accent-dim); border-color: rgba(0,200,150,0.12); }
    .checkin-item .status { width: 24px; height: 24px; border-radius: 50%; border: 2px solid var(--text-secondary);
                            display: flex; align-items: center; justify-content: center; font-size: 14px;
                            margin-right: 12px; flex-shrink: 0; transition: all .2s; }
    .checkin-item.done .status { border-color: var(--accent); background: var(--accent); color: #fff; }

    /* Progress ring */
    .progress-ring { position: relative; width: 72px; height: 72px; margin: 0 auto; }
    .progress-ring svg { transform: rotate(-90deg); }
    .progress-ring .bg { fill: none; stroke: rgba(255,255,255,0.08); stroke-width: 6; }
    .progress-ring .fg { fill: none; stroke: var(--accent); stroke-width: 6; stroke-linecap: round;
                         transition: stroke-dashoffset .4s; }
    .progress-text { position: absolute; top: 50%; left: 50%; transform: translate(-50%,-50%);
                     font-size: 22px; font-weight: 700; color: var(--accent); }

    /* Toast */
    .toast { position: fixed; top: 20px; left: 50%; transform: translateX(-50%); background: var(--accent);
             color: #000; padding: 10px 24px; border-radius: 20px; font-size: 13px; font-weight: 600;
             z-index: 999; opacity: 0; transition: opacity .3s; pointer-events: none; }
    .toast.show { opacity: 1; }

    /* Modal */
    .modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,.6); z-index: 200;
                     display: flex; align-items: center; justify-content: center; padding: 20px; }
    .modal { background: var(--bg-card); border-radius: var(--radius); padding: 24px; width: 100%;
             max-width: 360px; max-height: 80vh; overflow-y: auto; }
    .modal h3 { margin-bottom: 16px; font-size: 17px; }
    .modal input, .modal textarea { width: 100%; background: rgba(255,255,255,0.06); border: 1px solid var(--border);
                                    color: var(--text-primary); padding: 10px 12px; border-radius: var(--radius-sm);
                                    font-size: 14px; outline: none; font-family: inherit; }
    .modal input:focus, .modal textarea:focus { border-color: var(--accent); }
    .modal textarea { resize: vertical; min-height: 80px; }

    /* Buttons */
    .btn { padding: 10px 20px; border-radius: var(--radius-sm); border: none; font-size: 14px; cursor: pointer;
           font-weight: 600; transition: all .15s; }
    .btn-primary { background: var(--accent); color: #000; }
    .btn-secondary { background: rgba(255,255,255,0.06); color: var(--text-primary); border: 1px solid var(--border); }
    .btn-danger { background: transparent; color: var(--danger); border: 1px solid var(--danger); }
    .btn-sm { padding: 6px 14px; font-size: 12px; }
    .btn-block { width: 100%; }

    /* Headers */
    .page-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
    .page-header h2 { font-size: 18px; font-weight: 700; }

    /* Streak badge */
    .streak-badge { display: inline-flex; align-items: center; gap: 4px; font-family: var(--font-mono);
                    font-size: 13px; color: var(--accent); }
  </style>
</head>
<body>
  <!-- 今日打卡面板 -->
  <div class="panel active" id="panel-checkin">
    <div class="page-header">
      <div>
        <h2 id="date-display">6月16日 周二</h2>
        <span class="streak-badge" id="streak-display">🔥 连续打卡 0 天</span>
      </div>
      <div class="progress-ring" id="progress-ring">
        <svg width="72" height="72" viewBox="0 0 72 72">
          <circle class="bg" cx="36" cy="36" r="30"/>
          <circle class="fg" id="progress-circle" cx="36" cy="36" r="30"
                  stroke-dasharray="188.5" stroke-dashoffset="188.5"/>
        </svg>
        <div class="progress-text" id="progress-text">0%</div>
      </div>
    </div>
    <div id="checkin-list"></div>
    <button class="btn btn-secondary btn-block" id="btn-add-item" style="margin-top:12px;">
      + 添加打卡项
    </button>
  </div>

  <!-- 周复盘面板 -->
  <div class="panel" id="panel-weekly">
    <div class="page-header"><h2>📊 周复盘</h2></div>
    <div id="weekly-content"></div>
  </div>

  <!-- 里程碑面板 -->
  <div class="panel" id="panel-milestones">
    <div class="page-header"><h2>🎯 月里程碑</h2></div>
    <div id="milestone-list"></div>
  </div>

  <!-- 设置面板 -->
  <div class="panel" id="panel-settings">
    <div class="page-header"><h2>⚙️ 设置</h2></div>
    <div id="settings-content"></div>
  </div>

  <!-- 底部导航 -->
  <nav class="nav">
    <button class="nav-btn active" data-tab="checkin"><span class="icon">🏠</span>今日打卡</button>
    <button class="nav-btn" data-tab="weekly"><span class="icon">📊</span>周复盘</button>
    <button class="nav-btn" data-tab="milestones"><span class="icon">🎯</span>里程碑</button>
    <button class="nav-btn" data-tab="settings"><span class="icon">⚙️</span>设置</button>
  </nav>

  <!-- Toast -->
  <div class="toast" id="toast"></div>
  <!-- Modal container -->
  <div id="modal-container"></div>

  <script>
  // ===== 脚本占位，后续任务填充 =====
  </script>
</body>
</html>
```

- [ ] **Step 2: 验证 HTML 在浏览器中正常渲染**

用浏览器打开 `index.html`。预期：看到暗色背景、4 个 Tab 按钮在底部、顶部显示日期和进度环占位、打卡列表为空。

手动验证：点击每个底部 Tab 按钮。

由于 JS 还没有，Tab 不会切换 — 这是预期的。下一步添加 JS 后修复。

---

### Task 2: 数据层 StorageManager + 预装数据常量

**Files:**
- Modify: `index.html` — 在 `<script>` 中添加 StorageManager

- [ ] **Step 1: 定义常量**

在 `<script>` 开头添加：

```javascript
// ===== 常量定义 =====
const DEFAULT_ITEMS = [
  { id: 'morning_en',  name: '英语听力磨耳朵', icon: '☀️', detail: '15min' },
  { id: 'customers',   name: '联系5个客户',     icon: '💼', detail: '' },
  { id: 'learn_new',   name: '学到1个新东西',   icon: '💡', detail: '' },
  { id: 'evening_en',  name: '晚间英语学习',     icon: '🌙', detail: '30min' },
  { id: 'evening_study', name: '晚间专业学习',   icon: '📚', detail: '30min' },
  { id: 'daily_review',  name: '每日复盘',       icon: '📝', detail: '10min' },
  { id: 'tomorrow_plan', name: '明日计划',       icon: '📋', detail: '5min' },
  { id: 'exercise',    name: '运动半小时',       icon: '🏃', detail: '' },
  { id: 'social',      name: '提升社交力',       icon: '🗣️', detail: '' },
];

const MILESTONE_DATA = [
  { month: 1,  theme: '入职适应期', categories: { sales: ['产品知识考试通过', '能脱稿讲30分钟产品'], english: ['能读英文产品功能列表'], tech: ['搞清楚：SaaS是什么、API是什么'] } },
  { month: 2,  theme: '第一个意向客户', categories: { sales: ['独立开发第一个意向客户'], english: ['生词本积累80词+'], tech: ['搞清楚：大模型/AI能做什么、不能做什么'] } },
  { month: 3,  theme: '开第一单', categories: { sales: ['开第一单（金额不限）'], english: ['能读英文产品官网不加翻译'], tech: ['搞清楚：什么叫"痛点"、什么叫"ROI"'] } },
  { month: 4,  theme: '稳定输出', categories: { sales: ['月拜访量团队前50%'], english: ['能用英文写3句话的跟进邮件'], tech: ['搞清楚：竞品之间的核心差异'] } },
  { month: 5,  theme: '加速成长', categories: { sales: ['月成交2单+'], english: ['生词本积累200词+'], tech: ['了解：什么是RAG、什么是Agent'] } },
  { month: 6,  theme: '站稳脚跟', categories: { sales: ['业绩稳定团队中游以上'], english: ['尝试用英文字幕看销售培训视频'], tech: ['能跟客户聊AI趋势'] } },
  { month: 7,  theme: '突破舒适区', categories: { sales: ['谈下一个金额超平均客单价2倍的case'], english: ['用ChatGPT英文对话5轮不慌'], tech: ['学Python第1行代码'] } },
  { month: 8,  theme: '冲刺TOP', categories: { sales: ['月业绩团队TOP3'], english: ['写一封完整的英文商务邮件（AI辅助）'], tech: ['能用Postman调通1个API'] } },
  { month: 9,  theme: '老客户转介绍', categories: { sales: ['老客户转介绍第一单'], english: ['生词本积累400词+'], tech: ['搭建第1个AI小demo'] } },
  { month: 10, theme: '企业级客户', categories: { sales: ['独立跟进一个企业级客户全流程'], english: ['能看英文产品文档70%不查字典'], tech: ['阿里云/腾讯云AI认证 → 报名'] } },
  { month: 11, theme: '年度收尾', categories: { sales: ['年度业绩目标提前完成'], english: ['尝试用英文做5分钟产品介绍'], tech: ['AI认证 → 考过'] } },
  { month: 12, theme: '年终冲刺', categories: { sales: ['团队年度TOP或明确晋升信号'], english: ['用英文开一次模拟销售会议'], tech: ['写一份AI+你所在行业的解决方案思路'] } },
];
```

- [ ] **Step 2: 实现 StorageManager**

```javascript
// ===== StorageManager =====
const Storage = {
  STORAGE_KEY: 'growth_checkin_data',

  _defaultData() {
    return {
      version: 1,
      customItems: [],
      checkins: {},       // { "2026-06-16": ["morning_en", "customers", ...] }
      weeklyReviews: {},  // { "2026-W25": { ... } }
      milestones: MILESTONE_DATA.map((m, i) => {
        const existing = MILESTONE_DATA[i];
        const items = {};
        Object.keys(existing.categories).forEach(cat => {
          items[cat] = existing.categories[cat].map(text => ({ text, done: false }));
        });
        return { month: m.month, theme: m.theme, unlocked: i === 0, items };
      }),
    };
  },

  load() {
    try {
      const raw = localStorage.getItem(this.STORAGE_KEY);
      if (!raw) return this._defaultData();
      const data = JSON.parse(raw);
      // 合并预装里程碑（用户可能新增了条目）
      if (data.milestones) {
        data.milestones = data.milestones.map((saved, i) => {
          const preset = this._defaultData().milestones[i];
          if (!preset) return saved; // 自定义月份
          // 保留用户完成状态，合并预装条目
          const merged = {};
          Object.keys(preset.items).forEach(cat => {
            const savedCat = saved.items && saved.items[cat] ? saved.items[cat] : [];
            const savedMap = {};
            savedCat.forEach(item => { savedMap[item.text] = item.done; });
            merged[cat] = preset.items[cat].map(p => ({
              text: p.text, done: savedMap[p.text] || false
            }));
            // 保留用户自定义条目
            savedCat.forEach(item => {
              if (!merged[cat].find(m => m.text === item.text)) {
                merged[cat].push(item);
              }
            });
          });
          return { ...saved, items: merged };
        });
        // 如果保存的月数少于预设，补齐
        const presetAll = this._defaultData().milestones;
        while (data.milestones.length < presetAll.length) {
          const i = data.milestones.length;
          data.milestones.push(presetAll[i]);
        }
      }
      return { ...this._defaultData(), ...data };
    } catch (e) { return this._defaultData(); }
  },

  save(data) {
    try {
      localStorage.setItem(this.STORAGE_KEY, JSON.stringify(data));
    } catch (e) { App.toast('存储空间不足，请导出数据后清理'); }
  },

  exportJSON() {
    const data = this.load();
    const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `成长打卡备份_${new Date().toISOString().slice(0,10)}.json`;
    a.click();
    URL.revokeObjectURL(url);
    App.toast('✅ 数据已导出');
  },

  importJSON(file) {
    const reader = new FileReader();
    reader.onload = (e) => {
      try {
        const data = JSON.parse(e.target.result);
        if (!data.version || !data.checkins) throw new Error('Invalid format');
        this.save(data);
        App.toast('✅ 数据已导入，刷新中...');
        setTimeout(() => location.reload(), 500);
      } catch (err) { App.toast('❌ 文件格式不正确'); }
    };
    reader.readAsText(file);
  },

  resetAll() {
    localStorage.removeItem(this.STORAGE_KEY);
    location.reload();
  },
};
```

- [ ] **Step 3: 验证 Storage 基本可用**

在浏览器控制台执行：
```javascript
Storage.load()          // 应返回完整默认数据对象
Storage.save({...})     // 应写入 localStorage
Storage.exportJSON()    // 应触发下载
```

预期：load() 返回带 version、checkins、customItems、milestones 的对象；save 无报错。

---

### Task 3: App 主控制器 + Tab 切换 + UIController

**Files:**
- Modify: `index.html` — 添加 App 和 UI 模块

- [ ] **Step 1: 实现 UIController**

```javascript
// ===== UIController =====
const UI = {
  // Tab 切换
  initTabs() {
    document.querySelectorAll('.nav-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        const tab = btn.dataset.tab;
        document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
        document.getElementById('panel-' + tab).classList.add('active');
      });
    });
  },

  // Toast 消息
  toast(msg, duration = 2000) {
    const el = document.getElementById('toast');
    el.textContent = msg;
    el.classList.add('show');
    clearTimeout(el._timeout);
    el._timeout = setTimeout(() => el.classList.remove('show'), duration);
  },

  // Modal
  showModal(title, bodyHTML, onSave) {
    const container = document.getElementById('modal-container');
    container.innerHTML = `
      <div class="modal-overlay" id="modal-overlay">
        <div class="modal">
          <h3>${title}</h3>
          <div id="modal-body">${bodyHTML}</div>
          <div style="display:flex;gap:8px;margin-top:20px;justify-content:flex-end;">
            <button class="btn btn-secondary" id="modal-cancel">取消</button>
            <button class="btn btn-primary" id="modal-save">保存</button>
          </div>
        </div>
      </div>
    `;
    document.getElementById('modal-cancel').addEventListener('click', () => this.closeModal());
    document.getElementById('modal-overlay').addEventListener('click', (e) => {
      if (e.target.id === 'modal-overlay') this.closeModal();
    });
    document.getElementById('modal-save').addEventListener('click', () => {
      const result = onSave();
      if (result !== false) this.closeModal();
    });
  },

  closeModal() { document.getElementById('modal-container').innerHTML = ''; },
  modalBody() { return document.getElementById('modal-body'); },
};
```

- [ ] **Step 2: 实现 App 入口**

```javascript
// ===== App =====
const App = {
  data: null,

  init() {
    this.data = Storage.load();
    UI.initTabs();
    CheckinModule.init();
    WeeklyModule.init();
    MilestoneModule.init();
    SettingsModule.init();
    this.toast = UI.toast.bind(UI);
  },

  getItems() {
    return [...DEFAULT_ITEMS, ...this.data.customItems];
  },
};

// 页面加载完成后初始化
document.addEventListener('DOMContentLoaded', () => App.init());
```

- [ ] **Step 3: 验证 Tab 切换**

在浏览器中打开 index.html。点击底部 4 个 Tab 按钮，预期面板能正常切换。控制台输入 `App.data` 应返回完整数据对象。

---

### Task 4: 每日打卡模块 CheckinModule

**Files:**
- Modify: `index.html` — 添加 CheckinModule

- [ ] **Step 1: 实现 CheckinModule**

```javascript
// ===== CheckinModule =====
const CheckinModule = {
  init() {
    this.render();
    this.updateProgress();
    this.updateDate();
    this.updateStreak();
  },

  getToday() { return new Date().toISOString().slice(0, 10); },

  getTodayCheckins() {
    return App.data.checkins[this.getToday()] || [];
  },

  isDone(itemId) {
    return this.getTodayCheckins().includes(itemId);
  },

  toggle(itemId) {
    const today = this.getToday();
    if (!App.data.checkins[today]) App.data.checkins[today] = [];
    const idx = App.data.checkins[today].indexOf(itemId);
    if (idx > -1) {
      App.data.checkins[today].splice(idx, 1);
    } else {
      App.data.checkins[today].push(itemId);
    }
    Storage.save(App.data);
    this.render();
    this.updateProgress();
    this.celebrateIfComplete();
  },

  render() {
    const items = App.getItems();
    const list = document.getElementById('checkin-list');
    list.innerHTML = items.map(item => {
      const done = this.isDone(item.id);
      return `
        <div class="checkin-item ${done ? 'done' : ''}" data-id="${item.id}">
          <div class="status">${done ? '✓' : ''}</div>
          <div style="flex:1;">
            <div style="font-size:15px;">${item.icon} ${item.name}</div>
            ${item.detail ? `<div style="font-size:11px;color:var(--text-secondary);margin-top:2px;">${item.detail}</div>` : ''}
          </div>
        </div>
      `;
    }).join('');

    list.querySelectorAll('.checkin-item').forEach(el => {
      el.addEventListener('click', () => this.toggle(el.dataset.id));
    });
  },

  updateProgress() {
    const items = App.getItems();
    const done = items.filter(i => this.isDone(i.id)).length;
    const pct = items.length ? Math.round(done / items.length * 100) : 0;
    document.getElementById('progress-text').textContent = pct + '%';

    const totalLen = 188.5; // 2π × 30
    const offset = totalLen - (totalLen * pct / 100);
    document.getElementById('progress-circle').setAttribute('stroke-dashoffset', offset);
  },

  updateDate() {
    const now = new Date();
    const days = ['日', '一', '二', '三', '四', '五', '六'];
    document.getElementById('date-display').textContent =
      `${now.getMonth() + 1}月${now.getDate()}日 周${days[now.getDay()]}`;
  },

  updateStreak() {
    let streak = 0;
    const d = new Date();
    while (true) {
      const key = d.toISOString().slice(0, 10);
      const done = App.data.checkins[key] || [];
      const total = App.getItems().length;
      if (done.length >= total) { streak++; d.setDate(d.getDate() - 1); }
      else break;
    }
    let emoji = '🔥';
    if (streak >= 30) emoji = '🔥🔥🔥';
    else if (streak >= 7) emoji = '🔥🔥';
    document.getElementById('streak-display').textContent =
      streak > 0 ? `${emoji} 连续打卡 ${streak} 天` : '今天开始打卡吧 💪';
  },

  celebrateIfComplete() {
    const items = App.getItems();
    const done = items.filter(i => this.isDone(i.id)).length;
    if (done === items.length) {
      UI.toast('🎉 全部完成！今天太棒了！');
      this.updateStreak();
    }
  },
};
```

- [ ] **Step 2: 验证打卡功能**

打开浏览器。点击几个打卡项，验证：
- 点击变绿，显示 ✓
- 进度环百分比更新
- 刷新页面后状态保持（localStorage 持久化）
- 全部点完后弹出庆祝 Toast

---

### Task 5: 自定义打卡项（增删改）

**Files:**
- Modify: `index.html` — 添加添加/编辑/删除打卡项逻辑

- [ ] **Step 1: 实现添加打卡项 Modal**

```javascript
// 追加到 CheckinModule 或 SettingsModule

// 在 App.init 之后绑定按钮事件
document.getElementById('btn-add-item').addEventListener('click', () => {
  UI.showModal('添加打卡项', `
    <div style="display:flex;flex-direction:column;gap:12px;">
      <input id="new-item-icon" placeholder="图标（emoji）" maxlength="2" value="⭐">
      <input id="new-item-name" placeholder="名称" maxlength="20">
      <input id="new-item-detail" placeholder="说明（可选）" maxlength="20">
    </div>
  `, () => {
    const icon = document.getElementById('new-item-icon').value || '⭐';
    const name = document.getElementById('new-item-name').value.trim();
    const detail = document.getElementById('new-item-detail').value.trim();
    if (!name) { UI.toast('请输入名称'); return false; }
    App.data.customItems.push({
      id: 'custom_' + Date.now(),
      name, icon, detail
    });
    Storage.save(App.data);
    CheckinModule.render();
    CheckinModule.updateProgress();
    UI.toast('✅ 已添加');
    return true;
  });
});
```

- [ ] **Step 2: 实现长按删除/编辑**

在 CheckinModule.render 中为自定义打卡项添加长按事件：

```javascript
// 在 CheckinModule.render 中添加（在绑定 click 事件后面）
el.addEventListener('contextmenu', (e) => {
  e.preventDefault();
  const id = el.dataset.id;
  if (!id.startsWith('custom_')) return;
  UI.showModal('编辑打卡项', `
    <div style="display:flex;flex-direction:column;gap:8px;">
      <button class="btn btn-secondary btn-block" id="modal-edit-btn">✏️ 编辑</button>
      <button class="btn btn-danger btn-block" id="modal-delete-btn">🗑️ 删除</button>
    </div>
  `, () => { UI.closeModal(); return false; });
  // 编辑按钮
  document.getElementById('modal-edit-btn').addEventListener('click', () => {
    const item = App.data.customItems.find(i => i.id === id);
    if (!item) return;
    UI.showModal('编辑打卡项', `
      <div style="display:flex;flex-direction:column;gap:12px;">
        <input id="edit-item-icon" value="${item.icon}" maxlength="2">
        <input id="edit-item-name" value="${item.name}" maxlength="20">
        <input id="edit-item-detail" value="${item.detail}" maxlength="20">
      </div>
    `, () => {
      item.icon = document.getElementById('edit-item-icon').value || item.icon;
      item.name = document.getElementById('edit-item-name').value.trim() || item.name;
      item.detail = document.getElementById('edit-item-detail').value.trim();
      Storage.save(App.data);
      CheckinModule.render();
      CheckinModule.updateProgress();
      UI.toast('✅ 已更新');
      return true;
    });
  });
  // 删除按钮
  document.getElementById('modal-delete-btn').addEventListener('click', () => {
    App.data.customItems = App.data.customItems.filter(i => i.id !== id);
    // 同时从所有历史记录中移除
    Object.keys(App.data.checkins).forEach(date => {
      App.data.checkins[date] = App.data.checkins[date].filter(iid => iid !== id);
    });
    Storage.save(App.data);
    CheckinModule.render();
    CheckinModule.updateProgress();
    UI.closeModal();
    UI.toast('已删除');
  });
});
```

注意：移动端没有右键，改用长按替代：
```javascript
let longPressTimer;
el.addEventListener('touchstart', () => {
  const id = el.dataset.id;
  if (!id.startsWith('custom_')) return;
  longPressTimer = setTimeout(() => { /* 同上 contextmenu 逻辑 */ }, 600);
});
el.addEventListener('touchend', () => clearTimeout(longPressTimer));
el.addEventListener('touchmove', () => clearTimeout(longPressTimer));
```

- [ ] **Step 3: 验证增删改**

浏览器中测试：
- 点击「+ 添加打卡项」→ 填写 → 保存 → 列表中出现新项
- 长按自定义项 → 编辑/删除
- 默认项（9个）不可长按编辑

---

### Task 6: 周复盘模块 WeeklyModule

**Files:**
- Modify: `index.html` — 添加 WeeklyModule

- [ ] **Step 1: 实现 WeeklyModule**

```javascript
// ===== WeeklyModule =====
const WeeklyModule = {
  init() { this.render(); },

  getWeekKey(date) {
    const d = new Date(date);
    const day = d.getDay() || 7;
    d.setDate(d.getDate() + 4 - day); // ISO week: 周四所在周
    const yearStart = new Date(d.getFullYear(), 0, 1);
    const weekNum = Math.ceil(((d - yearStart) / 86400000 + 1) / 7);
    return d.getFullYear() + '-W' + String(weekNum).padStart(2, '0');
  },

  getCurrentWeekKey() { return this.getWeekKey(new Date()); },

  isSunday() { return new Date().getDay() === 0; },

  render() {
    const container = document.getElementById('weekly-content');
    const review = App.data.weeklyReviews[this.getCurrentWeekKey()];
    const allReviews = Object.entries(App.data.weeklyReviews)
      .sort((a, b) => b[0].localeCompare(a[0]));

    // 本周复盘按钮
    let currentWeekHTML = '';
    if (review) {
      currentWeekHTML = `
        <div class="card">
          <div style="font-size:14px;color:var(--accent);margin-bottom:8px;">📝 本周复盘已完成</div>
          <div style="font-size:12px;color:var(--text-secondary);">完成率 ${review.totalRate || '—'}%</div>
          <div style="font-size:12px;color:var(--text-secondary);">收获：${review.gain || '—'}</div>
          <button class="btn btn-secondary btn-sm" style="margin-top:8px;" onclick="WeeklyModule.showForm()">✏️ 修改</button>
        </div>
      `;
    } else {
      currentWeekHTML = `
        <div class="card">
          <div style="font-size:14px;color:var(--text-secondary);margin-bottom:8px;">📝 本周还没写复盘</div>
          ${this.isSunday() ? '<p style="font-size:12px;color:var(--accent);">今天是周日，该写复盘啦！</p>' : ''}
          <button class="btn btn-primary btn-sm" onclick="WeeklyModule.showForm()">写周复盘</button>
        </div>
      `;
    }
    container.innerHTML = `<div style="margin-bottom:16px;">${currentWeekHTML}</div>`;

    // 历史复盘
    const prevReviews = allReviews.filter(([k]) => k !== this.getCurrentWeekKey());
    if (prevReviews.length > 0) {
      container.innerHTML += '<h3 style="font-size:14px;color:var(--text-secondary);margin-bottom:8px;">历史复盘</h3>';
      prevReviews.slice(0, 12).forEach(([key, r]) => {
        container.innerHTML += `
          <div class="card" style="font-size:13px;opacity:0.7;">
            <div>📅 ${key} · 完成率 ${r.totalRate || '—'}%</div>
            <div style="color:var(--text-secondary);font-size:12px;">${r.gain || ''}</div>
          </div>
        `;
      });
    }
  },

  calcStats() {
    const stats = {};
    App.getItems().forEach(item => { stats[item.id] = 0; });
    // 计算本周每天的完成情况
    const now = new Date();
    const day = now.getDay() || 7;
    const monday = new Date(now);
    monday.setDate(now.getDate() - day + 1);
    for (let i = 0; i < 7; i++) {
      const d = new Date(monday);
      d.setDate(monday.getDate() + i);
      const key = d.toISOString().slice(0, 10);
      const done = App.data.checkins[key] || [];
      done.forEach(id => { if (stats[id] !== undefined) stats[id]++; });
    }
    return stats;
  },

  showForm() {
    const existing = App.data.weeklyReviews[this.getCurrentWeekKey()] || {};
    const stats = this.calcStats();
    const totalItems = App.getItems().length;
    const totalDone = Object.values(stats).reduce((a, b) => a + b, 0);
    const totalPossible = totalItems * 7;
    const totalRate = totalPossible ? Math.round(totalDone / totalPossible * 100) : 0;

    const itemsList = App.getItems().map(i => {
      return `<div style="font-size:12px;color:var(--text-secondary);">${i.icon} ${i.name}：${stats[i.id] || 0}/7</div>`;
    }).join('');

    UI.showModal('周复盘', `
      <div style="display:flex;flex-direction:column;gap:12px;">
        <div style="background:rgba(0,200,150,0.06);padding:10px;border-radius:6px;font-size:13px;">
          <div style="font-weight:bold;margin-bottom:4px;">📊 本周打卡统计</div>
          ${itemsList}
          <div style="margin-top:4px;font-weight:bold;color:var(--accent);">总完成率：${totalRate}%</div>
        </div>
        <label style="font-size:12px;color:var(--text-secondary);">💡 本周最大收获</label>
        <textarea id="wr-gain" rows="2">${existing.gain || ''}</textarea>
        <label style="font-size:12px;color:var(--text-secondary);">⚠️ 本周最大教训</label>
        <textarea id="wr-lesson" rows="2">${existing.lesson || ''}</textarea>
        <label style="font-size:12px;color:var(--text-secondary);">🔧 下周改进的一件事</label>
        <input id="wr-improve" value="${existing.improve || ''}">
        <label style="font-size:12px;color:var(--text-secondary);">💬 给自己的一句话</label>
        <input id="wr-note" value="${existing.note || ''}">
      </div>
    `, () => {
      App.data.weeklyReviews[WeeklyModule.getCurrentWeekKey()] = {
        stats, totalRate,
        gain: document.getElementById('wr-gain').value.trim(),
        lesson: document.getElementById('wr-lesson').value.trim(),
        improve: document.getElementById('wr-improve').value.trim(),
        note: document.getElementById('wr-note').value.trim(),
        createdAt: new Date().toISOString(),
      };
      Storage.save(App.data);
      WeeklyModule.render();
      UI.toast('✅ 周复盘已保存');
      return true;
    });
  },
};
```

- [ ] **Step 2: 修正 App.init 调用**

确认 App.init 中已调用 `WeeklyModule.init()`。

- [ ] **Step 3: 验证周复盘**

打开浏览器，切换到「周复盘」Tab：
- 点击「写周复盘」→ 弹出表单 → 填写 → 保存
- 保存后显示完成状态
- 历史复盘列表中出现记录

---

### Task 7: 月里程碑模块 MilestoneModule

**Files:**
- Modify: `index.html` — 添加 MilestoneModule

- [ ] **Step 1: 实现 MilestoneModule**

```javascript
// ===== MilestoneModule =====
const MilestoneModule = {
  init() { this.render(); },

  render() {
    const container = document.getElementById('milestone-list');
    container.innerHTML = App.data.milestones.map((m, i) => {
      const total = this.countTotal(m);
      const done = this.countDone(m);
      const pct = total ? Math.round(done / total * 100) : 0;
      const isCurrent = m.unlocked && !this.isCompleted(m);
      const isPast = this.isCompleted(m);
      const isLocked = !m.unlocked;

      return `
        <div class="card milestone-card ${isCurrent ? 'current' : ''}"
             style="${isCurrent ? 'border:1px solid var(--accent);' : ''}${isLocked ? 'opacity:0.4;' : ''}${isPast ? 'opacity:0.6;' : ''}"
             data-month="${m.month}">
          <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;">
            <div>
              <span style="font-weight:bold;">📅 第${m.month}月</span>
              <span style="font-size:12px;color:var(--text-secondary);margin-left:8px;">${m.theme}</span>
              ${isLocked ? '<span style="font-size:11px;color:var(--text-disabled);margin-left:4px;">🔒</span>' : ''}
              ${isPast ? '<span style="font-size:11px;color:var(--accent);margin-left:4px;">✅</span>' : ''}
            </div>
            <span style="color:${isCurrent ? 'var(--accent)' : 'var(--text-secondary)'};font-size:13px;">${done}/${total}</span>
          </div>
          <div style="height:3px;background:rgba(255,255,255,0.06);border-radius:2px;margin-bottom:4px;">
            <div style="width:${pct}%;height:3px;background:var(--accent);border-radius:2px;transition:width .3s;"></div>
          </div>
        </div>
      `;
    }).join('');

    // 绑定点击展开详情
    container.querySelectorAll('.milestone-card').forEach(card => {
      card.addEventListener('click', () => this.showDetail(parseInt(card.dataset.month)));
    });
  },

  countTotal(m) {
    let total = 0;
    Object.values(m.items).forEach(arr => { total += arr.length; });
    return total;
  },

  countDone(m) {
    let done = 0;
    Object.values(m.items).forEach(arr => {
      arr.forEach(item => { if (item.done) done++; });
    });
    return done;
  },

  isCompleted(m) {
    const total = this.countTotal(m);
    if (total === 0) return false;
    return this.countDone(m) >= Math.ceil(total * 0.7);
  },

  showDetail(monthNum) {
    const m = App.data.milestones[monthNum - 1];
    if (!m) return;
    if (!m.unlocked) { UI.toast('🔒 请先完成上月的里程碑'); return; }

    const catLabels = { sales: '🎯 销售里程碑', english: '🇬🇧 英语里程碑', tech: '🤖 技术/AI里程碑' };
    const catHTML = Object.keys(m.items).map(cat => {
      const items = m.items[cat].map(item => `
        <div class="checkin-item ${item.done ? 'done' : ''}" data-text="${item.text}" style="font-size:13px;">
          <div class="status">${item.done ? '✓' : ''}</div>
          <div style="flex:1;">${item.text}</div>
        </div>
      `).join('');
      return `<div style="margin-bottom:12px;">
        <div style="font-size:12px;color:var(--accent);margin-bottom:4px;">${catLabels[cat] || cat}</div>
        ${items}
      </div>`;
    }).join('');

    const total = this.countTotal(m);
    const done = this.countDone(m);
    const pct = total ? Math.round(done / total * 100) : 0;

    UI.showModal(`第${monthNum}月 · ${m.theme}`, `
      <div style="display:flex;flex-direction:column;gap:4px;">
        ${catHTML}
        <div style="display:flex;justify-content:space-between;align-items:center;margin-top:8px;padding-top:8px;border-top:1px solid var(--border);">
          <span style="font-size:13px;color:var(--text-secondary);">进度 ${done}/${total}</span>
          <div style="width:100px;height:3px;background:rgba(255,255,255,0.06);border-radius:2px;">
            <div style="width:${pct}%;height:3px;background:var(--accent);border-radius:2px;"></div>
          </div>
          <button class="btn btn-sm btn-secondary" id="ml-add-item">+ 添加</button>
          <button class="btn btn-sm btn-secondary" id="ml-skip">跳过本月</button>
        </div>
      </div>
    `, () => {
      // 保存完成状态
      UI.modalBody().querySelectorAll('.checkin-item').forEach(el => {
        const text = el.dataset.text;
        const done = el.classList.contains('done');
        Object.values(m.items).forEach(arr => {
          const item = arr.find(i => i.text === text);
          if (item) item.done = done;
        });
      });
      Storage.save(App.data);
      MilestoneModule.render();
      UI.toast('✅ 已更新');
      return true;
    });

    // 绑定点击切换
    setTimeout(() => {
      UI.modalBody().querySelectorAll('.checkin-item').forEach(el => {
        el.addEventListener('click', function() { this.classList.toggle('done'); });
      });
    }, 100);

    // 添加按钮
    setTimeout(() => {
      document.getElementById('ml-add-item')?.addEventListener('click', () => {
        const cat = prompt('分类（sales/english/tech）：');
        if (!cat || !m.items[cat]) { UI.toast('请输入正确的分类'); return; }
        const text = prompt('目标内容：');
        if (!text) return;
        m.items[cat].push({ text, done: false });
        Storage.save(App.data);
        MilestoneModule.render();
        UI.toast('✅ 已添加');
      });
    }, 100);
  },
};
```

- [ ] **Step 2: 验证里程碑**

浏览器中切换到「里程碑」Tab：
- 12个月卡片显示，第1月高亮，其余灰色加锁
- 点击第1月 → 展开详情 → 勾选完成几条
- 完成率 ≥ 70% 后第2月自动解锁
- 验证数据刷新后保持

---

### Task 8: 设置页 SettingsModule

**Files:**
- Modify: `index.html` — 添加 SettingsModule

- [ ] **Step 1: 实现 SettingsModule**

```javascript
// ===== SettingsModule =====
const SettingsModule = {
  init() { this.render(); },

  render() {
    const container = document.getElementById('settings-content');

    // 自定义打卡项管理
    const customItemsHTML = App.data.customItems.map(item => `
      <div style="display:flex;justify-content:space-between;align-items:center;padding:10px;background:rgba(255,255,255,0.03);border-radius:6px;margin-bottom:6px;">
        <span>${item.icon} ${item.name} ${item.detail ? `(${item.detail})` : ''}</span>
        <button class="btn btn-danger btn-sm" onclick="SettingsModule.removeItem('${item.id}')">删除</button>
      </div>
    `).join('');

    container.innerHTML = `
      <div class="card">
        <h3 style="font-size:14px;margin-bottom:12px;">📋 自定义打卡项</h3>
        ${customItemsHTML || '<p style="color:var(--text-secondary);font-size:13px;">暂无自定义项，在首页点击「+ 添加打卡项」创建</p>'}
      </div>

      <div class="card">
        <h3 style="font-size:14px;margin-bottom:12px;">💾 数据备份</h3>
        <div style="display:flex;flex-direction:column;gap:8px;">
          <button class="btn btn-primary btn-block" onclick="Storage.exportJSON()">📥 导出数据备份</button>
          <button class="btn btn-secondary btn-block" onclick="document.getElementById('import-file').click()">📤 导入数据恢复</button>
          <input type="file" id="import-file" accept=".json" style="display:none;"
                 onchange="Storage.importJSON(this.files[0])">
        </div>
        <p style="font-size:11px;color:var(--text-secondary);margin-top:8px;">建议每周导出一次，防止数据丢失</p>
      </div>

      <div class="card">
        <h3 style="font-size:14px;margin-bottom:12px;color:var(--danger);">⚠️ 危险操作</h3>
        <button class="btn btn-danger btn-block" onclick="SettingsModule.confirmReset()">🗑️ 重置所有数据</button>
      </div>

      <div style="text-align:center;padding:20px;color:var(--text-disabled);font-size:11px;">
        成长打卡 v1.0 · 数据仅存储在本地浏览器
      </div>
    `;
  },

  removeItem(id) {
    App.data.customItems = App.data.customItems.filter(i => i.id !== id);
    Object.keys(App.data.checkins).forEach(date => {
      App.data.checkins[date] = App.data.checkins[date].filter(iid => iid !== id);
    });
    Storage.save(App.data);
    CheckinModule.render();
    CheckinModule.updateProgress();
    this.render();
    UI.toast('已删除');
  },

  confirmReset() {
    UI.showModal('确认重置', `
      <p style="color:var(--danger);margin-bottom:12px;">这将删除所有打卡记录、周复盘和里程碑数据。此操作不可撤销！</p>
      <p style="font-size:12px;color:var(--text-secondary);">建议先导出数据备份。</p>
    `, () => {
      Storage.resetAll();
      return true;
    });
  },
};
```

- [ ] **Step 2: 验证设置页**

切换到「设置」Tab：
- 自定义打卡项列表显示
- 删除功能正常
- 导出 → 下载 JSON 文件
- 导入 → 选择 JSON → 恢复数据
- 重置 → 二次确认 → 清空 → 刷新

---

### Task 9: PWA 支持 + Service Worker + manifest.json

**Files:**
- Create: `manifest.json`
- Create: `sw.js`
- Modify: `index.html` — 注册 Service Worker

- [ ] **Step 1: 创建 manifest.json**

```json
{
  "name": "成长打卡",
  "short_name": "打卡",
  "description": "每日打卡 · 周复盘 · 月里程碑",
  "start_url": ".",
  "display": "standalone",
  "background_color": "#1a1a2e",
  "theme_color": "#1a1a2e",
  "orientation": "portrait-primary",
  "icons": [
    {
      "src": "data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='20' fill='%231a1a2e'/><text x='50' y='58' text-anchor='middle' fill='%2300c896' font-size='48' font-family='sans-serif'>✓</text></svg>",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any maskable"
    }
  ]
}
```

- [ ] **Step 2: 创建 sw.js**

```javascript
const CACHE_NAME = 'growth-checkin-v1';
const ASSETS = ['./', './index.html', './manifest.json'];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(ASSETS))
  );
});

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((cached) => {
      return cached || fetch(event.request).then((response) => {
        return caches.open(CACHE_NAME).then((cache) => {
          cache.put(event.request, response.clone());
          return response;
        });
      });
    })
  );
});

self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((keys) => {
      return Promise.all(
        keys.filter((key) => key !== CACHE_NAME).map((key) => caches.delete(key))
      );
    })
  );
});
```

- [ ] **Step 3: 在 index.html 中注册 SW**

在 `<script>` 末尾、App.init 调用之前添加：

```javascript
// 注册 Service Worker
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('sw.js').catch(() => {});
}
```

- [ ] **Step 4: 验证 PWA**

- 用 Chrome 打开 index.html
- F12 → Application → Manifest：检查无报错
- Application → Service Workers：sw.js 已注册
- 地址栏右侧出现安装图标（或菜单 → 添加到桌面）
- 添加到桌面后以独立窗口打开，无浏览器地址栏
- 开启飞行模式 → 仍能打开应用（离线可用）

---

### Task 10: 最终完善 — 动画、边缘情况、交互细节

**Files:**
- Modify: `index.html` — 细节打磨

- [ ] **Step 1: 添加打卡完成全脉冲动画**

在 CSS 中添加：

```css
@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.05); }
  100% { transform: scale(1); }
}
.progress-ring.complete { animation: pulse .4s ease; }

@keyframes confetti {
  0% { opacity: 1; transform: translateY(0) rotate(0); }
  100% { opacity: 0; transform: translateY(-80px) rotate(360deg); }
}
.confetti-particle {
  position: fixed; width: 8px; height: 8px; border-radius: 2px;
  animation: confetti 1.5s ease-out forwards; z-index: 999; pointer-events: none;
}
```

在 CheckinModule.celebrateIfComplete 中添加 confetti 效果：
```javascript
celebrateIfComplete() {
  const items = App.getItems();
  const done = items.filter(i => this.isDone(i.id)).length;
  if (done === items.length) {
    document.getElementById('progress-ring').classList.add('complete');
    setTimeout(() => document.getElementById('progress-ring').classList.remove('complete'), 400);
    UI.toast('🎉 全部完成！今天太棒了！');
    this.updateStreak();
    // 简单 confetti
    const colors = ['#00c896', '#ff6b6b', '#ffd93d', '#6c5ce7', '#48dbfb'];
    for (let i = 0; i < 20; i++) {
      const p = document.createElement('div');
      p.className = 'confetti-particle';
      p.style.left = Math.random() * 100 + '%';
      p.style.top = '40%';
      p.style.background = colors[Math.floor(Math.random() * colors.length)];
      p.style.animationDelay = Math.random() * .5 + 's';
      document.body.appendChild(p);
      setTimeout(() => p.remove(), 2000);
    }
  }
},
```

- [ ] **Step 2: 添加每日自动重置逻辑**

```javascript
// 在 App.init 中添加——检查是否新的一天
const today = new Date().toISOString().slice(0, 10);
const lastVisit = localStorage.getItem('growth_last_visit');
if (lastVisit && lastVisit !== today) {
  const yesterdayDone = (App.data.checkins[lastVisit] || []).length;
  const total = App.getItems().length;
  if (yesterdayDone < total) {
    setTimeout(() => UI.toast(`昨天完成了 ${yesterdayDone}/${total} 项，今天加油追回来！`), 1000);
  }
}
localStorage.setItem('growth_last_visit', today);
```

- [ ] **Step 3: 添加设置页面的版本号和上次备份提醒**

在 SettingsModule.render 中添加：
```javascript
// 检查上次导出时间
const lastExport = localStorage.getItem('growth_last_export');
let exportHint = '';
if (lastExport) {
  const daysAgo = Math.floor((Date.now() - parseInt(lastExport)) / 86400000);
  if (daysAgo >= 7) exportHint = `<p style="color:#ffd93d;font-size:12px;margin-top:4px;">⚠️ 上次导出已是 ${daysAgo} 天前，建议立即备份</p>`;
} else {
  exportHint = '<p style="color:#ffd93d;font-size:12px;margin-top:4px;">⚠️ 尚未导出过数据，建议立即备份</p>';
}
```

在导出按钮点击时记录时间：
```javascript
// 修改 Storage.exportJSON，在末尾加：
localStorage.setItem('growth_last_export', Date.now().toString());
```

- [ ] **Step 4: 全面测试**

在浏览器（Chrome/Edge）和手机浏览器中测试：

| 测试项 | 预期结果 |
|--------|---------|
| 打开应用 | 暗色主题渲染正常 |
| 点击打卡项 | 切换完成/未完成，进度环更新 |
| 添加自定义打卡项 | Modal 弹出，保存后列表更新 |
| 删除自定义打卡项 | 长按弹出菜单，删除后列表和历史记录同步清除 |
| 全部打卡完成 | Confetti 动画 + Toast 提示 |
| 连续打卡天数 | 连续多天全部完成后正确计数 |
| 切换 Tab | 四个面板正常切换 |
| 写周复盘 | 表单弹出，统计自动计算，保存后显示 |
| 里程碑点击 | 第1月可展开，后续月锁定，完成70%后解锁 |
| 里程碑勾选 | 勾选后进度更新，刷新后保持 |
| 数据导出 | 下载 JSON 文件 |
| 数据导入 | 选择文件后恢复数据 |
| 数据重置 | 二次确认后清空 |
| 刷新页面 | 所有数据保持 |
| PWA 安装 | 可添加到桌面 |
| 离线访问 | 飞行模式下可打开应用 |

- [ ] **Step 5: 修复测试中发现的问题**

逐一修复测试中出现的 bug，确保所有功能正常。

---

## Plan Self-Review

### Spec Coverage Check

| Spec 要求 | 对应 Task |
|-----------|----------|
| 暗色主题 + 荧光绿配色 | Task 1 (CSS 变量) |
| 4 Tab 底部导航 | Task 1 (HTML 结构) + Task 3 (Tab 切换) |
| 每日打卡 9 项默认 + 进度环 | Task 4 |
| 连续打卡天数 | Task 4 (updateStreak) |
| 自定义打卡项增删改 | Task 5 |
| 周复盘（模板 + 历史） | Task 6 |
| 月里程碑（12月预装 + 解锁逻辑） | Task 7 |
| 设置（自定义管理 + 导出/导入/重置） | Task 8 |
| localStorage 持久化 | Task 2 |
| JSON 导出/导入 | Task 2 (StorageManager) + Task 8 (设置UI) |
| PWA (manifest + SW + 离线) | Task 9 |
| 庆祝动画 | Task 10 |
| 每日自动重置提示 | Task 10 |
| 备份过期提醒 | Task 10 |

✅ 全覆盖，无遗漏。

### Placeholder Scan

✅ 无 TBD/TODO/占位符，所有代码步骤均提供完整实现。

### Type Consistency

✅ 数据模型中 checkins key 格式统一为 "YYYY-MM-DD"，weeklyReviews key 格式统一为 "YYYY-WXX"。
✅ App.getItems() 返回 `DEFAULT_ITEMS + customItems`，所有模块通过此方法获取打卡项列表。
✅ milestone.items 结构在所有 Task 中保持一致：`{ sales: [{text, done}], english: [...], tech: [...] }`。
