<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>کد مینی اپ هوش مصنوعی</title>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #000000;
    --bg-2: #0d0d0d;
    --bg-3: #161616;
    --bg-4: #1f1f1f;
    --bg-5: #2a2a2a;
    --border: #262626;
    --border-2: #333333;
    --text: #f5f5f5;
    --text-2: #b8b8b8;
    --text-3: #6e6e6e;
    --accent: #4f8cff;
    --accent-2: #3b76e8;
    --accent-soft: rgba(79,140,255,0.14);
    --success: #22c55e;
    --danger: #ef4444;
    --transition: 0.18s cubic-bezier(0.4, 0, 0.2, 1);
  }

  html, body { height: 100%; overflow: hidden; }

  body {
    font-family: 'Vazirmatn', system-ui, -apple-system, sans-serif;
    background: var(--bg);
    color: var(--text);
    display: flex;
    flex-direction: column;
    font-size: 14px;
    -webkit-font-smoothing: antialiased;
  }

  ::-webkit-scrollbar { width: 5px; }
  ::-webkit-scrollbar-track { background: transparent; }
  ::-webkit-scrollbar-thumb { background: #2e2e2e; border-radius: 4px; }
  ::-webkit-scrollbar-thumb:hover { background: #444; }

  /* ============ هدر ============ */
  .topbar {
    height: 54px;
    padding: 0 12px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    background: var(--bg);
    border-bottom: 1px solid var(--border);
    flex-shrink: 0;
    z-index: 20;
  }
  .topbar-left { display: flex; align-items: center; gap: 4px; min-width: 0; }
  .topbar-title {
    font-size: 14px; font-weight: 600; color: var(--text);
    white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
  }
  .topbar-right { display: flex; align-items: center; gap: 4px; }

  .icon-btn {
    width: 36px; height: 36px;
    display: inline-flex; align-items: center; justify-content: center;
    background: transparent; border: none; border-radius: 10px;
    color: var(--text-2); cursor: pointer;
    transition: all var(--transition); flex-shrink: 0;
  }
  .icon-btn:hover { background: var(--bg-4); color: var(--text); }
  .icon-btn:active { background: var(--bg-5); transform: scale(0.94); }
  .icon-btn.active { background: var(--accent-soft); color: var(--accent); }
  .icon-btn svg { width: 20px; height: 20px; }

  main { flex: 1; display: flex; overflow: hidden; position: relative; }

  /* ============ سایدبار ============ */
  #sidebar {
    width: 250px;
    background: var(--bg-2);
    border-left: 1px solid var(--border);
    display: flex; flex-direction: column; flex-shrink: 0;
    position: absolute; top: 0; right: 0; height: 100%; z-index: 30;
    transform: translateX(100%);
    transition: transform 0.25s cubic-bezier(0.4, 0, 0.2, 1);
    box-shadow: -8px 0 32px rgba(0,0,0,0.6);
  }
  #sidebar.open { transform: translateX(0); }

  .sidebar-head {
    padding: 14px 14px 10px;
    display: flex; justify-content: space-between; align-items: center;
  }
  .sidebar-head span { font-size: 12px; font-weight: 600; color: var(--text-3); }

  .btn-new-proj {
    display: inline-flex; align-items: center; gap: 5px;
    padding: 6px 12px; border-radius: 8px;
    background: var(--accent); border: none; color: #fff;
    font-size: 12px; font-weight: 600; cursor: pointer;
    font-family: inherit; transition: all var(--transition);
  }
  .btn-new-proj:hover { background: var(--accent-2); }
  .btn-new-proj svg { width: 14px; height: 14px; }

  #projectList {
    flex: 1; overflow-y: auto; padding: 8px;
    display: flex; flex-direction: column; gap: 2px;
  }
  .project-item {
    padding: 10px; border-radius: 10px;
    color: var(--text-2); cursor: pointer; font-size: 13px;
    display: flex; justify-content: space-between; align-items: center;
    gap: 8px; transition: all var(--transition);
  }
  .project-item:hover { background: var(--bg-4); color: var(--text); }
  .project-item.active { background: var(--bg-4); color: var(--text); }
  .project-item .p-left {
    display: flex; align-items: center; gap: 8px;
    overflow: hidden; flex: 1;
  }
  .project-item .p-left svg { width: 15px; height: 15px; flex-shrink: 0; opacity: 0.7; }
  .project-item.active .p-left svg { color: var(--accent); opacity: 1; }
  .project-item .p-name { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
  .project-item .p-del {
    width: 24px; height: 24px;
    display: flex; align-items: center; justify-content: center;
    border-radius: 6px; opacity: 0; color: var(--text-3);
    transition: all var(--transition); flex-shrink: 0;
  }
  .project-item:hover .p-del { opacity: 1; }
  .project-item .p-del:hover { background: rgba(239,68,68,0.15); color: var(--danger); }
  .project-item .p-del svg { width: 14px; height: 14px; }

  /* ============ ستون چت ============ */
  #chatCol {
    width: 420px; min-width: 320px;
    display: flex; flex-direction: column;
    background: var(--bg);
    border-left: 1px solid var(--border);
    flex-shrink: 0;
  }
  #chat {
    flex: 1; overflow-y: auto; padding: 16px 14px 8px;
    display: flex; flex-direction: column; gap: 14px;
    scroll-behavior: smooth;
  }

  .msg-user {
    align-self: flex-start; max-width: 82%;
    background: var(--bg-4); color: var(--text);
    padding: 9px 14px;
    border-radius: 16px 16px 16px 4px;
    font-size: 13.5px; line-height: 1.7;
    white-space: pre-wrap; word-wrap: break-word;
    animation: fadeUp 0.25s ease;
  }

  .msg-bot {
    align-self: stretch; color: var(--text);
    font-size: 13.5px; line-height: 1.85;
    padding: 0 2px; white-space: pre-wrap; word-wrap: break-word;
    animation: fadeUp 0.25s ease;
  }
  .msg-bot .bot-status {
    display: inline-flex; align-items: center; gap: 7px;
    color: var(--text-2); font-size: 12.5px; margin-bottom: 4px;
  }
  .msg-bot .bot-status svg { width: 15px; height: 15px; color: var(--accent); }

  .msg-error {
    align-self: center;
    background: rgba(239,68,68,0.1);
    border: 1px solid rgba(239,68,68,0.25);
    color: #fca5a5;
    padding: 8px 14px; border-radius: 10px;
    font-size: 12px;
    display: flex; align-items: center; gap: 8px;
  }
  .msg-error svg { width: 15px; height: 15px; flex-shrink: 0; }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(6px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .think-dots { display: inline-flex; gap: 4px; align-items: center; }
  .think-dots span {
    width: 5px; height: 5px; border-radius: 50%;
    background: var(--text-3);
    animation: thinkBounce 1.3s ease-in-out infinite;
  }
  .think-dots span:nth-child(2) { animation-delay: 0.18s; }
  .think-dots span:nth-child(3) { animation-delay: 0.36s; }
  @keyframes thinkBounce {
    0%, 80%, 100% { transform: scale(0.7); opacity: 0.4; }
    40% { transform: scale(1.15); opacity: 1; }
  }

  .msg-images { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 8px; }
  .msg-images img {
    max-width: 140px; max-height: 140px;
    border-radius: 10px; object-fit: cover;
    border: 1px solid var(--border-2);
  }

  /* ============ منابع جستجو ============ */
  .sources-box {
    margin-top: 10px;
    padding: 10px 12px;
    background: var(--bg-2);
    border: 1px solid var(--border);
    border-radius: 12px;
    display: flex; flex-direction: column; gap: 6px;
  }
  .sources-head {
    display: flex; align-items: center; gap: 6px;
    font-size: 11.5px; font-weight: 600;
    color: var(--text-3);
    margin-bottom: 2px;
  }
  .sources-head svg { width: 13px; height: 13px; color: var(--accent); }

  .source-item {
    display: flex; align-items: flex-start; gap: 8px;
    padding: 6px 8px;
    border-radius: 8px;
    background: var(--bg-3);
    text-decoration: none;
    color: var(--text-2);
    font-size: 12px;
    line-height: 1.5;
    transition: all var(--transition);
    border: 1px solid transparent;
  }
  .source-item:hover {
    background: var(--bg-4);
    border-color: var(--border-2);
    color: var(--text);
  }
  .source-num {
    width: 18px; height: 18px;
    border-radius: 50%;
    background: var(--accent-soft);
    color: var(--accent);
    font-size: 10px; font-weight: 700;
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
    margin-top: 1px;
  }
  .source-text {
    flex: 1;
    overflow: hidden;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
  }
  .source-domain {
    font-size: 10.5px;
    color: var(--text-3);
    margin-top: 2px;
    display: block;
  }

  /* ============ ناحیه ورودی ============ */
  #composerWrap {
    padding: 8px 12px 14px;
    background: var(--bg);
    flex-shrink: 0;
  }
  #attachPreview {
    display: none; flex-wrap: wrap; gap: 6px;
    padding: 6px 4px 10px;
  }
  #attachPreview.show { display: flex; }
  .attach-thumb {
    position: relative; width: 58px; height: 58px;
    border-radius: 10px; overflow: hidden;
    border: 1px solid var(--border-2);
  }
  .attach-thumb img { width: 100%; height: 100%; object-fit: cover; }
  .attach-thumb .rm {
    position: absolute; top: 2px; left: 2px;
    width: 18px; height: 18px; border-radius: 50%;
    background: rgba(0,0,0,0.75); color: #fff;
    display: flex; align-items: center; justify-content: center;
    cursor: pointer;
  }
  .attach-thumb .rm svg { width: 10px; height: 10px; }

  .composer-box {
    background: var(--bg-3);
    border: 1px solid var(--border);
    border-radius: 22px;
    padding: 10px 12px 8px;
    transition: border-color var(--transition), box-shadow var(--transition);
  }
  .composer-box:focus-within {
    border-color: var(--border-2);
    box-shadow: 0 0 0 3px rgba(255,255,255,0.03);
  }

  #input {
    width: 100%; resize: none;
    background: transparent; border: none;
    color: var(--text);
    font-family: inherit; font-size: 14px; line-height: 1.6;
    min-height: 26px; max-height: 120px;
    outline: none; padding: 2px 2px 8px;
  }
  #input::placeholder { color: var(--text-3); }

  .composer-actions { display: flex; align-items: center; gap: 4px; }

  .action-pill {
    display: inline-flex; align-items: center; gap: 6px;
    height: 34px; padding: 0 12px;
    border-radius: 17px;
    background: var(--bg-4);
    border: 1px solid var(--border-2);
    color: var(--text-2);
    font-family: inherit; font-size: 12.5px; font-weight: 500;
    cursor: pointer; transition: all var(--transition);
  }
  .action-pill:hover { background: var(--bg-5); color: var(--text); }
  .action-pill.active {
    background: var(--accent-soft);
    border-color: var(--accent);
    color: var(--accent);
  }
  .action-pill svg { width: 16px; height: 16px; }

  .composer-right {
    margin-right: auto;
    display: flex; align-items: center; gap: 4px;
  }

  .circle-btn {
    width: 34px; height: 34px; border-radius: 50%;
    border: 1px solid var(--border-2);
    background: var(--bg-4); color: var(--text-2);
    display: inline-flex; align-items: center; justify-content: center;
    cursor: pointer; transition: all var(--transition);
  }
  .circle-btn:hover { background: var(--bg-5); color: var(--text); }
  .circle-btn svg { width: 17px; height: 17px; }

  .send-btn {
    width: 34px; height: 34px; border-radius: 50%;
    border: none; background: var(--accent); color: #fff;
    display: inline-flex; align-items: center; justify-content: center;
    cursor: pointer; transition: all var(--transition);
  }
  .send-btn:hover:not(:disabled) { background: var(--accent-2); transform: scale(1.05); }
  .send-btn:disabled { opacity: 0.35; cursor: not-allowed; }
  .send-btn svg { width: 17px; height: 17px; }

  /* ============ پنل خروجی ============ */
  #workCol {
    flex: 1; display: flex; flex-direction: column;
    background: var(--bg); min-width: 0;
  }
  .work-top {
    height: 44px; display: flex; align-items: center;
    padding: 0 10px; gap: 6px;
    background: var(--bg-2);
    border-bottom: 1px solid var(--border);
    flex-shrink: 0;
  }
  .seg-tabs {
    display: flex; gap: 2px;
    background: var(--bg); padding: 3px;
    border-radius: 10px; border: 1px solid var(--border);
  }
  .seg-tab {
    padding: 5px 12px; border-radius: 7px;
    background: transparent; border: none;
    color: var(--text-3);
    font-family: inherit; font-size: 12px; font-weight: 500;
    cursor: pointer; transition: all var(--transition);
    display: inline-flex; align-items: center; gap: 5px;
  }
  .seg-tab:hover { color: var(--text-2); }
  .seg-tab.active { background: var(--bg-4); color: var(--text); }
  .seg-tab svg { width: 14px; height: 14px; }

  .work-tools { margin-right: auto; display: flex; gap: 2px; }
  .work-tools .icon-btn { width: 32px; height: 32px; }
  .work-tools .icon-btn svg { width: 16px; height: 16px; }

  #fileBar {
    display: none; padding: 8px 12px;
    background: var(--bg-2);
    border-bottom: 1px solid var(--border);
    gap: 6px; overflow-x: auto; flex-shrink: 0;
  }
  #fileBar.show { display: flex; }
  .file-chip {
    padding: 4px 10px; border-radius: 7px;
    background: var(--bg); border: 1px solid var(--border);
    color: var(--text-3); font-size: 11.5px;
    font-family: 'JetBrains Mono', monospace;
    cursor: pointer; white-space: nowrap;
    transition: all var(--transition);
    display: inline-flex; align-items: center; gap: 5px;
  }
  .file-chip:hover { border-color: var(--border-2); color: var(--text-2); }
  .file-chip.active { background: var(--accent-soft); border-color: var(--accent); color: var(--accent); }
  .file-chip .dot { width: 5px; height: 5px; border-radius: 50%; background: currentColor; }

  #workArea { flex: 1; position: relative; overflow: hidden; background: #fff; }
  #previewFrame { width: 100%; height: 100%; border: none; background: #fff; display: block; }
  #codeEditor {
    width: 100%; height: 100%; border: none;
    background: #0a0a0a; color: #c7d7fe;
    font-family: 'JetBrains Mono', monospace; font-size: 12.5px;
    padding: 16px; resize: none; outline: none;
    display: none; line-height: 1.7;
    direction: ltr; text-align: left; tab-size: 2;
  }

  .empty-state {
    position: absolute; inset: 0;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    gap: 14px; padding: 30px; text-align: center;
    background: var(--bg); color: var(--text-3);
  }
  .empty-state .es-icon {
    width: 54px; height: 54px; border-radius: 14px;
    background: var(--bg-3); border: 1px solid var(--border);
    display: flex; align-items: center; justify-content: center;
    color: var(--text-3);
  }
  .empty-state .es-icon svg { width: 26px; height: 26px; }
  .empty-state h3 { font-size: 14px; color: var(--text-2); font-weight: 600; }
  .empty-state p { font-size: 12.5px; max-width: 300px; line-height: 1.7; }

  /* ============ Toast ============ */
  #toast {
    position: fixed; bottom: 20px; left: 50%;
    transform: translateX(-50%) translateY(80px);
    background: var(--bg-4); border: 1px solid var(--border-2);
    padding: 10px 18px; border-radius: 12px;
    color: var(--text); font-size: 12.5px; font-weight: 500;
    box-shadow: 0 8px 32px rgba(0,0,0,0.5);
    opacity: 0; transition: all 0.28s cubic-bezier(0.4, 0, 0.2, 1);
    z-index: 1000;
    display: flex; align-items: center; gap: 8px;
    pointer-events: none;
  }
  #toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
  #toast svg { width: 15px; height: 15px; flex-shrink: 0; }
  #toast.success svg { color: var(--success); }
  #toast.error svg { color: var(--danger); }

  /* ============ Drag overlay ============ */
  #dragOverlay {
    position: fixed; inset: 0;
    background: rgba(79,140,255,0.08);
    border: 2px dashed var(--accent);
    display: none; align-items: center; justify-content: center;
    z-index: 500; pointer-events: none;
  }
  #dragOverlay.show { display: flex; }
  #dragOverlay .drag-box {
    background: var(--bg-4); padding: 20px 32px;
    border-radius: 16px; font-size: 14px; font-weight: 600;
    color: var(--accent);
    display: flex; align-items: center; gap: 10px;
  }
  #dragOverlay svg { width: 22px; height: 22px; }

  /* ============ موبایل ============ */
  @media (max-width: 860px) {
    main { flex-direction: column; }
    #chatCol {
      width: 100%; height: 52%;
      border-left: none;
      border-bottom: 1px solid var(--border);
    }
    #workCol { height: 48%; }
    .topbar-title { font-size: 13px; }
    .action-pill span { display: none; }
    .action-pill { padding: 0 10px; }
  }
</style>
</head>
<body>

<!-- ============ هدر ============ -->
<div class="topbar">
  <div class="topbar-left">
    <button class="icon-btn" id="btnMenu" title="منو">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
        <line x1="4" y1="7" x2="20" y2="7"/>
        <line x1="4" y1="12" x2="16" y2="12"/>
        <line x1="4" y1="17" x2="20" y2="17"/>
      </svg>
    </button>
    <span class="topbar-title" id="projTitle">کد مینی اپ هوش مصنوعی</span>
  </div>

  <div class="topbar-right">
    <button class="icon-btn" id="btnClear" title="پاک کردن حافظه چت">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <polyline points="3 6 5 6 21 6"/>
        <path d="M19 6l-1 14a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2L5 6"/>
        <path d="M10 11v6M14 11v6"/>
        <path d="M9 6V4a1 1 0 0 1 1-1h4a1 1 0 0 1 1 1v2"/>
      </svg>
    </button>
    <button class="icon-btn" id="btnNewChat" title="پروژه جدید">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <circle cx="12" cy="12" r="10"/>
        <line x1="12" y1="8" x2="12" y2="16"/>
        <line x1="8" y1="12" x2="16" y2="12"/>
      </svg>
    </button>
  </div>
</div>

<main>
  <!-- ============ سایدبار ============ -->
  <aside id="sidebar">
    <div class="sidebar-head">
      <span>پروژه‌ها</span>
      <button class="btn-new-proj" id="btnNewProj">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
          <line x1="12" y1="5" x2="12" y2="19"/>
          <line x1="5" y1="12" x2="19" y2="12"/>
        </svg>
        جدید
      </button>
    </div>
    <div id="projectList"></div>
  </aside>

  <!-- ============ چت ============ -->
  <section id="chatCol">
    <div id="chat"></div>

    <div id="composerWrap">
      <div id="attachPreview"></div>

      <div class="composer-box">
        <textarea id="input" placeholder="پیامت رو بنویس یا عکس بفرست..."></textarea>

        <div class="composer-actions">
          <button class="action-pill" id="btnAttach" title="پیوست عکس">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M21.44 11.05l-9.19 9.19a6 6 0 0 1-8.49-8.49l9.19-9.19a4 4 0 0 1 5.66 5.66l-9.2 9.19a2 2 0 0 1-2.83-2.83l8.49-8.48"/>
            </svg>
            <span>پیوست</span>
          </button>

          <button class="action-pill" id="btnThink" title="حالت تفکر عمیق">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="12" cy="12" r="3"/>
              <path d="M12 2v3M12 19v3M4.2 4.2l2.1 2.1M17.7 17.7l2.1 2.1M2 12h3M19 12h3M4.2 19.8l2.1-2.1M17.7 6.3l2.1-2.1"/>
            </svg>
            <span>تفکر</span>
          </button>

          <button class="action-pill active" id="btnSearch" title="جستجو در وب">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="12" cy="12" r="10"/>
              <line x1="2" y1="12" x2="22" y2="12"/>
              <path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/>
            </svg>
            <span>جستجو</span>
          </button>

          <div class="composer-right">
            <button class="circle-btn" id="btnAddMore" title="افزودن">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
                <line x1="12" y1="5" x2="12" y2="19"/>
                <line x1="5" y1="12" x2="19" y2="12"/>
              </svg>
            </button>
            <button class="send-btn" id="sendBtn" title="ارسال">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                <line x1="12" y1="19" x2="12" y2="5"/>
                <polyline points="5 12 12 5 19 12"/>
              </svg>
            </button>
          </div>
        </div>
      </div>
    </div>

    <input type="file" id="fileInput" accept="image/*" multiple style="display:none">
  </section>

  <!-- ============ خروجی ============ -->
  <section id="workCol">
    <div class="work-top">
      <div class="seg-tabs">
        <button class="seg-tab active" id="tabPreview">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/>
            <circle cx="12" cy="12" r="3"/>
          </svg>
          پیش‌نمایش
        </button>
        <button class="seg-tab" id="tabCode">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="16 18 22 12 16 6"/>
            <polyline points="8 6 2 12 8 18"/>
          </svg>
          کد
        </button>
      </div>

      <div class="work-tools">
        <button class="icon-btn" id="btnReload" title="رفرش">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="23 4 23 10 17 10"/>
            <path d="M20.49 15a9 9 0 1 1-2.12-9.36L23 10"/>
          </svg>
        </button>
        <button class="icon-btn" id="btnCopy" title="کپی کد">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <rect x="9" y="9" width="13" height="13" rx="2"/>
            <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/>
          </svg>
        </button>
        <button class="icon-btn" id="btnDownload" title="دانلود">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
            <polyline points="7 10 12 15 17 10"/>
            <line x1="12" y1="15" x2="12" y2="3"/>
          </svg>
        </button>
      </div>
    </div>

    <div id="fileBar"></div>

    <div id="workArea">
      <iframe id="previewFrame" sandbox="allow-scripts allow-modals allow-forms allow-popups allow-same-origin"></iframe>
      <textarea id="codeEditor" spellcheck="false"></textarea>

      <div class="empty-state" id="emptyState">
        <div class="es-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
            <rect x="2" y="3" width="20" height="14" rx="2"/>
            <line x1="8" y1="21" x2="16" y2="21"/>
            <line x1="12" y1="17" x2="12" y2="21"/>
          </svg>
        </div>
        <h3>هنوز چیزی نساختی</h3>
        <p>از چت بخواه چی بسازه یا عکس بفرست. می‌تونی بگی «مستندات تلگرام رو نگاه کن و یه ربات ساده بساز».</p>
      </div>
    </div>
  </section>
</main>

<div id="toast"></div>

<div id="dragOverlay">
  <div class="drag-box">
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
      <polyline points="17 8 12 3 7 8"/>
      <line x1="12" y1="3" x2="12" y2="15"/>
    </svg>
    عکس رو رها کن تا پیوست بشه
  </div>
</div>

<script>
// ============================================================
// تنظیمات
// ============================================================
const API_KEY = 'AQ.Ab8RN6I2cMBRSypc-9ZPzPWFHZsu0gomNMXpfzYbhcZ7n6eiuw';
const API_BASE = "https://generativelanguage.googleapis.com/v1beta/models";
const MODEL = "gemini-2.5-flash"; // مدل جدید با پشتیبانی کامل جستجو
const STORAGE_KEY = "ai_code_builder_v4";

// ============================================================
// پرامپت سیستمی
// ============================================================
const SYSTEM_PROMPT = `تو یک مهندس نرم‌افزار ارشد و متخصص فرانت‌اند هستی که در یک محیط ساخت اپلیکیشن زنده کار می‌کنی.

قوانین حیاتی:
1. همیشه یک فایل HTML کامل و مستقل برگردان (شامل <!DOCTYPE html>، <html>، <head>، <style>، <body>، <script>).
2. همه CSS و JS را داخل همان فایل قرار بده (inline). هیچ فایل خارجی لازم نباشد مگر CDN معتبر.
3. فقط و فقط کد HTML برگردان. هیچ توضیح اضافه، هیچ \`\`\`html و هیچ متن دیگری خارج از کد ننویس.
4. خروجی تو باید دقیقاً از <!DOCTYPE html> شروع شود و با </html> تمام شود.
5. کد باید بدون خطا اجرا شود و کاملاً ریسپانسیو باشد.
6. اگر کاربر گفت چیزی را تغییر بده، کل کد قبلی را با تغییرات جدید برگردان.
7. از کتابخانه‌های معتبر CDN (Tailwind، Alpine.js، Chart.js و...) در صورت نیاز استفاده کن.

قوانین طراحی:
8. هرگز از ایموجی (emoji) در کد استفاده نکن. به جای هر ایموجی از آیکون‌های گرافیکی SVG درون‌خطی استفاده کن.
9. طراحی باید مدرن، تمیز، با انیمیشن‌های نرم و فونت مناسب فارسی باشد.
10. اگر محتوا فارسی است، جهت راست‌چین (dir="rtl") و فونت Vazirmatn یا مشابه استفاده کن.
11. از رنگ‌های هماهنگ و فضای خالی مناسب استفاده کن.

جستجوی وب:
12. تو به اینترنت دسترسی داری و می‌توانی مستندات، APIها و اطلاعات به‌روز را جستجو کنی.
13. اگر کاربر درباره مستندات، API، کتابخانه یا اطلاعات به‌روز پرسید، از جستجو استفاده کن و پاسخ دقیق بده.
14. اگر کاربر خواست بر اساس مستندات چیزی بسازی (مثل ربات تلگرام، API خاص و...)، اول جستجو کن، سپس کد بساز.

اگر کاربر عکس فرستاد، آن را تحلیل کن و بر اساس آن کد بساز یا تغییر بده.
اگر درخواست غیر از کد بود (سوال برنامه‌نویسی، توضیح)، فقط متن پاسخ بده بدون HTML.
زبان پاسخ فارسی باشد اگر کاربر فارسی صحبت می‌کند.`;

// ============================================================
// State
// ============================================================
let state = {
  projects: [],
  activeProjectId: null,
  activeFile: "html",
  thinkMode: false,
  searchMode: true, // پیش‌فرض روشن
};

let attachedImages = [];

const $ = id => document.getElementById(id);

const chatBox = $("chat");
const input = $("input");
const sendBtn = $("sendBtn");
const previewFrame = $("previewFrame");
const codeEditor = $("codeEditor");
const fileBar = $("fileBar");
const projectList = $("projectList");
const sidebar = $("sidebar");
const emptyState = $("emptyState");
const toastEl = $("toast");
const attachPreview = $("attachPreview");
const fileInput = $("fileInput");
const projTitle = $("projTitle");

function uid() { return Date.now().toString(36) + Math.random().toString(36).slice(2, 7); }

function escapeHtml(s) {
  return String(s).replace(/[&<>"']/g, c => ({
    "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
  }[c]));
}

// ============================================================
// Toast
// ============================================================
let toastTimer;
function toast(msg, type = "info") {
  clearTimeout(toastTimer);
  const icons = {
    success: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>',
    error: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="15" y1="9" x2="9" y2="15"/><line x1="9" y1="9" x2="15" y2="15"/></svg>',
    info: ''
  };
  toastEl.innerHTML = (icons[type] || '') + `<span>${escapeHtml(msg)}</span>`;
  toastEl.className = "show " + type;
  toastTimer = setTimeout(() => toastEl.className = "", 2400);
}

// ============================================================
// ذخیره‌سازی
// ============================================================
function loadState() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) {
      const p = JSON.parse(raw);
      state = { ...state, ...p };
    }
  } catch (e) { console.warn(e); }
  if (!state.projects.length) createProject("پروژه اول", false);
  if (!state.projects.find(p => p.id === state.activeProjectId)) {
    state.activeProjectId = state.projects[0].id;
  }
}

function saveState() {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }
  catch (e) { console.warn(e); }
}

function currentProject() {
  return state.projects.find(p => p.id === state.activeProjectId);
}

function createProject(name = "پروژه جدید", save = true) {
  const proj = {
    id: uid(),
    name,
    files: { html: "", css: "", js: "" },
    history: [],
    createdAt: Date.now(),
  };
  state.projects.unshift(proj);
  state.activeProjectId = proj.id;
  if (save) saveState();
  renderAll();
  return proj;
}

function deleteProject(id) {
  if (!confirm("این پروژه پاک بشه؟")) return;
  state.projects = state.projects.filter(p => p.id !== id);
  if (!state.projects.length) createProject("پروژه اول", false);
  if (state.activeProjectId === id) state.activeProjectId = state.projects[0].id;
  saveState();
  renderAll();
  toast("پروژه حذف شد", "success");
}

// ============================================================
// رندرها
// ============================================================
function renderAll() {
  renderProjectList();
  renderChat();
  renderCode();
  const proj = currentProject();
  projTitle.textContent = proj ? proj.name : "کد مینی اپ هوش مصنوعی";
}

function renderProjectList() {
  projectList.innerHTML = "";
  state.projects.forEach(p => {
    const div = document.createElement("div");
    div.className = "project-item" + (p.id === state.activeProjectId ? " active" : "");
    div.innerHTML = `
      <div class="p-left">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
          <polyline points="14 2 14 8 20 8"/>
        </svg>
        <span class="p-name">${escapeHtml(p.name)}</span>
      </div>
      <span class="p-del">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
          <line x1="18" y1="6" x2="6" y2="18"/>
          <line x1="6" y1="6" x2="18" y2="18"/>
        </svg>
      </span>
    `;
    div.querySelector(".p-left").addEventListener("click", () => {
      state.activeProjectId = p.id;
      saveState();
      renderAll();
      sidebar.classList.remove("open");
    });
    div.querySelector(".p-del").addEventListener("click", e => {
      e.stopPropagation();
      deleteProject(p.id);
    });
    projectList.appendChild(div);
  });
}

function renderChat() {
  chatBox.innerHTML = "";
  const proj = currentProject();
  if (!proj) return;

  if (!proj.history.length) {
    addBotMessage("سلام. بگو چی بسازم یا عکس بفرست. می‌تونی بگی «مستندات ربات تلگرام رو نگاه کن و یه نمونه بساز».", [], false);
    return;
  }

  proj.history.forEach(m => {
    if (m.role === "user") {
      addUserMessage(m.text, m.images || [], false);
    } else {
      addBotMessage(m.text, m.sources || [], false);
    }
  });
}

function addUserMessage(text, images = [], save = true) {
  const div = document.createElement("div");
  div.className = "msg-user";

  if (images && images.length) {
    const wrap = document.createElement("div");
    wrap.className = "msg-images";
    images.forEach(src => {
      const img = document.createElement("img");
      img.src = src;
      wrap.appendChild(img);
    });
    div.appendChild(wrap);
  }

  if (text) {
    const span = document.createElement("div");
    span.textContent = text;
    div.appendChild(span);
  }

  chatBox.appendChild(div);
  chatBox.scrollTop = chatBox.scrollHeight;
  return div;
}

function addBotMessage(text, sources = [], save = true) {
  const div = document.createElement("div");
  div.className = "msg-bot";

  const status = document.createElement("div");
  status.className = "bot-status";
  status.innerHTML = `
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M12 2a10 10 0 0 1 10 10c0 5-4 9-10 9-1 0-2 0-3-1l-4 2 1-4c-2-2-4-4-4-6a10 10 0 0 1 10-10z"/>
    </svg>
    هوش مصنوعی
  `;
  div.appendChild(status);

  const content = document.createElement("div");
  content.textContent = text;
  div.appendChild(content);

  // منابع
  if (sources && sources.length) {
    const box = document.createElement("div");
    box.className = "sources-box";
    box.innerHTML = `
      <div class="sources-head">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <circle cx="12" cy="12" r="10"/>
          <line x1="2" y1="12" x2="22" y2="12"/>
          <path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/>
        </svg>
        منابع جستجو
      </div>
    `;
    sources.forEach((s, i) => {
      const a = document.createElement("a");
      a.className = "source-item";
      a.href = s.uri;
      a.target = "_blank";
      a.rel = "noopener";
      let domain = "";
      try { domain = new URL(s.uri).hostname.replace(/^www\./, ""); } catch {}
      a.innerHTML = `
        <span class="source-num">${i + 1}</span>
        <span class="source-text">
          ${escapeHtml(s.title || domain || s.uri)}
          ${domain ? `<span class="source-domain">${escapeHtml(domain)}</span>` : ''}
        </span>
      `;
      box.appendChild(a);
    });
    div.appendChild(box);
  }

  chatBox.appendChild(div);
  chatBox.scrollTop = chatBox.scrollHeight;
  return { wrapper: div, content };
}

function addThinkingIndicator() {
  const div = document.createElement("div");
  div.className = "msg-bot";
  div.innerHTML = `
    <div class="bot-status">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M12 2a10 10 0 0 1 10 10c0 5-4 9-10 9-1 0-2 0-3-1l-4 2 1-4c-2-2-4-4-4-6a10 10 0 0 1 10-10z"/>
      </svg>
      ${state.searchMode ? "در حال جستجو و فکر کردن" : "در حال فکر کردن"}
    </div>
    <div class="think-dots"><span></span><span></span><span></span></div>
  `;
  chatBox.appendChild(div);
  chatBox.scrollTop = chatBox.scrollHeight;
  return div;
}

function addErrorMessage(msg) {
  const div = document.createElement("div");
  div.className = "msg-error";
  div.innerHTML = `
    <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <circle cx="12" cy="12" r="10"/>
      <line x1="12" y1="8" x2="12" y2="12"/>
      <line x1="12" y1="16" x2="12.01" y2="16"/>
    </svg>
    <span>${escapeHtml(msg)}</span>
  `;
  chatBox.appendChild(div);
  chatBox.scrollTop = chatBox.scrollHeight;
}

function renderCode() {
  const proj = currentProject();
  if (!proj) return;

  const files = Object.entries(proj.files).filter(([, v]) => v.trim());
  if (files.length > 1) {
    fileBar.classList.add("show");
    fileBar.innerHTML = "";
    files.forEach(([name]) => {
      const chip = document.createElement("div");
      chip.className = "file-chip" + (name === state.activeFile ? " active" : "");
      const label = name === "html" ? "index.html" : name === "css" ? "style.css" : "script.js";
      chip.innerHTML = `<span class="dot"></span>${label}`;
      chip.addEventListener("click", () => {
        state.activeFile = name;
        saveState();
        renderCode();
      });
      fileBar.appendChild(chip);
    });
  } else {
    fileBar.classList.remove("show");
  }

  codeEditor.value = proj.files[state.activeFile] || "";

  const fullHTML = buildFullHTML(proj.files);
  if (fullHTML) {
    emptyState.style.display = "none";
    previewFrame.srcdoc = fullHTML;
  } else {
    emptyState.style.display = "flex";
    previewFrame.srcdoc = "";
  }
}

function buildFullHTML(files) {
  if (files.html) {
    if (/<html/i.test(files.html)) return files.html;
    return `<!DOCTYPE html><html lang="fa" dir="rtl"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1.0"><style>${files.css}</style></head><body>${files.html}<script>${files.js}<\/script></body></html>`;
  }
  if (files.css || files.js) {
    return `<!DOCTYPE html><html lang="fa" dir="rtl"><head><meta charset="UTF-8"><style>${files.css}</style></head><body><script>${files.js}<\/script></body></html>`;
  }
  return "";
}

// ============================================================
// پیوست عکس
// ============================================================
function fileToDataUrl(file) {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = () => resolve(reader.result);
    reader.onerror = reject;
    reader.readAsDataURL(file);
  });
}

async function addImages(files) {
  for (const file of files) {
    if (!file.type.startsWith("image/")) continue;
    if (file.size > 8 * 1024 * 1024) { toast("حجم عکس بیش از ۸ مگابایت است", "error"); continue; }
    const dataUrl = await fileToDataUrl(file);
    attachedImages.push({ id: uid(), dataUrl, mime: file.type });
  }
  renderAttachPreview();
}

function renderAttachPreview() {
  if (!attachedImages.length) {
    attachPreview.classList.remove("show");
    attachPreview.innerHTML = "";
    return;
  }
  attachPreview.classList.add("show");
  attachPreview.innerHTML = "";
  attachedImages.forEach(img => {
    const div = document.createElement("div");
    div.className = "attach-thumb";
    div.innerHTML = `<img src="${img.dataUrl}"><span class="rm"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg></span>`;
    div.querySelector(".rm").addEventListener("click", () => {
      attachedImages = attachedImages.filter(i => i.id !== img.id);
      renderAttachPreview();
    });
    attachPreview.appendChild(div);
  });
}

$("btnAttach").addEventListener("click", () => fileInput.click());
fileInput.addEventListener("change", e => {
  addImages(Array.from(e.target.files));
  fileInput.value = "";
});

let dragCount = 0;
const dragOverlay = $("dragOverlay");
window.addEventListener("dragenter", e => {
  e.preventDefault();
  dragCount++;
  if (e.dataTransfer.types.includes("Files")) dragOverlay.classList.add("show");
});
window.addEventListener("dragover", e => e.preventDefault());
window.addEventListener("dragleave", e => {
  dragCount--;
  if (dragCount <= 0) { dragOverlay.classList.remove("show"); dragCount = 0; }
});
window.addEventListener("drop", e => {
  e.preventDefault();
  dragCount = 0;
  dragOverlay.classList.remove("show");
  if (e.dataTransfer.files.length) addImages(Array.from(e.dataTransfer.files));
});

input.addEventListener("paste", e => {
  const items = e.clipboardData?.items || [];
  const files = [];
  for (const item of items) {
    if (item.type.startsWith("image/")) {
      const f = item.getAsFile();
      if (f) files.push(f);
    }
  }
  if (files.length) addImages(files);
});

// ============================================================
// استخراج منابع از groundingMetadata
// ============================================================
function extractSources(data) {
  try {
    const meta = data.candidates?.[0]?.groundingMetadata;
    if (!meta) return [];

    const chunks = meta.groundingChunks || [];
    const sources = [];
    const seen = new Set();

    chunks.forEach(chunk => {
      const web = chunk.web;
      if (web && web.uri && !seen.has(web.uri)) {
        seen.add(web.uri);
        sources.push({
          uri: web.uri,
          title: web.title || "",
        });
      }
    });

    return sources;
  } catch {
    return [];
  }
}

// ============================================================
// ارسال پیام
// ============================================================
async function sendMessage() {
  const text = input.value.trim();
  const images = attachedImages.map(i => i.dataUrl);
  if (!text && !images.length) return;

  const proj = currentProject();
  if (!proj) return;

  addUserMessage(text, images);
  proj.history.push({ role: "user", text, images });
  saveState();

  input.value = "";
  autoResizeInput();
  attachedImages = [];
  renderAttachPreview();

  sendBtn.disabled = true;
  const thinking = addThinkingIndicator();

  try {
    const contents = [];

    // کد فعلی به عنوان context
    if (proj.files.html || proj.files.css || proj.files.js) {
      contents.push({
        role: "user",
        parts: [{ text: `کد فعلی پروژه:\n\nHTML:\n${proj.files.html}\n\nCSS:\n${proj.files.css}\n\nJS:\n${proj.files.js}\n\nحالا درخواست من:` }]
      });
      contents.push({
        role: "model",
        parts: [{ text: "متوجه شدم. کد فعلی رو در نظر می‌گیرم." }]
      });
    }

    // تاریخچه ۱۰ پیام آخر
    proj.history.slice(-10).forEach(m => {
      const parts = [];
      if (m.images && m.images.length) {
        m.images.forEach(dataUrl => {
          const [meta, b64] = dataUrl.split(",");
          const mime = meta.match(/data:(.*?);/)?.[1] || "image/png";
          parts.push({ inlineData: { mimeType: mime, data: b64 } });
        });
      }
      if (m.text) parts.push({ text: m.text });
      if (!parts.length) return;
      contents.push({
        role: m.role === "user" ? "user" : "model",
        parts
      });
    });

    // بدنه درخواست
    const body = {
      systemInstruction: { parts: [{ text: SYSTEM_PROMPT }] },
      contents,
      generationConfig: { temperature: 0.7 }
    };

    // فعال‌سازی جستجوی وب
    if (state.searchMode) {
      body.tools = [{ google_search: {} }];
    }

    // حالت تفکر عمیق (اختیاری - برای مدل‌های 2.5)
    if (state.thinkMode && MODEL.includes("2.5")) {
      body.generationConfig.thinkingConfig = { thinkingBudget: 2048 };
    }

    const url = `${API_BASE}/${MODEL}:generateContent?key=${API_KEY}`;
    const res = await fetch(url, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(body)
    });
    const data = await res.json();
    if (!res.ok) throw new Error(data.error?.message || "خطا در ارتباط");

    const raw = data.candidates?.[0]?.content?.parts?.[0]?.text || "";
    if (!raw) throw new Error("خروجی خالی بود");

    const sources = extractSources(data);
    const result = processResponse(raw, proj);

    proj.history.push({
      role: "bot",
      text: result.chatText,
      sources: sources
    });
    saveState();

    thinking.remove();
    addBotMessage(result.chatText, sources);

    if (result.updatedCode) {
      renderCode();
      toast("کد به‌روز شد", "success");
    }
  } catch (err) {
    thinking.remove();
    addErrorMessage(err.message);
    toast("خطا در ارتباط", "error");
  } finally {
    sendBtn.disabled = false;
    input.focus();
  }
}

function processResponse(raw, proj) {
  if (/<!DOCTYPE html|<html/i.test(raw)) {
    let html = raw;
    const m = html.match(/```(?:html)?\s*([\s\S]*?)```/i);
    if (m) html = m[1];
    const start = html.search(/<!DOCTYPE html|<html/i);
    if (start > 0) html = html.slice(start);
    const end = html.lastIndexOf("</html>");
    if (end !== -1) html = html.slice(0, end + 7);
    html = html.trim();

    proj.files.html = html;
    proj.files.css = "";
    proj.files.js = "";

    return { chatText: "کد ساخته شد و در پیش‌نمایش قابل مشاهده است.", updatedCode: true };
  }

  const cssMatch = raw.match(/```css\s*([\s\S]*?)```/i);
  const jsMatch = raw.match(/```(?:javascript|js)\s*([\s\S]*?)```/i);
  if (cssMatch || jsMatch) {
    if (cssMatch) proj.files.css = cssMatch[1].trim();
    if (jsMatch) proj.files.js = jsMatch[1].trim();
    return { chatText: "کد به‌روز شد.", updatedCode: true };
  }

  return { chatText: raw.trim(), updatedCode: false };
}

// ============================================================
// رویدادها
// ============================================================
$("tabPreview").addEventListener("click", () => {
  $("tabPreview").classList.add("active");
  $("tabCode").classList.remove("active");
  previewFrame.style.display = "block";
  codeEditor.style.display = "none";
});
$("tabCode").addEventListener("click", () => {
  $("tabCode").classList.add("active");
  $("tabPreview").classList.remove("active");
  previewFrame.style.display = "none";
  codeEditor.style.display = "block";
});

codeEditor.addEventListener("input", () => {
  const proj = currentProject();
  if (!proj) return;
  proj.files[state.activeFile] = codeEditor.value;
  saveState();
});

$("btnReload").addEventListener("click", () => {
  const proj = currentProject();
  if (proj) {
    const html = buildFullHTML(proj.files);
    if (html) previewFrame.srcdoc = html;
  }
  toast("رفرش شد", "success");
});

$("btnCopy").addEventListener("click", async () => {
  const proj = currentProject();
  if (!proj) return;
  const code = proj.files[state.activeFile] || proj.files.html;
  if (!code) return toast("کدی نیست", "error");
  try {
    await navigator.clipboard.writeText(code);
    toast("کپی شد", "success");
  } catch {
    const ta = document.createElement("textarea");
    ta.value = code;
    document.body.appendChild(ta);
    ta.select();
    document.execCommand("copy");
    ta.remove();
    toast("کپی شد", "success");
  }
});

$("btnDownload").addEventListener("click", () => {
  const proj = currentProject();
  if (!proj) return;
  const html = buildFullHTML(proj.files);
  if (!html) return toast("اول چیزی بساز", "error");
  const blob = new Blob([html], { type: "text/html" });
  const a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = (proj.name || "app") + ".html";
  a.click();
  URL.revokeObjectURL(a.href);
  toast("دانلود شد", "success");
});

$("btnMenu").addEventListener("click", () => {
  sidebar.classList.toggle("open");
});
$("btnNewProj").addEventListener("click", () => {
  const name = prompt("اسم پروژه:", "پروژه جدید");
  if (name) {
    createProject(name.trim() || "پروژه جدید");
    toast("پروژه ساخته شد", "success");
    sidebar.classList.remove("open");
  }
});
$("btnNewChat").addEventListener("click", () => {
  const name = prompt("اسم پروژه جدید:", "پروژه جدید");
  if (name) {
    createProject(name.trim() || "پروژه جدید");
    toast("پروژه ساخته شد", "success");
  }
});
$("btnClear").addEventListener("click", () => {
  const proj = currentProject();
  if (!proj) return;
  if (!confirm("تاریخچه چت این پروژه پاک بشه؟")) return;
  proj.history = [];
  saveState();
  renderChat();
  toast("حافظه پاک شد", "success");
});

$("btnThink").addEventListener("click", () => {
  state.thinkMode = !state.thinkMode;
  $("btnThink").classList.toggle("active", state.thinkMode);
  saveState();
  toast(state.thinkMode ? "تفکر عمیق فعال شد" : "تفکر عمیق غیرفعال شد", "success");
});

$("btnSearch").addEventListener("click", () => {
  state.searchMode = !state.searchMode;
  $("btnSearch").classList.toggle("active", state.searchMode);
  saveState();
  toast(state.searchMode ? "جستجوی وب فعال شد" : "جستجوی وب غیرفعال شد", "success");
});

sendBtn.addEventListener("click", sendMessage);
input.addEventListener("keydown", e => {
  if (e.key === "Enter" && !e.shiftKey) {
    e.preventDefault();
    sendMessage();
  }
});

function autoResizeInput() {
  input.style.height = "auto";
  input.style.height = Math.min(input.scrollHeight, 120) + "px";
}
input.addEventListener("input", autoResizeInput);

// ============================================================
// شروع
// ============================================================
loadState();
// اعمال وضعیت اولیه دکمه‌ها
$("btnSearch").classList.toggle("active", state.searchMode);
$("btnThink").classList.toggle("active", state.thinkMode);
renderAll();
input.focus();
</script>

</body>
</html>
