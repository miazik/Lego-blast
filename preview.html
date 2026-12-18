<!DOCTYPE html>
<html lang="ru">
  <head>
    <meta charset="UTF-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"
    />
    <title>LEGO BLAST</title>
    <style>
      :root {
        --bg-deep: #050a18;
        --surface: rgba(13, 22, 46, 0.94);
        --surface-hi: rgba(21, 34, 68, 0.96);
        --border: rgba(148, 197, 255, 0.20);
        --border-hi: rgba(125, 211, 252, 0.50);
        --text: #f4f8ff;
        --muted: #93a9d4;
        --accent: #38bdf8;
        --accent-2: #2563eb;
        --gold: #fbbf24;
        --rose: #f43f5e;
        --emerald: #10b981;
      }

      * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
        user-select: none;
        -webkit-user-select: none;
        -webkit-tap-highlight-color: transparent;
      }

      html, body {
        width: 100%;
        height: 100%;
        overflow: hidden;
        background: var(--bg-deep);
        color: var(--text);
        font-family: 'Inter', 'Segoe UI', system-ui, -apple-system, Roboto, sans-serif;
        font-variant-numeric: tabular-nums;
      }

      #stage {
        position: fixed;
        inset: 0;
        width: 100%;
        height: 100%;
        display: block;
        z-index: 1;
        touch-action: none;
      }

      .ui-layer {
        position: fixed;
        inset: 0;
        z-index: 10;
        pointer-events: none;
        opacity: 0;
        transform: scale(0.985);
        transition: opacity 0.24s ease, transform 0.24s cubic-bezier(0.2, 0.9, 0.3, 1);
      }
      .ui-layer.active { opacity: 1; transform: scale(1); }
      .ui-layer.active .interactive { pointer-events: auto; }

      /* ================= КНОПКИ ================= */
      .btn {
        border: 1px solid rgba(255, 255, 255, 0.20);
        border-radius: 13px;
        height: 48px;
        padding: 0 20px;
        font-family: inherit;
        font-size: 14.5px;
        font-weight: 800;
        letter-spacing: 0.35px;
        color: #fff;
        cursor: pointer;
        display: inline-flex;
        align-items: center;
        justify-content: center;
        gap: 10px;
        position: relative;
        overflow: hidden;
        transition: transform 0.12s ease, filter 0.14s ease, border-color 0.14s ease, background 0.14s ease;
      }
      .btn:hover:not(:disabled) { transform: translateY(-2px); filter: brightness(1.08); }
      .btn:active:not(:disabled) { transform: translateY(1px) scale(0.985); }
      .btn:disabled { cursor: not-allowed; opacity: 0.65; }
      .btn svg { width: 18px; height: 18px; flex-shrink: 0; }

      .btn-primary {
        background: linear-gradient(180deg, var(--accent) 0%, var(--accent-2) 100%);
        border-color: var(--border-hi);
        box-shadow: inset 0 1px 1px rgba(255,255,255,0.42), 0 8px 22px rgba(0, 0, 0, 0.42);
      }
      .btn-emerald {
        background: linear-gradient(180deg, #34d399 0%, #047857 100%);
        border-color: rgba(110, 231, 183, 0.55);
        box-shadow: inset 0 1px 1px rgba(255,255,255,0.4), 0 8px 22px rgba(5, 150, 105, 0.38);
      }
      .btn-rose {
        background: linear-gradient(180deg, #fb7185 0%, #be123c 100%);
        border-color: rgba(253, 164, 175, 0.5);
        box-shadow: inset 0 1px 1px rgba(255,255,255,0.38), 0 8px 22px rgba(225, 29, 72, 0.38);
      }
      .btn-glass {
        background: var(--surface);
        border-color: var(--border);
        box-shadow: inset 0 1px 0 rgba(255,255,255,0.12), 0 6px 18px rgba(0,0,0,0.38);
      }
      .btn-glass:hover:not(:disabled) { background: var(--surface-hi); border-color: var(--border-hi); }
      .btn-locked {
        background: rgba(18, 25, 44, 0.9);
        border-color: rgba(255, 255, 255, 0.14);
        color: var(--muted);
      }

      .icon-btn {
        width: 42px; height: 42px; border-radius: 12px;
        border: 1px solid var(--border); background: var(--surface); color: var(--text);
        display: inline-flex; align-items: center; justify-content: center; cursor: pointer;
        box-shadow: inset 0 1px 0 rgba(255,255,255,0.12), 0 6px 16px rgba(0,0,0,0.36);
        transition: transform 0.12s ease, border-color 0.14s ease, background 0.14s ease;
      }
      .icon-btn:hover:not(:disabled) { background: var(--surface-hi); border-color: var(--border-hi); transform: translateY(-2px); }
      .icon-btn:active:not(:disabled) { transform: scale(0.95); }
      .icon-btn:disabled { opacity: 0.35; cursor: not-allowed; }
      .icon-btn svg { width: 19px; height: 19px; }

      /* ================= ГЛАВНОЕ МЕНЮ ================= */
      #ui-menu { display: flex; flex-direction: column; justify-content: space-between; padding: 20px 32px 26px; }
      .menu-topbar { width: 100%; max-width: 1240px; margin: 0 auto; display: flex; align-items: center; justify-content: space-between; gap: 14px; }
      .profile-pills { display: flex; align-items: center; gap: 10px; }

      .hud-chip {
        height: 40px; padding: 0 15px; border-radius: 11px;
        background: var(--surface); border: 1px solid var(--border);
        display: inline-flex; align-items: center; gap: 8px;
        font-size: 13.5px; font-weight: 800; color: var(--text);
        box-shadow: inset 0 1px 0 rgba(255,255,255,0.1), 0 6px 16px rgba(0,0,0,0.34);
      }
      .hud-chip svg { width: 16px; height: 16px; }
      .hud-chip.gold { color: #fde68a; border-color: rgba(251, 191, 36, 0.36); }
      .hud-chip.accent { color: var(--accent); border-color: var(--border-hi); }

      .topbar-actions { display: flex; align-items: center; gap: 10px; }
      .nav-btn {
        height: 40px; padding: 0 15px; border-radius: 11px;
        border: 1px solid var(--border); background: var(--surface); color: var(--text);
        font-family: inherit; font-size: 13px; font-weight: 700;
        display: inline-flex; align-items: center; gap: 8px; cursor: pointer;
        box-shadow: inset 0 1px 0 rgba(255,255,255,0.1), 0 6px 16px rgba(0,0,0,0.34);
        transition: transform 0.12s ease, border-color 0.14s ease, background 0.14s ease;
      }
      .nav-btn:hover { background: var(--surface-hi); border-color: var(--border-hi); transform: translateY(-2px); }
      .nav-btn:active { transform: scale(0.97); }
      .nav-btn svg { width: 16px; height: 16px; color: var(--accent); }
      .nav-btn.ach-btn svg { color: var(--gold); }
      .nav-btn.music-on { border-color: rgba(52, 211, 153, 0.55); color: #a7f3d0; }
      .nav-btn.music-on svg { color: #34d399; }
      .nav-count {
        padding: 2px 8px; border-radius: 6px;
        background: rgba(251, 191, 36, 0.16); border: 1px solid rgba(251, 191, 36, 0.38);
        color: #fde68a; font-size: 11.5px; font-weight: 800;
      }

      .menu-center { width: 100%; max-width: 1180px; margin: auto; display: flex; flex-direction: column; align-items: center; gap: 26px; }
      .hero-brand { display: flex; flex-direction: column; align-items: center; }
      #logo-canvas { width: 204px; height: 92px; margin-bottom: 2px; animation: crestFloat 3.6s ease-in-out infinite; }
      @keyframes crestFloat { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-6px); } }

      .game-title {
        font-size: clamp(50px, 6.2vw, 78px); font-weight: 900; letter-spacing: 7px; line-height: 0.96; text-transform: uppercase;
        background: linear-gradient(180deg, #ffffff 10%, var(--accent) 68%, var(--accent-2) 100%);
        -webkit-background-clip: text; -webkit-text-fill-color: transparent;
        filter: drop-shadow(0 5px 0 rgba(6, 12, 32, 0.95));
      }
      .title-accent-line { width: 240px; height: 2px; margin-top: 12px; background: linear-gradient(90deg, transparent, var(--accent), #ffffff, var(--accent), transparent); border-radius: 99px; }

      .portal-grid { width: 100%; display: grid; grid-template-columns: repeat(4, 1fr); gap: 18px; }
      .portal-card {
        position: relative; border-radius: 22px; padding: 12px;
        background: var(--surface); border: 1px solid var(--border); cursor: pointer;
        display: flex; flex-direction: column; gap: 12px; text-align: left; color: #fff; overflow: hidden;
        box-shadow: 0 22px 48px rgba(0, 0, 0, 0.56), inset 0 1px 0 rgba(255, 255, 255, 0.14);
        transition: transform 0.2s cubic-bezier(0.2, 0.9, 0.3, 1), border-color 0.2s ease, background 0.2s ease;
      }
      .portal-card:hover { transform: translateY(-8px) scale(1.016); background: var(--surface-hi); }
      .portal-card.p-campaign:hover { border-color: rgba(56, 189, 248, 0.78); }
      .portal-card.p-endless:hover  { border-color: rgba(244, 114, 182, 0.78); }
      .portal-card.p-blitz:hover    { border-color: rgba(251, 191, 36, 0.80); }
      .portal-card.p-bombs:hover    { border-color: rgba(251, 113, 133, 0.80); }
      .portal-card:active { transform: translateY(-2px) scale(0.99); }

      .portal-art-wrap { width: 100%; aspect-ratio: 16 / 10.5; border-radius: 14px; position: relative; overflow: hidden; border: 1px solid rgba(255, 255, 255, 0.14); }
      .p-campaign .portal-art-wrap { background: radial-gradient(circle at 50% 42%, #153c80 0%, #091736 65%, #050b1c 100%); }
      .p-endless  .portal-art-wrap { background: radial-gradient(circle at 50% 42%, #6d1952 0%, #2c0b29 65%, #120514 100%); }
      .p-blitz    .portal-art-wrap { background: radial-gradient(circle at 50% 42%, #784208 0%, #2e1805 65%, #140a03 100%); }
      .p-bombs    .portal-art-wrap { background: radial-gradient(circle at 50% 42%, #7a1420 0%, #2d080f 65%, #140407 100%); }
      .portal-art-canvas { width: 100%; height: 100%; display: block; }

      .portal-footer { padding: 2px 6px 6px; display: flex; flex-direction: column; gap: 10px; }
      .portal-head-row { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
      .portal-name { font-size: 20px; font-weight: 900; letter-spacing: 0.3px; }
      .portal-go {
        width: 28px; height: 28px; border-radius: 8px;
        background: rgba(255, 255, 255, 0.08); border: 1px solid rgba(255, 255, 255, 0.14);
        display: flex; align-items: center; justify-content: center;
        transition: transform 0.16s ease, background 0.16s ease;
      }
      .portal-card:hover .portal-go { transform: translateX(3px); background: rgba(255, 255, 255, 0.2); }
      .portal-go svg { width: 14px; height: 14px; }
      .portal-stat-bar {
        display: flex; align-items: center; justify-content: space-between;
        padding: 7px 11px; border-radius: 10px;
        background: rgba(0, 0, 0, 0.34); border: 1px solid rgba(255, 255, 255, 0.08);
        font-size: 12.5px; font-weight: 800; color: var(--muted);
      }
      .portal-stat-bar strong { color: #fff; font-size: 13.5px; }
      .portal-accent { position: absolute; left: 16px; right: 16px; bottom: 0; height: 3px; border-radius: 3px 3px 0 0; opacity: 0.72; transition: opacity 0.2s ease, height 0.2s ease; }
      .portal-card:hover .portal-accent { opacity: 1; height: 4px; }
      .p-campaign .portal-accent { background: linear-gradient(90deg, transparent, #38bdf8, transparent); }
      .p-endless  .portal-accent { background: linear-gradient(90deg, transparent, #f472b6, transparent); }
      .p-blitz    .portal-accent { background: linear-gradient(90deg, transparent, #fbbf24, transparent); }
      .p-bombs    .portal-accent { background: linear-gradient(90deg, transparent, #fb7185, transparent); }

      .menu-bottom-hints { width: 100%; max-width: 1240px; margin: 0 auto; display: flex; align-items: center; justify-content: center; gap: 22px; font-size: 12px; font-weight: 600; color: var(--muted); }
      .kbd { display: inline-block; padding: 2px 7px; border-radius: 6px; background: rgba(255, 255, 255, 0.08); border: 1px solid rgba(255, 255, 255, 0.16); color: #fff; font-size: 11px; font-weight: 800; margin-right: 5px; }

      /* ================= КАРТА КАМПАНИИ (50 УРОВНЕЙ + СТРЕЛКИ ГЛАВ) ================= */
      #ui-levels, #ui-achievements { display: flex; align-items: center; justify-content: center; padding: 20px 26px; }
      .campaign-shell {
        width: 100%; max-width: 1200px; height: min(770px, 91vh);
        background: var(--surface); border: 1px solid var(--border); border-radius: 26px; padding: 22px 26px;
        box-shadow: 0 32px 84px rgba(0, 0, 0, 0.72), inset 0 1px 0 rgba(255, 255, 255, 0.14);
        display: flex; flex-direction: column; gap: 14px;
      }
      .win-head { display: flex; align-items: center; justify-content: space-between; gap: 14px; flex-wrap: wrap; }
      .win-head-left { display: flex; align-items: center; gap: 14px; }
      .win-head h2 { font-size: 24px; font-weight: 900; letter-spacing: 1px; text-transform: uppercase; }

      .chapter-nav { display: flex; align-items: center; gap: 8px; }
      .chapter-tabs { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
      .ch-tab {
        height: 36px; padding: 0 12px; border-radius: 10px;
        border: 1px solid var(--border); background: rgba(7, 12, 28, 0.75);
        color: var(--muted); font-family: inherit; font-size: 12.5px; font-weight: 800;
        cursor: pointer; transition: all 0.14s ease;
      }
      .ch-tab:hover { color: #fff; border-color: var(--border-hi); }
      .ch-tab.active {
        background: linear-gradient(180deg, var(--accent) 0%, var(--accent-2) 100%);
        color: #fff; border-color: var(--border-hi); box-shadow: 0 4px 14px rgba(0,0,0,0.35);
      }
      .ch-arrow-btn {
        width: 36px; height: 36px; border-radius: 10px;
        border: 1px solid var(--border); background: rgba(12, 22, 48, 0.88);
        color: #fff; display: inline-flex; align-items: center; justify-content: center;
        cursor: pointer; transition: transform 0.12s ease, border-color 0.14s ease, background 0.14s ease;
      }
      .ch-arrow-btn:hover:not(:disabled) { background: var(--surface-hi); border-color: var(--accent); transform: translateY(-1px); }
      .ch-arrow-btn:active:not(:disabled) { transform: scale(0.95); }
      .ch-arrow-btn:disabled { opacity: 0.32; cursor: not-allowed; }
      .ch-arrow-btn svg { width: 16px; height: 16px; }

      .campaign-body { flex: 1; min-height: 0; display: grid; grid-template-columns: 1.52fr 0.92fr; gap: 20px; }
      .map-viewport {
        position: relative; border-radius: 20px;
        background:
          radial-gradient(ellipse 65% 40% at 25% 18%, rgba(56, 189, 248, 0.16), transparent 70%),
          radial-gradient(ellipse 60% 40% at 75% 50%, rgba(103, 232, 249, 0.14), transparent 70%),
          radial-gradient(ellipse 65% 42% at 45% 88%, rgba(244, 63, 94, 0.16), transparent 70%),
          rgba(5, 9, 22, 0.88);
        border: 1px solid var(--border); overflow: hidden;
      }
      .map-chapter-banner {
        position: absolute; left: 18px; top: 14px; z-index: 4;
        font-size: 11.5px; font-weight: 900; letter-spacing: 1.8px; text-transform: uppercase;
        color: var(--accent); pointer-events: none;
      }
      .map-svg { position: absolute; inset: 0; width: 100%; height: 100%; pointer-events: none; }
      .map-nodes { position: absolute; inset: 0; }

      /* Индикатор «ухода на следующую главу» в конце маршрута */
      .next-chapter-gate {
        position: absolute; right: 2.5%; top: 76%; transform: translateY(-50%);
        z-index: 5; display: inline-flex; align-items: center; gap: 6px;
        padding: 7px 12px; border-radius: 12px;
        background: linear-gradient(135deg, rgba(56, 189, 248, 0.22), rgba(37, 99, 235, 0.28));
        border: 1px solid var(--accent); color: #e0f7ff;
        font-family: inherit; font-size: 11.5px; font-weight: 900; letter-spacing: 0.5px;
        cursor: pointer; box-shadow: 0 0 18px rgba(56, 189, 248, 0.35);
        transition: transform 0.15s ease, filter 0.15s ease;
      }
      .next-chapter-gate:hover { transform: translateY(-50%) translateX(3px); filter: brightness(1.12); }
      .next-chapter-gate svg { width: 14px; height: 14px; }

      .map-node {
        position: absolute; transform: translate(-50%, -50%); width: 60px; height: 60px;
        background: none; border: none; cursor: pointer;
        display: flex; flex-direction: column; align-items: center; justify-content: center;
        color: #fff; z-index: 3; transition: transform 0.16s cubic-bezier(0.2, 1.2, 0.3, 1);
      }
      .map-node:hover { transform: translate(-50%, -50%) scale(1.15); z-index: 6; }
      .map-node.selected { transform: translate(-50%, -50%) scale(1.18); z-index: 7; }
      .map-node.locked { opacity: 0.62; }
      .map-node.locked:hover, .map-node.locked.selected { opacity: 0.94; }

      .node-gem {
        width: 48px; height: 48px; border-radius: 14px; transform: rotate(45deg);
        display: flex; align-items: center; justify-content: center;
        border: 2px solid rgba(165, 210, 255, 0.35); background: linear-gradient(145deg, #1a2d5e, #0c1633);
        box-shadow: 0 8px 18px rgba(0, 0, 0, 0.6), inset 0 1px 1px rgba(255,255,255,0.26);
      }
      .map-node.locked .node-gem { background: linear-gradient(145deg, #141d36, #0a1022); border-style: dashed; }
      .map-node.completed .node-gem { background: linear-gradient(145deg, #1b4d68, #0c2740); border-color: rgba(52, 211, 153, 0.85); }
      .map-node.current .node-gem { background: linear-gradient(145deg, var(--accent), var(--accent-2)); border-color: #fff; box-shadow: 0 0 22px var(--accent), 0 8px 18px rgba(0,0,0,0.65); }
      .map-node.selected .node-gem { border-color: #fde047; border-style: solid; box-shadow: 0 0 24px rgba(251, 191, 36, 0.65), 0 8px 18px rgba(0,0,0,0.65); }

      .node-num { transform: rotate(-45deg); font-size: 14.5px; font-weight: 900; display: flex; align-items: center; justify-content: center; gap: 2px; }
      .node-num svg { width: 12px; height: 12px; opacity: 0.85; }
      .node-stars { position: absolute; bottom: -15px; display: flex; gap: 2px; background: rgba(6, 11, 24, 0.9); padding: 2px 6px; border-radius: 99px; border: 1px solid rgba(255,255,255,0.12); }
      .node-stars svg { width: 10px; height: 10px; color: var(--gold); }
      .node-stars .off { color: rgba(255,255,255,0.18); }

      .inspector-card { border-radius: 20px; background: rgba(8, 13, 30, 0.72); border: 1px solid var(--border); padding: 20px 22px; display: flex; flex-direction: column; justify-content: space-between; gap: 14px; }
      .insp-head { display: flex; align-items: flex-start; justify-content: space-between; gap: 10px; }
      .insp-chapter { font-size: 11px; font-weight: 800; text-transform: uppercase; letter-spacing: 1.5px; color: var(--accent); margin-bottom: 4px; }
      .insp-title { font-size: 23px; font-weight: 900; line-height: 1.1; }
      .insp-stars { display: flex; align-items: center; gap: 4px; padding: 6px 10px; border-radius: 10px; background: rgba(0,0,0,0.34); border: 1px solid rgba(255,255,255,0.1); font-size: 11.5px; font-weight: 800; color: var(--muted); }
      .insp-stars svg { width: 16px; height: 16px; color: var(--gold); }
      .insp-stars .off { color: rgba(255,255,255,0.16); }

      .insp-preview-wrap { flex: 1; min-height: 170px; border-radius: 16px; background: rgba(4, 8, 20, 0.85); border: 1px solid var(--border); display: flex; align-items: center; justify-content: center; padding: 12px; position: relative; }
      .insp-lock-tag {
        position: absolute; top: 10px; right: 10px; padding: 4px 10px; border-radius: 8px;
        background: rgba(15, 23, 42, 0.92); border: 1px solid rgba(251, 191, 36, 0.45);
        color: #fde68a; font-size: 11px; font-weight: 800; letter-spacing: 0.6px; text-transform: uppercase;
        display: none; align-items: center; gap: 5px;
      }
      .insp-lock-tag.show { display: inline-flex; }
      .insp-lock-tag svg { width: 13px; height: 13px; }
      #inspector-canvas { width: min(220px, 100%); aspect-ratio: 1 / 1; display: block; }

      .insp-goals { display: flex; flex-direction: column; gap: 7px; }
      .insp-goal-row { display: flex; align-items: center; justify-content: space-between; padding: 8px 12px; border-radius: 11px; background: rgba(255, 255, 255, 0.045); border: 1px solid rgba(255, 255, 255, 0.08); font-size: 13.5px; font-weight: 800; }
      .insp-goal-left { display: inline-flex; align-items: center; gap: 9px; }
      .insp-goal-left svg { width: 17px; height: 17px; }

      /* ================= ДОСТИЖЕНИЯ ================= */
      .ach-grid { flex: 1; min-height: 0; display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; overflow-y: auto; padding: 4px; }
      .ach-grid::-webkit-scrollbar { width: 6px; }
      .ach-grid::-webkit-scrollbar-thumb { background: rgba(255,255,255,0.18); border-radius: 99px; }
      .ach-card { background: rgba(8, 14, 32, 0.78); border: 1px solid var(--border); border-radius: 16px; padding: 15px; display: flex; align-items: center; gap: 14px; }
      .ach-card.unlocked { background: linear-gradient(145deg, rgba(251, 191, 36, 0.14), rgba(14, 24, 52, 0.92)); border-color: rgba(251, 191, 36, 0.45); }
      .ach-card.locked { opacity: 0.54; }
      .ach-badge { width: 48px; height: 48px; border-radius: 13px; background: rgba(6, 10, 24, 0.8); border: 1px solid rgba(255,255,255,0.14); display: flex; align-items: center; justify-content: center; flex-shrink: 0; color: var(--accent); }
      .ach-card.unlocked .ach-badge { background: rgba(251, 191, 36, 0.22); border-color: rgba(251, 191, 36, 0.55); color: var(--gold); }
      .ach-badge svg { width: 22px; height: 22px; }
      .ach-info { flex: 1; min-width: 0; }
      .ach-title { font-size: 14.5px; font-weight: 800; margin-bottom: 3px; }
      .ach-desc { font-size: 12px; color: var(--muted); margin-bottom: 7px; }
      .ach-bar { height: 5px; border-radius: 99px; background: rgba(255,255,255,0.1); overflow: hidden; }
      .ach-bar-fill { height: 100%; background: linear-gradient(90deg, var(--accent), var(--gold)); border-radius: 99px; }

      /* ================= STEAM-ТОСТ ================= */
      #ach-toast {
        position: fixed; right: 24px; bottom: 24px; z-index: 60; width: 330px;
        background: var(--surface); border: 1px solid rgba(251, 191, 36, 0.65);
        border-radius: 16px; padding: 14px 16px; display: flex; align-items: center; gap: 14px;
        box-shadow: 0 20px 50px rgba(0, 0, 0, 0.72); transform: translateX(130%); opacity: 0;
        transition: transform 0.36s cubic-bezier(0.2, 1.15, 0.3, 1), opacity 0.28s ease; pointer-events: none;
      }
      #ach-toast.show { transform: translateX(0); opacity: 1; }
      .toast-ico { width: 44px; height: 44px; border-radius: 12px; background: rgba(251, 191, 36, 0.2); border: 1px solid rgba(251, 191, 36, 0.55); display: flex; align-items: center; justify-content: center; color: var(--gold); flex-shrink: 0; }
      .toast-ico svg { width: 22px; height: 22px; }
      .toast-kicker { font-size: 10px; font-weight: 900; text-transform: uppercase; letter-spacing: 1.4px; color: var(--gold); margin-bottom: 2px; }
      .toast-name { font-size: 14.5px; font-weight: 800; color: #fff; }
      .toast-sub { font-size: 12px; color: var(--muted); }

      /* ================= ИГРОВОЙ HUD ================= */
      #ui-game { display: flex; flex-direction: column; justify-content: space-between; padding: 16px 24px; }
      .hud-top { width: 100%; max-width: 1200px; margin: 0 auto; display: grid; grid-template-columns: 1fr auto 1fr; align-items: center; gap: 14px; }
      .hud-left { display: flex; align-items: center; gap: 10px; }
      .hud-right { display: flex; align-items: center; justify-content: flex-end; gap: 10px; }
      .mode-pill { padding: 9px 15px; border-radius: 12px; background: var(--surface); border: 1px solid var(--border); font-size: 13.5px; font-weight: 800; display: inline-flex; align-items: center; gap: 8px; box-shadow: 0 6px 18px rgba(0, 0, 0, 0.34); }
      .mode-pill svg { width: 16px; height: 16px; color: var(--accent); }
      .hud-center { display: flex; align-items: center; gap: 18px; padding: 8px 24px; border-radius: 16px; background: var(--surface); border: 1px solid var(--border); box-shadow: 0 10px 26px rgba(0, 0, 0, 0.42); }
      .score-pair { display: flex; align-items: baseline; gap: 8px; }
      .score-lbl { font-size: 11px; font-weight: 800; text-transform: uppercase; letter-spacing: 1.2px; color: var(--muted); }
      .score-num { font-size: 32px; font-weight: 900; line-height: 1; transition: transform 0.13s ease, color 0.13s ease; }
      .score-num.bump { transform: scale(1.14); color: var(--accent); }
      .hud-divider { width: 1px; height: 24px; background: rgba(255, 255, 255, 0.14); }
      .hud-extra { display: inline-flex; align-items: center; gap: 6px; font-size: 16px; font-weight: 900; color: var(--gold); }
      .hud-extra.urgent { color: #fb7185; animation: pulseUrgent 0.6s ease-in-out infinite; }
      @keyframes pulseUrgent { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.1); } }
      .hud-extra svg { width: 17px; height: 17px; }

      .hud-side { position: fixed; left: 28px; top: 50%; transform: translateY(-50%); width: 244px; display: flex; flex-direction: column; gap: 14px; pointer-events: none; }
      .hud-card { background: var(--surface); border: 1px solid var(--border); border-radius: 18px; padding: 16px; box-shadow: 0 14px 34px rgba(0, 0, 0, 0.42); }
      .hud-card-head { font-size: 11px; font-weight: 800; text-transform: uppercase; letter-spacing: 1.2px; color: var(--muted); margin-bottom: 10px; display: flex; justify-content: space-between; }
      .goal-list { display: flex; flex-direction: column; gap: 8px; }
      .goal-item { display: flex; align-items: center; justify-content: space-between; padding: 8px 10px; border-radius: 10px; background: rgba(255, 255, 255, 0.05); font-size: 13.5px; font-weight: 800; transition: transform 0.15s ease, background 0.2s ease; }
      .goal-item.pulse { transform: scale(1.07); background: rgba(56, 189, 248, 0.26); }
      .goal-item.done { color: #6ee7b7; background: rgba(16, 185, 129, 0.16); }
      .goal-left { display: inline-flex; align-items: center; gap: 8px; }
      .goal-left svg { width: 16px; height: 16px; }
      .event-tag {
        margin-top: 8px; padding: 6px 10px; border-radius: 10px;
        background: rgba(251, 191, 36, 0.14); border: 1px solid rgba(251, 191, 36, 0.34);
        color: #fde68a; font-size: 11.5px; font-weight: 800; line-height: 1.35;
      }
      .prog-bar { margin-top: 10px; height: 6px; border-radius: 99px; background: rgba(255, 255, 255, 0.09); overflow: hidden; }
      .prog-fill { height: 100%; width: 0%; border-radius: 99px; background: linear-gradient(90deg, var(--accent), #34d399); transition: width 0.35s cubic-bezier(0.2, 0.8, 0.2, 1); }
      .combo-head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px; }
      .combo-val { font-size: 24px; font-weight: 900; color: var(--muted); transition: transform 0.18s ease, color 0.18s ease; }
      .combo-val.hot { color: var(--gold); transform: scale(1.1); }
      .combo-pips { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; }
      .combo-pip { height: 6px; border-radius: 99px; background: rgba(255, 255, 255, 0.09); transition: background 0.2s ease; }
      .combo-pip.lit { background: linear-gradient(90deg, #fbbf24, #f43f5e); }

      /* ================= МОДАЛЬНЫЕ ОКНА ================= */
      .modal-backdrop { position: fixed; inset: 0; z-index: 45; background: rgba(4, 7, 18, 0.82); display: none; align-items: center; justify-content: center; padding: 20px; }
      .modal-backdrop.open { display: flex; }
      .modal-card {
        width: 100%; max-width: 410px; background: var(--surface); border: 1px solid var(--border-hi);
        border-radius: 24px; padding: 28px 26px; text-align: center;
        box-shadow: 0 32px 84px rgba(0, 0, 0, 0.8), inset 0 1px 0 rgba(255,255,255,0.16);
        animation: modalIn 0.2s cubic-bezier(0.2, 1.15, 0.35, 1);
      }
      @keyframes modalIn { from { opacity: 0; transform: scale(0.92) translateY(10px); } to { opacity: 1; transform: scale(1) translateY(0); } }
      .modal-badge { width: 64px; height: 64px; border-radius: 18px; margin: 0 auto 14px; display: flex; align-items: center; justify-content: center; background: rgba(56, 189, 248, 0.14); border: 1px solid var(--border-hi); color: var(--accent); }
      .modal-badge.gold { background: rgba(251, 191, 36, 0.14); border-color: rgba(251, 191, 36, 0.45); color: var(--gold); }
      .modal-badge.rose { background: rgba(244, 63, 94, 0.16); border-color: rgba(251, 113, 133, 0.55); color: #fb7185; }
      .modal-badge svg { width: 38px; height: 38px; }
      .modal-title { font-size: 26px; font-weight: 900; margin-bottom: 8px; }
      .modal-desc { font-size: 14.5px; color: var(--muted); line-height: 1.5; margin-bottom: 18px; }
      .modal-stats { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 20px; }
      .modal-stat { background: rgba(0, 0, 0, 0.32); border: 1px solid var(--border); border-radius: 13px; padding: 12px; }
      .modal-stat small { display: block; font-size: 11px; font-weight: 700; text-transform: uppercase; color: var(--muted); margin-bottom: 3px; }
      .modal-stat strong { font-size: 22px; font-weight: 900; }
      .modal-actions { display: flex; flex-direction: column; gap: 10px; }
      .modal-actions .btn { width: 100%; }
      .rules-list { text-align: left; display: flex; flex-direction: column; gap: 10px; font-size: 14px; color: var(--muted); line-height: 1.55; margin-bottom: 22px; }
      .rules-list b { color: #fff; }

      @media (max-width: 1080px) {
        .portal-grid { grid-template-columns: repeat(2, 1fr); max-width: 660px; }
        .portal-art-wrap { aspect-ratio: 16 / 8.5; }
        .campaign-body { grid-template-columns: 1fr; }
        .inspector-card { flex-direction: row; align-items: center; flex-wrap: wrap; }
        .insp-preview-wrap { min-height: 130px; max-width: 150px; }
        .hud-side { position: static; transform: none; width: 100%; max-width: 520px; margin: 8px auto 0; flex-direction: row; gap: 10px; }
        .hud-card { flex: 1; padding: 10px 12px; }
        .ach-grid { grid-template-columns: repeat(2, 1fr); }
      }
      @media (max-width: 680px) {
        #ui-menu { padding: 14px; }
        .menu-topbar { flex-wrap: wrap; justify-content: center; }
        .menu-bottom-hints, .mode-pill { display: none; }
        .ach-grid { grid-template-columns: 1fr; }
      }
    </style>
  </head>
  <body>
    <canvas id="stage"></canvas>

    <!-- ================= ГЛАВНОЕ МЕНЮ ================= -->
    <section class="ui-layer active" id="ui-menu">
      <header class="menu-topbar interactive">
        <div class="profile-pills">
          <div class="hud-chip gold" id="top-stars-pill"></div>
          <div class="hud-chip accent" id="top-best-pill"></div>
        </div>

        <div class="topbar-actions">
          <button class="nav-btn ach-btn" id="btn-achievements">
            <span id="ico-nav-ach"></span>
            <span>Достижения</span>
            <span class="nav-count" id="menu-ach-count">0/25</span>
          </button>
          <button class="nav-btn" id="btn-rules">
            <span id="ico-nav-rules"></span>
            <span>Правила</span>
          </button>
          <button class="nav-btn" id="btn-music-menu">
            <span id="ico-nav-music"></span>
            <span id="label-music-menu">Музыка: Выкл</span>
          </button>
          <button class="nav-btn" id="btn-sound-menu">
            <span id="ico-nav-sound"></span>
            <span id="label-sound-menu">Звук</span>
          </button>
        </div>
      </header>

      <div class="menu-center interactive">
        <div class="hero-brand">
          <canvas id="logo-canvas" width="408" height="184"></canvas>
          <h1 class="game-title">LEGO BLAST</h1>
          <div class="title-accent-line"></div>
        </div>

        <div class="portal-grid">
          <button class="portal-card p-campaign" id="btn-mode-campaign">
            <div class="portal-art-wrap">
              <canvas
                class="portal-art-canvas"
                id="art-campaign"
                width="320"
                height="210"
              ></canvas>
            </div>
            <div class="portal-footer">
              <div class="portal-head-row">
                <span class="portal-name">Кампания</span
                ><span class="portal-go" id="arr-1"></span>
              </div>
              <div class="portal-stat-bar">
                <span>Прогресс</span
                ><strong id="meta-campaign">Ур. 1 • 0/50</strong>
              </div>
            </div>
            <div class="portal-accent"></div>
          </button>

          <button class="portal-card p-endless" id="btn-mode-endless">
            <div class="portal-art-wrap">
              <canvas
                class="portal-art-canvas"
                id="art-endless"
                width="320"
                height="210"
              ></canvas>
            </div>
            <div class="portal-footer">
              <div class="portal-head-row">
                <span class="portal-name">Бесконечный</span
                ><span class="portal-go" id="arr-2"></span>
              </div>
              <div class="portal-stat-bar">
                <span>Рекорд</span><strong id="meta-endless">0</strong>
              </div>
            </div>
            <div class="portal-accent"></div>
          </button>

          <button class="portal-card p-blitz" id="btn-mode-blitz">
            <div class="portal-art-wrap">
              <canvas
                class="portal-art-canvas"
                id="art-blitz"
                width="320"
                height="210"
              ></canvas>
            </div>
            <div class="portal-footer">
              <div class="portal-head-row">
                <span class="portal-name">Блиц 90с</span
                ><span class="portal-go" id="arr-3"></span>
              </div>
              <div class="portal-stat-bar">
                <span>Рекорд</span><strong id="meta-blitz">0</strong>
              </div>
            </div>
            <div class="portal-accent"></div>
          </button>

          <button class="portal-card p-bombs" id="btn-mode-bombs">
            <div class="portal-art-wrap">
              <canvas
                class="portal-art-canvas"
                id="art-bombs"
                width="320"
                height="210"
              ></canvas>
            </div>
            <div class="portal-footer">
              <div class="portal-head-row">
                <span class="portal-name">Бомбы</span
                ><span class="portal-go" id="arr-4"></span>
              </div>
              <div class="portal-stat-bar">
                <span>Рекорд</span><strong id="meta-bombs">0</strong>
              </div>
            </div>
            <div class="portal-accent"></div>
          </button>
        </div>
      </div>

      <footer class="menu-bottom-hints">
        <span><span class="kbd">ЛКМ</span> Перетащить</span>
        <span><span class="kbd">Esc</span> Пауза</span>
        <span><span class="kbd">R</span> Рестарт</span>
        <span><span class="kbd">M</span> Звук</span>
        <span><span class="kbd">B</span> Музыка</span>
      </footer>
    </section>

    <!-- ================= КАРТА КАМПАНИИ (50 УРОВНЕЙ + СТРЕЛКИ ГЛАВ) ================= -->
    <section class="ui-layer" id="ui-levels">
      <div class="campaign-shell interactive">
        <div class="win-head">
          <div class="win-head-left">
            <button
              class="icon-btn"
              id="btn-levels-back"
              title="В меню"
            ></button>
            <h2>Карта кампании</h2>
          </div>

          <div class="chapter-nav">
            <button
              class="ch-arrow-btn"
              id="btn-ch-prev"
              title="Предыдущая глава"
            ></button>
            <div class="chapter-tabs" id="chapter-tabs">
              <button class="ch-tab active" data-ch="1">1–10</button>
              <button class="ch-tab" data-ch="2">11–20</button>
              <button class="ch-tab" data-ch="3">21–30</button>
              <button class="ch-tab" data-ch="4">31–40</button>
              <button class="ch-tab" data-ch="5">41–50</button>
            </div>
            <button
              class="ch-arrow-btn"
              id="btn-ch-next"
              title="Следующая глава"
            ></button>
          </div>

          <div class="hud-chip gold" id="levels-star-badge"></div>
        </div>

        <div class="campaign-body">
          <div class="map-viewport">
            <div class="map-chapter-banner" id="map-chapter-banner">
              Глава I • Сапфировый пик
            </div>
            <svg
              class="map-svg"
              id="map-svg"
              viewBox="0 0 1000 600"
              preserveAspectRatio="none"
            ></svg>
            <div class="map-nodes" id="map-nodes"></div>
            <button
              class="next-chapter-gate"
              id="btn-map-next-gate"
              title="Перейти к следующей главе"
            >
              <span id="label-next-gate">Глава II →</span>
            </button>
          </div>

          <div class="inspector-card">
            <div class="insp-head">
              <div>
                <div class="insp-chapter" id="insp-chapter">
                  Глава I • Уровень 1
                </div>
                <div class="insp-title" id="insp-title">Тройной алмаз</div>
              </div>
              <div class="insp-stars" id="insp-stars"></div>
            </div>

            <div class="insp-preview-wrap">
              <div class="insp-lock-tag" id="insp-lock-tag"></div>
              <canvas id="inspector-canvas" width="420" height="420"></canvas>
            </div>

            <div class="insp-goals" id="insp-goals"></div>

            <button
              class="btn btn-primary"
              id="btn-start-selected"
              style="width:100%; height:52px; font-size:15.5px"
            >
              <span id="ico-insp-play"></span>
              <span id="label-insp-play">Играть</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ================= ДОСТИЖЕНИЯ ================= -->
    <section class="ui-layer" id="ui-achievements">
      <div class="campaign-shell interactive">
        <div class="win-head">
          <div class="win-head-left">
            <button class="icon-btn" id="btn-ach-back" title="В меню"></button>
            <h2>Достижения</h2>
          </div>
          <div class="hud-chip gold" id="ach-total-badge"></div>
        </div>
        <div class="ach-grid" id="ach-grid"></div>
      </div>
    </section>

    <!-- ================= ИГРОВОЙ HUD ================= -->
    <section class="ui-layer" id="ui-game">
      <div>
        <header class="hud-top">
          <div class="hud-left">
            <button
              class="icon-btn interactive"
              id="btn-pause"
              title="Пауза (Esc)"
            ></button>
            <div class="mode-pill" id="hud-mode-pill"></div>
          </div>

          <div class="hud-center">
            <div class="score-pair">
              <span class="score-lbl">Счёт</span>
              <span class="score-num" id="hud-score">0</span>
            </div>
            <div class="hud-divider" id="hud-div"></div>
            <div class="hud-extra" id="hud-extra"></div>
          </div>

          <div class="hud-right">
            <button
              class="icon-btn interactive"
              id="btn-restart"
              title="Заново (R)"
            ></button>
            <button
              class="icon-btn interactive"
              id="btn-music-game"
              title="Музыка (B)"
            ></button>
            <button
              class="icon-btn interactive"
              id="btn-sound-game"
              title="Звук (M)"
            ></button>
          </div>
        </header>

        <aside class="hud-side">
          <div class="hud-card" id="hud-goals-card">
            <div class="hud-card-head">
              <span id="goals-title">Цель</span>
              <span id="goals-pct"></span>
            </div>
            <div class="goal-list" id="hud-goals"></div>
            <div
              class="event-tag"
              id="hud-event-tag"
              style="display:none"
            ></div>
            <div class="prog-bar" id="goals-bar-wrap">
              <div class="prog-fill" id="goals-bar-fill"></div>
            </div>
          </div>

          <div class="hud-card">
            <div class="combo-head">
              <span class="hud-card-head" style="margin:0">Комбо</span>
              <span class="combo-val" id="hud-combo">×1</span>
            </div>
            <div class="combo-pips" id="combo-pips">
              <div class="combo-pip"></div>
              <div class="combo-pip"></div>
              <div class="combo-pip"></div>
            </div>
          </div>
        </aside>
      </div>
    </section>

    <!-- ================= STEAM-ТОСТ ================= -->
    <div id="ach-toast">
      <div class="toast-ico" id="toast-ico"></div>
      <div>
        <div class="toast-kicker">Достижение открыто</div>
        <div class="toast-name" id="toast-name">Название</div>
        <div class="toast-sub" id="toast-sub">Описание</div>
      </div>
    </div>

    <!-- ================= МОДАЛЬНОЕ ОКНО ================= -->
    <div class="modal-backdrop" id="modal-overlay">
      <div class="modal-card">
        <div class="modal-badge" id="modal-badge"></div>
        <div class="modal-title" id="modal-title">Заголовок</div>
        <div class="modal-desc" id="modal-desc">Описание</div>
        <div class="modal-stats" id="modal-stats" style="display:none"></div>
        <div class="modal-actions" id="modal-actions"></div>
      </div>
    </div>

    <!-- ================= ПРАВИЛА ================= -->
    <div class="modal-backdrop" id="rules-overlay">
      <div class="modal-card">
        <div class="modal-badge" id="ico-rules-badge"></div>
        <div class="modal-title">Правила</div>
        <div class="rules-list">
          <div>
            1. <b>Перетаскивайте 3D LEGO-фигуры</b> на поле 8×8 и закрывайте
            полные строки или столбцы.
          </div>
          <div>
            2. <b>В бесконечном режиме</b> каждые 5 ходов происходят случайные
            события: кристаллы, лёд, броня, мины или золотой импульс.
          </div>
          <div>
            3. <b>Полная очистка поля</b> даёт +500 очков, открывает достижения
            и навсегда меняет цветовую тему всей игры до следующей очистки.
          </div>
          <div>
            4. <b>В кампании 50 уровней</b> — собирайте кристаллы, раскалывайте
            лёд, пробивайте броню и обезвреживайте бомбы.
          </div>
        </div>
        <button class="btn btn-primary" style="width:100%" id="btn-close-rules">
          Понятно
        </button>
      </div>
    </div>

    <script>
      (() => {
        const GRID = 8;

        /* ================= ИКОНКИ ================= */
        const ICO = {
          play: `<svg viewBox="0 0 24 24" fill="currentColor"><polygon points="6,4 20,12 6,20"/></svg>`,
          chevron: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.8" stroke-linecap="square"><polyline points="9 6 15 12 9 18"/></svg>`,
          leftArrow: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="square"><polyline points="15 6 9 12 15 18"/></svg>`,
          rightArrow: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="square"><polyline points="9 6 15 12 9 18"/></svg>`,
          back: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="square"><polyline points="15 6 9 12 15 18"/></svg>`,
          star: `<svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12,2 14.9,8.6 22,9.3 16.6,14 18.2,21 12,17.3 5.8,21 7.4,14 2,9.3 9.1,8.6"/></svg>`,
          trophy: `<svg viewBox="0 0 24 24" fill="currentColor"><path d="M5 4h14v4c0 3.4-2.4 6.2-5.6 6.8V18h3.6v2.5H7V18h3.6v-3.2C7.4 14.2 5 11.4 5 8V4zm-2 1h1.5v3.5C3.5 8.5 3 7.8 3 6.8V5zm18 0v1.8c0 1-.5 1.7-1.5 1.7V5H21z"/></svg>`,
          rules: `<svg viewBox="0 0 24 24" fill="currentColor"><path d="M4 4h16v16H4V4zm2 2v12h12V6H6zm2.5 3h7v2h-7V9zm0 4h7v2h-7v-2z"/></svg>`,
          musicOn: `<svg viewBox="0 0 24 24" fill="currentColor"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/></svg>`,
          musicOff: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/><line x1="3" y1="3" x2="21" y2="21" stroke="#fb7185"/></svg>`,
          soundOn: `<svg viewBox="0 0 24 24" fill="currentColor"><polygon points="3,9 8,9 14,4 14,20 8,15 3,15"/><path d="M17 8.5a5 5 0 0 1 0 7" fill="none" stroke="currentColor" stroke-width="2.2"/><path d="M19.5 5.5a9 9 0 0 1 0 13" fill="none" stroke="currentColor" stroke-width="2.2"/></svg>`,
          soundOff: `<svg viewBox="0 0 24 24" fill="currentColor"><polygon points="3,9 8,9 14,4 14,20 8,15 3,15"/><path d="M17 9l5 6m0-6l-5 6" fill="none" stroke="#fb7185" stroke-width="2.3"/></svg>`,
          pause: `<svg viewBox="0 0 24 24" fill="currentColor"><rect x="6" y="4" width="4.5" height="16"/><rect x="13.5" y="4" width="4.5" height="16"/></svg>`,
          restart: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M4 12a8 8 0 1 0 2.3-5.6L4 8.5"/><polyline points="4 4 4 8.5 8.5 8.5"/></svg>`,
          lock: `<svg viewBox="0 0 24 24" fill="currentColor"><path d="M17 10h-1V7a4 4 0 0 0-8 0v3H7v10h10V10zm-7-3a2 2 0 1 1 4 0v3h-4V7z"/></svg>`,
          gem: `<svg viewBox="0 0 24 24"><polygon points="12,2 21,9 12,22 3,9" fill="#38bdf8"/><polygon points="12,2 16,9 12,22 8,9" fill="#bae6fd"/><polygon points="12,2 8,9 3,9" fill="#e0f7ff"/></svg>`,
          ice: `<svg viewBox="0 0 24 24" fill="none"><polygon points="12,2 21,7 21,17 12,22 3,17 3,7" fill="rgba(103,232,249,0.28)" stroke="#67e8f9" stroke-width="1.8"/><path d="M12 2v20M3 7l18 10M21 7L3 17" stroke="#e0f7ff" stroke-width="1.2"/></svg>`,
          armor: `<svg viewBox="0 0 24 24" fill="none"><polygon points="12,2 20,6.5 20,17.5 12,22 4,17.5 4,6.5" fill="rgba(148,163,184,0.28)" stroke="#cbd5e1" stroke-width="1.8"/><rect x="8" y="8" width="8" height="8" rx="1.5" fill="none" stroke="#f8fafc" stroke-width="1.4"/></svg>`,
          bomb: `<svg viewBox="0 0 24 24" fill="none"><circle cx="10.5" cy="14" r="6.8" fill="#1e293b" stroke="#fb7185" stroke-width="1.8"/><path d="M8.2 11.4a3.5 3.5 0 0 1 2.8-1.5" stroke="#94a3b8" stroke-width="1.5" stroke-linecap="round"/><rect x="14.2" y="6.8" width="3.2" height="2.6" rx="0.8" transform="rotate(35 14.2 6.8)" fill="#cbd5e1"/><path d="M17.2 6.6c1.4-1.6 3.2-1.8 4.6-1.2" stroke="#fde047" stroke-width="1.8" stroke-linecap="round"/><path d="M12 2.2v2.4M20.8 10l-2 1.2M15.6 18.8l1.4 2" stroke="#fb923c" stroke-width="1.8" stroke-linecap="round"/><circle cx="10.5" cy="14" r="2.2" fill="#fb7185"/></svg>`,
          bombBoom: `<svg viewBox="0 0 36 36" fill="none"><path d="M18 2.5l2.4 5.6 5.8-2.2-1.8 5.8 5.6 2.3-5.6 2.4 1.8 5.7-5.8-2.1L18 23.5l-2.4-5.7-5.8 2.1 1.8-5.7-5.6-2.4 5.6-2.3-1.8-5.8 5.8 2.2L18 2.5z" fill="rgba(251,146,60,0.32)" stroke="#fb923c" stroke-width="1.5" stroke-linejoin="round"/><circle cx="16.5" cy="19.5" r="8.2" fill="#0f172a" stroke="#fb7185" stroke-width="2"/><ellipse cx="14" cy="16.8" rx="2.6" ry="1.5" transform="rotate(-35 14 16.8)" fill="rgba(255,255,255,0.35)"/><rect x="21.4" y="10.2" width="4" height="3.2" rx="1" transform="rotate(38 21.4 10.2)" fill="#94a3b8"/><path d="M25.2 9.8c1.6-2 3.8-2.2 5.4-1.4" stroke="#fde047" stroke-width="2.2" stroke-linecap="round"/><circle cx="30.8" cy="8.4" r="2.6" fill="#fef08a"/><circle cx="16.5" cy="19.5" r="3" fill="#f43f5e"/></svg>`,
          bolt: `<svg viewBox="0 0 24 24" fill="currentColor"><polygon points="13,2 4,13.5 11,13.5 10,22 20,10.5 13,10.5"/></svg>`,
          blitz: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><circle cx="12" cy="13" r="8"/><polyline points="12 9 12 13 15 15"/><line x1="9" y1="2.5" x2="15" y2="2.5"/></svg>`,
          campaign: `<svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12,2 21,7 21,17 12,22 3,17 3,7"/></svg>`,
          endless: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6"><path d="M17.5 8c3.2 0 3.2 8 0 8-3.6 0-7.4-8-11-8-3.2 0-3.2 8 0 8 3.6 0 7.4-8 11-8z"/></svg>`,
          check: `<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3"><polyline points="5 12 10 17 19 7"/></svg>`,
          spark: `<svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12,1 14.8,9.2 23,12 14.8,14.8 12,23 9.2,14.8 1,12 9.2,9.2"/></svg>`
        };

        document.getElementById('ico-nav-ach').innerHTML = ICO.trophy;
        document.getElementById('ico-nav-rules').innerHTML = ICO.rules;
        document.getElementById('ico-rules-badge').innerHTML = ICO.rules;
        document.getElementById('insp-lock-tag').innerHTML = `${ICO.lock}<span>Предпросмотр</span>`;
        ['arr-1','arr-2','arr-3','arr-4'].forEach(id => document.getElementById(id).innerHTML = ICO.chevron);
        document.getElementById('btn-levels-back').innerHTML = ICO.back;
        document.getElementById('btn-ach-back').innerHTML = ICO.back;
        document.getElementById('btn-ch-prev').innerHTML = ICO.leftArrow;
        document.getElementById('btn-ch-next').innerHTML = ICO.rightArrow;
        document.getElementById('btn-pause').innerHTML = ICO.pause;
        document.getElementById('btn-restart').innerHTML = ICO.restart;

        /* ================= 10 МИРОВЫХ ПАЛИТР ================= */
        function makeBlockPal(h, s, l) {
          const hsl = (dh, ds, dl) => `hsl(${(h + dh + 360) % 360}, ${Math.max(20, Math.min(100, s + ds))}%, ${Math.max(5, Math.min(96, l + dl))}%)`;
          return {
            specCorner: hsl(-8, 12, 34), topA: hsl(-5, 10, 22), topB: hsl(0, 6, 8),
            leftA: hsl(-4, 8, 14), leftB: hsl(2, 4, -4), rightA: hsl(4, 2, -12), rightB: hsl(10, -4, -25),
            botA: hsl(8, -2, -18), botB: hsl(14, -8, -32),
            coreDark: hsl(6, 6, -18), coreMid: hsl(0, 8, 2), coreBright: hsl(-6, 12, 16), coreHot: hsl(-10, 14, 26),
            extrudeA: hsl(10, -6, -22), extrudeB: hsl(16, -12, -38),
            top: hsl(-6, 12, 26), faceA: hsl(0, 10, 6), glow: hsl(-4, 14, 20)
          };
        }

        const WORLD_THEMES = [
          { name: 'Сапфир', bgTop: '#0b1838', bgMid: '#071028', bgBot: '#040815', gridLine: 'rgba(96, 165, 250, 0.08)', tilePulse: 'rgba(56, 189, 248, 0.14)', surface: 'rgba(13, 23, 50, 0.94)', surfaceHi: 'rgba(22, 37, 76, 0.96)', border: 'rgba(148, 197, 255, 0.20)', borderHi: 'rgba(125, 211, 252, 0.55)', accent: '#38bdf8', accent2: '#2563eb', muted: '#93a9d4', frameTop: '#243a72', frameBot: '#0b132b', boardBg: '#070c1e', cellA: '#101a38', cellB: '#131f40', dockTop: '#14224a', dockBot: '#0a122a', hintFill: 'rgba(56, 189, 248, 0.22)', hintStroke: '#bae6fd', beam: '#bae6fd', hues: [212, 355, 44, 142, 268, 28] },
          { name: 'Аметист', bgTop: '#201040', bgMid: '#13092b', bgBot: '#090417', gridLine: 'rgba(192, 132, 252, 0.09)', tilePulse: 'rgba(216, 180, 254, 0.14)', surface: 'rgba(28, 15, 56, 0.94)', surfaceHi: 'rgba(42, 23, 82, 0.96)', border: 'rgba(216, 180, 254, 0.22)', borderHi: 'rgba(232, 121, 249, 0.55)', accent: '#c084fc', accent2: '#7c3aed', muted: '#b8a2dc', frameTop: '#42227a', frameBot: '#180b33', boardBg: '#100724', cellA: '#1d103d', cellB: '#231347', dockTop: '#281552', dockBot: '#13092c', hintFill: 'rgba(192, 132, 252, 0.24)', hintStroke: '#f5d0fe', beam: '#f0abfc', hues: [280, 330, 190, 48, 150, 245] },
          { name: 'Изумруд', bgTop: '#082924', bgMid: '#051b18', bgBot: '#020e0c', gridLine: 'rgba(52, 211, 153, 0.09)', tilePulse: 'rgba(45, 212, 191, 0.14)', surface: 'rgba(10, 36, 32, 0.94)', surfaceHi: 'rgba(16, 54, 48, 0.96)', border: 'rgba(110, 231, 183, 0.22)', borderHi: 'rgba(52, 211, 153, 0.55)', accent: '#34d399', accent2: '#059669', muted: '#8ec4b7', frameTop: '#165448', frameBot: '#08221e', boardBg: '#051714', cellA: '#0d2b26', cellB: '#10332d', dockTop: '#113a33', dockBot: '#071e1a', hintFill: 'rgba(52, 211, 153, 0.22)', hintStroke: '#a7f3d0', beam: '#a7f3d0', hues: [160, 185, 82, 42, 340, 210] },
          { name: 'Закат', bgTop: '#361326', bgMid: '#210a1a', bgBot: '#11040e', gridLine: 'rgba(251, 146, 60, 0.09)', tilePulse: 'rgba(251, 113, 133, 0.15)', surface: 'rgba(46, 17, 34, 0.94)', surfaceHi: 'rgba(68, 25, 48, 0.96)', border: 'rgba(253, 186, 116, 0.22)', borderHi: 'rgba(251, 146, 60, 0.58)', accent: '#fb923c', accent2: '#e11d48', muted: '#d8a6b8', frameTop: '#6b2442', frameBot: '#290c1c', boardBg: '#1c0713', cellA: '#2e1021', cellB: '#361327', dockTop: '#42162e', dockBot: '#210a17', hintFill: 'rgba(251, 146, 60, 0.24)', hintStroke: '#fed7aa', beam: '#fed7aa', hues: [24, 348, 46, 315, 188, 12] },
          { name: 'Арктика', bgTop: '#0e2842', bgMid: '#081a2e', bgBot: '#040e1a', gridLine: 'rgba(125, 211, 252, 0.10)', tilePulse: 'rgba(186, 230, 253, 0.15)', surface: 'rgba(14, 35, 58, 0.94)', surfaceHi: 'rgba(22, 51, 82, 0.96)', border: 'rgba(186, 230, 253, 0.24)', borderHi: 'rgba(125, 211, 252, 0.62)', accent: '#7dd3fc', accent2: '#0284c7', muted: '#9ec2df', frameTop: '#1f4f7a', frameBot: '#0b2036', boardBg: '#071526', cellA: '#102842', cellB: '#14304f', dockTop: '#153454', dockBot: '#0a1b2e', hintFill: 'rgba(125, 211, 252, 0.24)', hintStroke: '#e0f2fe', beam: '#e0f2fe', hues: [198, 215, 175, 240, 155, 325] },
          { name: 'Золото', bgTop: '#2b200c', bgMid: '#1a1307', bgBot: '#0d0903', gridLine: 'rgba(251, 191, 36, 0.09)', tilePulse: 'rgba(253, 224, 71, 0.14)', surface: 'rgba(38, 28, 12, 0.94)', surfaceHi: 'rgba(56, 41, 18, 0.96)', border: 'rgba(253, 224, 71, 0.24)', borderHi: 'rgba(251, 191, 36, 0.60)', accent: '#fbbf24', accent2: '#b45309', muted: '#d2be96', frameTop: '#63491c', frameBot: '#241908', boardBg: '#171005', cellA: '#291e0b', cellB: '#30230e', dockTop: '#3b2b10', dockBot: '#1c1406', hintFill: 'rgba(251, 191, 36, 0.24)', hintStroke: '#fef08a', beam: '#fef08a', hues: [44, 28, 165, 355, 200, 56] },
          { name: 'Кибер-роза', bgTop: '#310d2e', bgMid: '#1d071d', bgBot: '#0e030f', gridLine: 'rgba(244, 114, 182, 0.09)', tilePulse: 'rgba(244, 114, 182, 0.16)', surface: 'rgba(42, 13, 42, 0.94)', surfaceHi: 'rgba(62, 20, 62, 0.96)', border: 'rgba(249, 168, 212, 0.24)', borderHi: 'rgba(244, 114, 182, 0.62)', accent: '#f472b6', accent2: '#be185d', muted: '#d6a0c8', frameTop: '#691e5d', frameBot: '#260a24', boardBg: '#180518', cellA: '#2b0d2b', cellB: '#331033', dockTop: '#3d133b', dockBot: '#1e081e', hintFill: 'rgba(244, 114, 182, 0.24)', hintStroke: '#fbcfe8', beam: '#fbcfe8', hues: [328, 190, 290, 38, 155, 352] },
          { name: 'Океан', bgTop: '#072738', bgMid: '#041926', bgBot: '#020c14', gridLine: 'rgba(34, 211, 238, 0.09)', tilePulse: 'rgba(45, 212, 191, 0.15)', surface: 'rgba(8, 34, 48, 0.94)', surfaceHi: 'rgba(14, 50, 70, 0.96)', border: 'rgba(103, 232, 249, 0.22)', borderHi: 'rgba(34, 211, 238, 0.58)', accent: '#22d3ee', accent2: '#0e7490', muted: '#8ec2d4', frameTop: '#13506b', frameBot: '#06202e', boardBg: '#041520', cellA: '#0b2838', cellB: '#0e3042', dockTop: '#10374c', dockBot: '#061c29', hintFill: 'rgba(34, 211, 238, 0.24)', hintStroke: '#a5f3fc', beam: '#a5f3fc', hues: [186, 162, 14, 46, 210, 336] },
          { name: 'Вулкан', bgTop: '#2e1210', bgMid: '#1c0a09', bgBot: '#0e0404', gridLine: 'rgba(248, 113, 113, 0.09)', tilePulse: 'rgba(251, 146, 60, 0.15)', surface: 'rgba(42, 16, 15, 0.94)', surfaceHi: 'rgba(62, 24, 22, 0.96)', border: 'rgba(252, 165, 165, 0.22)', borderHi: 'rgba(248, 113, 113, 0.60)', accent: '#f87171', accent2: '#dc2626', muted: '#d6a4a1', frameTop: '#66231e', frameBot: '#240b09', boardBg: '#170706', cellA: '#29100e', cellB: '#301311', dockTop: '#3b1614', dockBot: '#1c0908', hintFill: 'rgba(248, 113, 113, 0.24)', hintStroke: '#fecaca', beam: '#fecaca', hues: [8, 28, 48, 345, 200, 140] },
          { name: 'Неон-лайм', bgTop: '#132814', bgMid: '#0b1a0c', bgBot: '#050d06', gridLine: 'rgba(163, 230, 53, 0.09)', tilePulse: 'rgba(163, 230, 53, 0.14)', surface: 'rgba(17, 36, 19, 0.94)', surfaceHi: 'rgba(25, 52, 28, 0.96)', border: 'rgba(190, 242, 100, 0.22)', borderHi: 'rgba(163, 230, 53, 0.58)', accent: '#a3e635', accent2: '#4d7c0f', muted: '#a2c79f', frameTop: '#2c5925', frameBot: '#0e210e', boardBg: '#081409', cellA: '#132914', cellB: '#173018', dockTop: '#1a381c', dockBot: '#0c1c0d', hintFill: 'rgba(163, 230, 53, 0.24)', hintStroke: '#d9f99d', beam: '#d9f99d', hues: [86, 162, 196, 46, 326, 268] }
        ];

        let currentTheme = WORLD_THEMES[0];
        let BLOCK_PAL = {};
        function rebuildBlockPal(theme) {
          BLOCK_PAL = {};
          for (let i = 0; i < 6; i++) BLOCK_PAL[i + 1] = makeBlockPal(theme.hues[i], 92, 50);
        }

        /* ================= ФИГУРЫ И 50 УРОВНЕЙ ================= */
        const SHAPES = [
          [[1]],
          [[1, 1]], [[1], [1]],
          [[1, 1, 1]], [[1], [1], [1]],
          [[1, 1, 1, 1]], [[1], [1], [1], [1]],
          [[1, 1, 1, 1, 1]], [[1], [1], [1], [1], [1]],
          [[1, 1], [1, 1]],
          [[1, 1, 1], [1, 1, 1]], [[1, 1], [1, 1], [1, 1]],
          [[1, 1, 1], [1, 1, 1], [1, 1, 1]],
          [[1, 1], [1, 0]], [[1, 1], [0, 1]], [[1, 0], [1, 1]], [[0, 1], [1, 1]],
          [[1, 0, 0], [1, 0, 0], [1, 1, 1]], [[0, 0, 1], [0, 0, 1], [1, 1, 1]],
          [[1, 1, 1], [1, 0, 0], [1, 0, 0]], [[1, 1, 1], [0, 0, 1], [0, 0, 1]],
          [[1, 0], [1, 0], [1, 1]], [[0, 1], [0, 1], [1, 1]],
          [[1, 1, 1], [1, 0, 0]], [[1, 1, 1], [0, 0, 1]],
          [[1, 1, 1], [0, 1, 0]], [[0, 1, 0], [1, 1, 1]],
          [[1, 0], [1, 1], [1, 0]], [[0, 1], [1, 1], [0, 1]],
          [[1, 1, 0], [0, 1, 1]], [[0, 1, 1], [1, 1, 0]],
          [[1, 0], [1, 1], [0, 1]], [[0, 1], [1, 1], [1, 0]]
        ];
        const SHAPE_CELLS = SHAPES.map(s => s.flat().reduce((a, b) => a + b, 0));

        const CHAPTER_META = [
          { zone: 1, title: 'Глава I • Сапфировый пик' },
          { zone: 2, title: 'Глава II • Ледяной разлом' },
          { zone: 3, title: 'Глава III • Ядро шторма' },
          { zone: 4, title: 'Глава IV • Кристальный купол' },
          { zone: 5, title: 'Глава V • Абсолютный рубеж' }
        ];

        const LEVEL_NAMES = [
          'Тройной алмаз', 'Хрупкий мост', 'Бронепост', 'Часовой механизм', 'Стеклянный крест',
          'Двойной фитиль', 'Ледяная крепость', 'Укреплённый бастион', 'Диагональ самоцветов', 'Минный коридор',
          'Морозный лабиринт', 'Тройная угроза', 'Стальной узел', 'Шторм с фитилём', 'Гранд-финал',
          'Рассветный пик', 'Инеевая тропа', 'Титановый узел', 'Тикающий периметр', 'Призма света',
          'Двойной удар', 'Морозный пояс', 'Сдвоенный реактор', 'Звёздный путь', 'Минный шлюз',
          'Стужа в кубе', 'Триада стихий', 'Бастион стражей', 'Огненный счётчик', 'Купольный зал',
          'Снежная лавина', 'Хрустальный узор', 'Стальной коридор', 'Обратный отсчёт', 'Каскад граней',
          'Ледяной барьер', 'Охота за ядрами', 'Крепость щитов', 'Кольцо детонатора', 'Алмазный шторм',
          'Вечный мороз', 'Двойной каскад', 'Тяжёлая броня', 'Фитиль в темноте', 'Королевский узор',
          'Ледяной рубеж', 'Сверхновая', 'Несокрушимый', 'Последний таймер', 'Легенда LEGO BLAST'
        ];

        const LEVELS = (() => {
          const list = [];
          for (let i = 0; i < 50; i++) {
            const id = i + 1, ch = CHAPTER_META[Math.min(4, Math.floor(i / 10))];
            const preset = [], used = new Set();
            const put = (r, c, col, type = '') => {
              if (r < 0 || r >= 8 || c < 0 || c >= 8) return;
              const k = r * 8 + c; if (used.has(k)) return; used.add(k); preset.push([r, c, col, type]);
            };
            const pat = i % 5;
            if (pat === 0) {
              const gemsN = Math.min(8, 3 + Math.floor(i / 8));
              for (let g = 0; g < gemsN; g++) put(1 + ((g * 2 + i) % 6), 1 + ((g * 3 + Math.floor(i / 2)) % 6), 1 + ((g + i) % 6), 'gem');
              put(3, 3, 4); put(4, 4, 3); if (i >= 15) put(3, 4, 2, 'ice');
              list.push({ id, zone: ch.zone, chapter: ch.title, name: LEVEL_NAMES[i], goal: { gems: gemsN, score: 300 + i * 55 } });
            } else if (pat === 1) {
              const iceN = Math.min(11, 5 + Math.floor(i / 7));
              for (let k = 0; k < iceN; k++) put(2 + ((k + i) % 4), 1 + ((k * 2 + Math.floor(i / 3)) % 6), 1 + ((k + i) % 6), 'ice');
              if (i >= 10) put(2, 2, 6, 'gem'); if (i >= 20) put(5, 5, 1, 'gem');
              list.push({ id, zone: ch.zone, chapter: ch.title, name: LEVEL_NAMES[i], goal: { ice: iceN, ...(i >= 12 ? { gems: i >= 20 ? 2 : 1 } : {}) } });
            } else if (pat === 2) {
              const armN = Math.min(7, 3 + Math.floor(i / 10));
              for (let k = 0; k < armN; k++) put(1 + ((k * 2 + i) % 6), 2 + ((k + Math.floor(i / 2)) % 4), 2 + ((k + i) % 5), 'armor');
              put(3, 2, 1); put(4, 5, 4);
              list.push({ id, zone: ch.zone, chapter: ch.title, name: LEVEL_NAMES[i], goal: { armor: armN, lines: 4 + Math.floor(i / 6) } });
            } else if (pat === 3) {
              const bombsN = Math.min(5, 1 + Math.floor(i / 11)), timer = Math.max(8, 12 - Math.floor(i / 12));
              for (let b = 0; b < Math.min(2, bombsN); b++) put(2 + b * 3, 2 + ((b * 3 + i) % 4), 2, `bomb:${timer + b}`);
              put(3, 3, 3, 'gem'); put(4, 4, 1, 'ice');
              list.push({ id, zone: ch.zone, chapter: ch.title, name: LEVEL_NAMES[i], bombSpawn: i >= 15 ? 4 : 0, goal: { bombs: bombsN, score: 500 + i * 65 } });
            } else {
              const gemsN = Math.min(6, 2 + Math.floor(i / 10)), iceN = Math.min(6, 2 + Math.floor(i / 9)), bombsN = i >= 10 ? Math.min(4, 1 + Math.floor(i / 14)) : 0;
              for (let g = 0; g < gemsN; g++) put(1 + ((g * 2) % 6), 1 + ((g * 2 + i) % 6), 1 + (g % 6), 'gem');
              for (let k = 0; k < iceN; k++) put(2 + ((k + 1) % 4), 2 + ((k * 2) % 4), 4, 'ice');
              if (bombsN > 0) put(3, 4, 2, `bomb:${Math.max(9, 12 - Math.floor(i / 15))}`);
              if (i >= 25) put(4, 3, 5, 'armor');
              list.push({ id, zone: ch.zone, chapter: ch.title, name: LEVEL_NAMES[i], bombSpawn: bombsN > 0 ? 5 : 0, goal: { score: 650 + i * 70, gems: gemsN, ice: iceN, ...(bombsN > 0 ? { bombs: bombsN } : {}), ...(i >= 25 ? { armor: 1 } : {}) } });
            }
            list[i].preset = preset;
          }
          return list;
        })();

        const MAP_COORDS = [
          [12, 20], [31, 15], [51, 21], [70, 15], [88, 22],
          [84, 49], [66, 55], [47, 48], [28, 55], [12, 49],
          [16, 81], [35, 86], [54, 79], [73, 86], [89, 80]
        ];

        /* ================= 25 ДОСТИЖЕНИЙ ================= */
        const ACHIEVEMENTS = [
          { id: 'first_line', title: 'Первая линия', desc: 'Уберите первую линию', icon: 'bolt', target: 1, stat: 'totalLines' },
          { id: 'lines_50', title: 'Строитель', desc: 'Уберите 50 линий всего', icon: 'bolt', target: 50, stat: 'totalLines' },
          { id: 'lines_200', title: 'Архитектор Лего', desc: 'Уберите 200 линий всего', icon: 'trophy', target: 200, stat: 'totalLines' },
          { id: 'double_hit', title: 'Двойной удар', desc: 'Уберите 2+ линии одним ходом', icon: 'star', target: 1, stat: 'multiClears' },
          { id: 'double_15', title: 'Серия дуплетов', desc: 'Сделайте 15 двойных/кратных взрывов', icon: 'bolt', target: 15, stat: 'multiClears' },
          { id: 'mega_hit', title: 'Мега-взрыв', desc: 'Уберите 3+ линии одним ходом', icon: 'bolt', target: 1, stat: 'tripleClears' },
          { id: 'mega_5', title: 'Разрушитель', desc: 'Сделайте 5 мега-взрывов (3+ линии)', icon: 'trophy', target: 5, stat: 'tripleClears' },
          { id: 'combo_3', title: 'В потоке', desc: 'Достигните серии комбо ×3', icon: 'star', target: 3, stat: 'maxCombo' },
          { id: 'combo_5', title: 'Неудержимый', desc: 'Достигните серии комбо ×5', icon: 'trophy', target: 5, stat: 'maxCombo' },
          { id: 'combo_7', title: 'Абсолютный ритм', desc: 'Достигните серии комбо ×7', icon: 'spark', target: 7, stat: 'maxCombo' },
          { id: 'all_clear', title: 'Идеальная чистота', desc: 'Полностью очистите поле', icon: 'spark', target: 1, stat: 'allClears' },
          { id: 'all_clear_3', title: 'Мастер чистоты', desc: 'Полностью очистите поле 3 раза', icon: 'spark', target: 3, stat: 'allClears' },
          { id: 'all_clear_5', title: 'Властелин стихий', desc: 'Полностью очистите поле 5 раз', icon: 'trophy', target: 5, stat: 'allClears' },
          { id: 'gem_20', title: 'Ювелир', desc: 'Соберите 20 кристаллов', icon: 'gem', target: 20, stat: 'totalGems' },
          { id: 'gem_60', title: 'Хранитель алмазов', desc: 'Соберите 60 кристаллов', icon: 'gem', target: 60, stat: 'totalGems' },
          { id: 'ice_20', title: 'Ледокол', desc: 'Разбейте 20 ледяных блоков', icon: 'ice', target: 20, stat: 'totalIce' },
          { id: 'ice_60', title: 'Весна в разломе', desc: 'Разбейте 60 ледяных блоков', icon: 'ice', target: 60, stat: 'totalIce' },
          { id: 'armor_15', title: 'Бронебойный', desc: 'Пробейте 15 блоков с бронёй', icon: 'armor', target: 15, stat: 'totalArmor' },
          { id: 'bomb_10', title: 'Сапёр', desc: 'Обезвредьте 10 бомб', icon: 'bomb', target: 10, stat: 'totalBombs' },
          { id: 'bomb_30', title: 'Повелитель таймера', desc: 'Обезвредьте 30 бомб', icon: 'bomb', target: 30, stat: 'totalBombs' },
          { id: 'score_3000', title: 'Мастер очков', desc: 'Наберите 3 000 очков за матч', icon: 'trophy', target: 3000, stat: 'bestSingleMatch' },
          { id: 'score_10000', title: 'Легенда очков', desc: 'Наберите 10 000 очков за матч', icon: 'trophy', target: 10000, stat: 'bestSingleMatch' },
          { id: 'blitz_1500', title: 'Скорость света', desc: '1 500 очков в режиме Блиц', icon: 'blitz', target: 1500, stat: 'bestBlitz' },
          { id: 'campaign_15', title: 'Исследователь', desc: 'Пройдите 15 уровней кампании', icon: 'campaign', target: 15, stat: 'levelsDone' },
          { id: 'campaign_50', title: 'Покоритель 50', desc: 'Пройдите все 50 уровней LEGO BLAST', icon: 'trophy', target: 50, stat: 'levelsDone' }
        ];

        /* ================= СОХРАНЕНИЕ ================= */
        const SAVE_KEY = 'lego_blast_v1';
        let save = (() => {
          const def = {
            bestEndless: 0, bestBlitz: 0, bestBombs: 0, bestSingleMatch: 0,
            unlockedLevel: 1, stars: {}, sound: true, music: false, unlockedAch: {}, worldIndex: 0,
            stats: { totalLines: 0, multiClears: 0, tripleClears: 0, maxCombo: 0, allClears: 0, totalGems: 0, totalIce: 0, totalBombs: 0, totalArmor: 0 }
          };
          try {
            const raw = localStorage.getItem(SAVE_KEY) || localStorage.getItem('block_blast_ultra_v1');
            if (raw) {
              const p = JSON.parse(raw);
              return { ...def, ...p, stats: { ...def.stats, ...(p.stats || {}) }, stars: p.stars || {}, unlockedAch: p.unlockedAch || {} };
            }
          } catch (_) {}
          return def;
        })();
        function persist() { try { localStorage.setItem(SAVE_KEY, JSON.stringify(save)); } catch (_) {} }
        function getStatValue(k) {
          if (k === 'levelsDone') return Object.keys(save.stars).length;
          if (k === 'bestBlitz') return save.bestBlitz;
          if (k === 'bestSingleMatch') return save.bestSingleMatch;
          return save.stats[k] || 0;
        }

        /* ================= ТОСТЫ ДОСТИЖЕНИЙ ================= */
        const toastQueue = [];
        let toastBusy = false;
        function checkAchievements() {
          let changed = false;
          for (const a of ACHIEVEMENTS) {
            if (!save.unlockedAch[a.id] && getStatValue(a.stat) >= a.target) {
              save.unlockedAch[a.id] = true; changed = true; toastQueue.push(a);
            }
          }
          if (changed) { persist(); pumpToast(); }
        }
        function pumpToast() {
          if (toastBusy || !toastQueue.length) return;
          toastBusy = true;
          const a = toastQueue.shift();
          document.getElementById('toast-ico').innerHTML = ICO[a.icon] || ICO.trophy;
          document.getElementById('toast-name').textContent = a.title;
          document.getElementById('toast-sub').textContent = a.desc;
          const el = document.getElementById('ach-toast');
          el.classList.add('show');
          sfx.ach();
          setTimeout(() => { el.classList.remove('show'); setTimeout(() => { toastBusy = false; pumpToast(); }, 380); }, 3000);
        }

        /* ================= ЗВУКИ И МЯГКАЯ ФОНОВАЯ МУЗЫКА (Web Audio API) ================= */
        let audioCtx = null, noiseBuf = null, musicTimer = null;
        const CHORDS = [
          [261.63, 329.63, 392.00, 493.88], // Cmaj7
          [220.00, 261.63, 329.63, 392.00], // Am7
          [174.61, 220.00, 261.63, 349.23], // Fmaj7
          [196.00, 246.94, 293.66, 392.00]  // G6
        ];
        let chordStep = 0;

        function ensureAudio() {
          if (!audioCtx) {
            const Ctx = window.AudioContext || window.webkitAudioContext;
            if (Ctx) {
              audioCtx = new Ctx();
              noiseBuf = audioCtx.createBuffer(1, audioCtx.sampleRate, audioCtx.sampleRate);
              const data = noiseBuf.getChannelData(0);
              for (let i = 0; i < noiseBuf.length; i++) data[i] = Math.random() * 2 - 1;
            }
          }
          if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume().catch(() => {});
        }

        function playMusicStep() {
          if (!save.music || document.hidden) return;
          ensureAudio();
          if (!audioCtx) return;
          const chord = CHORDS[chordStep % CHORDS.length];
          const t = audioCtx.currentTime;

          // Мягкий обволакивающий пэд аккорда
          chord.forEach((freq, idx) => {
            const osc = audioCtx.createOscillator();
            const flt = audioCtx.createBiquadFilter();
            const g = audioCtx.createGain();
            osc.type = idx === 0 ? 'sine' : 'triangle';
            osc.frequency.setValueAtTime(freq * (idx === 0 ? 0.5 : 1), t);
            flt.type = 'lowpass';
            flt.frequency.setValueAtTime(920, t);
            g.gain.setValueAtTime(0.0001, t);
            g.gain.linearRampToValueAtTime(idx === 0 ? 0.024 : 0.012, t + 0.45);
            g.gain.exponentialRampToValueAtTime(0.0001, t + 2.35);
            osc.connect(flt); flt.connect(g); g.connect(audioCtx.destination);
            osc.start(t); osc.stop(t + 2.4);
          });

          // Нежный арпеджио-перебор
          for (let n = 0; n < 2; n++) {
            const noteFreq = chord[(chordStep + n + 1) % chord.length] * 2;
            const nt = t + n * 1.15;
            const osc = audioCtx.createOscillator();
            const g = audioCtx.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(noteFreq, nt);
            g.gain.setValueAtTime(0.0001, nt);
            g.gain.linearRampToValueAtTime(0.014, nt + 0.08);
            g.gain.exponentialRampToValueAtTime(0.0001, nt + 1.05);
            osc.connect(g); g.connect(audioCtx.destination);
            osc.start(nt); osc.stop(nt + 1.1);
          }
          chordStep++;
        }

        function syncMusicLoop() {
          if (musicTimer) { clearInterval(musicTimer); musicTimer = null; }
          if (save.music) {
            ensureAudio();
            playMusicStep();
            musicTimer = setInterval(playMusicStep, 2300);
          }
        }

        function playOsc(freq, dur, type = 'sine', vol = 0.1, delay = 0, freqEnd = null, attack = 0.006) {
          if (!save.sound) return;
          ensureAudio(); if (!audioCtx) return;
          const t = audioCtx.currentTime + delay, osc = audioCtx.createOscillator(), g = audioCtx.createGain();
          osc.type = type; osc.frequency.setValueAtTime(freq, t);
          if (freqEnd) osc.frequency.exponentialRampToValueAtTime(freqEnd, t + dur);
          g.gain.setValueAtTime(0.0001, t); g.gain.linearRampToValueAtTime(vol, t + attack); g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
          osc.connect(g); g.connect(audioCtx.destination); osc.start(t); osc.stop(t + dur + 0.02);
        }
        function playNoise(dur, filterFreq, filterType = 'bandpass', vol = 0.08, delay = 0, q = 1.5, freqEnd = null) {
          if (!save.sound) return;
          ensureAudio(); if (!audioCtx || !noiseBuf) return;
          const t = audioCtx.currentTime + delay, src = audioCtx.createBufferSource(), flt = audioCtx.createBiquadFilter(), g = audioCtx.createGain();
          src.buffer = noiseBuf; flt.type = filterType; flt.frequency.setValueAtTime(filterFreq, t);
          if (freqEnd) flt.frequency.exponentialRampToValueAtTime(freqEnd, t + dur);
          flt.Q.value = q; g.gain.setValueAtTime(0.0001, t); g.gain.linearRampToValueAtTime(vol, t + 0.005); g.gain.exponentialRampToValueAtTime(0.0001, t + dur);
          src.connect(flt); flt.connect(g); g.connect(audioCtx.destination); src.start(t); src.stop(t + dur + 0.02);
        }

        function legoSnapSound(pitchScale = 1, vol = 0.11, delay = 0) {
          playNoise(0.022, 2400 * pitchScale, 'bandpass', vol * 0.75, delay, 3.2, 1100 * pitchScale);
          playOsc(980 * pitchScale, 0.032, 'triangle', vol * 0.55, delay, 420 * pitchScale, 0.002);
          playOsc(210 * pitchScale, 0.045, 'sine', vol * 0.6, delay, 95, 0.002);
        }

        const sfx = {
          // Мягкий, не бросающийся звук нажатия кнопки
          click: () => {
            playOsc(460, 0.045, 'sine', 0.036, 0, 520, 0.004);
            playOsc(230, 0.05, 'triangle', 0.022, 0, 180, 0.004);
          },
          locked: () => { playOsc(230, 0.065, 'triangle', 0.035, 0, 185); },
          pick: () => { playOsc(340, 0.065, 'sine', 0.065, 0, 520); },
          place: (n = 3) => {
            const base = 1.05 - Math.min(0.22, n * 0.03);
            legoSnapSound(base, 0.16, 0);
            legoSnapSound(base * 1.18, 0.09, 0.018);
          },
          ret: () => { playOsc(330, 0.08, 'sine', 0.045, 0, 195); },
          newTray: () => {
            legoSnapSound(0.95, 0.055, 0);
            legoSnapSound(1.12, 0.05, 0.045);
            legoSnapSound(1.28, 0.05, 0.09);
          },
          event: () => {
            playOsc(523.25, 0.18, 'triangle', 0.085, 0);
            playOsc(659.25, 0.20, 'sine', 0.075, 0.05);
            playOsc(987.77, 0.26, 'sine', 0.07, 0.10);
          },
          legoBreak: (lines, combo) => {
            const pent = [440, 493.88, 523.25, 587.33, 659.25, 783.99, 880, 1046.5, 1174.66];
            const root = pent[Math.min(combo, pent.length - 1)];
            for (let k = 0; k < Math.min(6, lines * 2 + 1); k++) {
              legoSnapSound(0.88 + (k % 4) * 0.14, 0.095, k * 0.026);
            }
            playOsc(125, 0.18, 'sine', 0.15, 0, 42, 0.004);
            playOsc(root, 0.28, 'triangle', 0.10, 0.02);
            playOsc(root * 1.25, 0.30, 'sine', 0.085, 0.065);
            playOsc(root * 1.5, 0.34, 'sine', 0.08, 0.11);
            if (lines >= 2) playOsc(root * 2, 0.38, 'triangle', 0.075, 0.15);
          },
          ice: () => {
            playNoise(0.11, 4800, 'highpass', 0.095, 0, 1.4);
            playOsc(1980, 0.10, 'sine', 0.065, 0, 1220);
            playOsc(2720, 0.13, 'triangle', 0.045, 0.025, 1880);
          },
          armor: () => {
            playOsc(540, 0.09, 'triangle', 0.085, 0, 260);
            playOsc(1180, 0.07, 'sine', 0.05, 0, 790);
            playNoise(0.05, 1900, 'bandpass', 0.06, 0, 2.5);
          },
          gem: () => {
            playOsc(1318.51, 0.22, 'sine', 0.08, 0);
            playOsc(1760.00, 0.25, 'sine', 0.07, 0.045);
            playOsc(2637.02, 0.30, 'triangle', 0.045, 0.09);
          },
          bombTick: () => { playOsc(920, 0.035, 'sine', 0.045, 0, 740); playNoise(0.02, 3200, 'bandpass', 0.025, 0, 3); },
          defuse: () => { playOsc(587.33, 0.14, 'triangle', 0.09, 0); playOsc(880, 0.22, 'sine', 0.09, 0.055); playNoise(0.08, 2400, 'bandpass', 0.035, 0, 2, 900); },
          boom: () => { playOsc(95, 0.56, 'sine', 0.26, 0, 22, 0.004); playNoise(0.65, 380, 'lowpass', 0.24, 0, 0.8, 70); playNoise(0.34, 1400, 'bandpass', 0.14, 0.02, 0.7, 220); },
          allClear: () => {
            [523.25, 659.25, 783.99, 987.77, 1046.5, 1318.5, 1567.98].forEach((f, i) => playOsc(f, 0.46, i % 2 ? 'sine' : 'triangle', 0.075, i * 0.055));
            playNoise(0.32, 950, 'bandpass', 0.045, 0, 1.5, 3600);
          },
          blitzTick: () => playOsc(1040, 0.03, 'sine', 0.035, 0, 880),
          ach: () => { playOsc(659.25, 0.28, 'triangle', 0.08, 0); playOsc(880, 0.34, 'sine', 0.085, 0.08); playOsc(1318.5, 0.42, 'sine', 0.075, 0.16); },
          win: () => { [523.25, 659.25, 783.99, 1046.5, 1318.5].forEach((f, i) => playOsc(f, 0.38, 'triangle', 0.09, i * 0.075)); },
          lose: () => { [392, 349.23, 311.13, 261.63].forEach((f, i) => playOsc(f, 0.30, 'sine', 0.075, i * 0.105)); }
        };

        /* ================= 3D LEGO-КИРПИЧИК + МЯГКИЕ ТЕНИ ================= */
        const spriteCache = new Map();
        const glowCache = new Map();
        const bgPieceSprites = [];

        const LIGHT_POS = { x: 0.14, y: 0.10 };
        const SHADOW_OFFSET = { x: 0.46, y: 0.88 };

        function roundRectPath(c, x, y, w, h, r) {
          c.beginPath(); c.moveTo(x + r, y); c.arcTo(x + w, y, x + w, y + h, r); c.arcTo(x + w, y + h, x, y + h, r); c.arcTo(x, y + h, x, y, r); c.arcTo(x, y, x + w, y, r); c.closePath();
        }

        function getGlowTex(rgbaCore) {
          let tex = glowCache.get(rgbaCore);
          if (tex) return tex;
          const c = document.createElement('canvas'); c.width = c.height = 128;
          const g = c.getContext('2d'), gr = g.createRadialGradient(64, 64, 2, 64, 64, 64);
          gr.addColorStop(0, rgbaCore); gr.addColorStop(0.45, rgbaCore.replace(/[\d.]+\)$/, '0.26)')); gr.addColorStop(1, 'rgba(0,0,0,0)');
          g.fillStyle = gr; g.fillRect(0, 0, 128, 128);
          glowCache.set(rgbaCore, c); return c;
        }

        function getSoftBlockShadow(sizePx, dprVal, mode = 'board') {
          const sRound = Math.round(sizePx);
          const key = `lego_sh_${mode}_${sRound}_${dprVal}`;
          let cached = spriteCache.get(key);
          if (cached) return cached;

          const pad = Math.round(sRound * 0.52), w = sRound + pad * 2;
          const c = document.createElement('canvas'); c.width = Math.ceil(w * dprVal); c.height = Math.ceil(w * dprVal);
          const g = c.getContext('2d'); g.scale(dprVal, dprVal);

          const cx = w * 0.5, cy = w * 0.5, s = sRound * (mode === 'drag' ? 0.94 : 0.88), r = Math.max(3, s * 0.14), studR = s * 0.27;
          const tmp = document.createElement('canvas'); tmp.width = c.width; tmp.height = c.height;
          const tg = tmp.getContext('2d'); tg.scale(dprVal, dprVal);

          const layers = mode === 'drag' ? [[1.14, 0.20], [1.04, 0.36], [0.95, 0.54]] : [[1.08, 0.24], [0.99, 0.45], [0.90, 0.60]];
          for (const [sc, al] of layers) {
            const ls = s * sc, lr = r * sc, lsr = studR * sc;
            roundRectPath(tg, cx - ls * 0.5, cy - ls * 0.5, ls, ls, lr);
            tg.fillStyle = `rgba(1, 3, 12, ${al})`; tg.fill();
            tg.beginPath(); tg.arc(cx, cy - ls * 0.04, lsr, 0, 6.283);
            tg.fillStyle = `rgba(1, 3, 12, ${al * 0.65})`; tg.fill();
          }

          tg.globalCompositeOperation = 'destination-in';
          const fadeR = sRound * (mode === 'drag' ? 0.84 : 0.74);
          const maskGrad = tg.createRadialGradient(cx, cy, s * 0.25, cx, cy, fadeR);
          maskGrad.addColorStop(0, 'rgba(0,0,0,1)'); maskGrad.addColorStop(0.68, 'rgba(0,0,0,0.65)'); maskGrad.addColorStop(1, 'rgba(0,0,0,0)');
          tg.fillStyle = maskGrad; tg.fillRect(0, 0, w, w);

          g.drawImage(tmp, 0, 0, w, w);
          cached = { canvas: c, pad, size: sRound }; spriteCache.set(key, cached); return cached;
        }

        function getBlockSprite(colorId, sizePx, dprVal, variant = 'normal') {
          const sRound = Math.round(sizePx);
          const key = `lego3d_${colorId}_${sRound}_${dprVal}_${variant}`;
          let cached = spriteCache.get(key);
          if (cached) return cached;

          const pad = 6, studH = Math.max(2.5, Math.round(sRound * 0.13)), bodyDepth = Math.max(4.5, Math.round(sRound * 0.22));
          const bodyH = sRound - bodyDepth * 0.25, totalH = bodyH + bodyDepth + studH;
          const c = document.createElement('canvas'); c.width = Math.ceil((sRound + pad * 2) * dprVal); c.height = Math.ceil((totalH + pad * 2 + 4) * dprVal);
          const g = c.getContext('2d'); g.scale(dprVal, dprVal);

          const pal = BLOCK_PAL[colorId], s = sRound, x = pad, yBody = pad + studH, r = Math.max(3, s * 0.13), bev = Math.max(2.5, s * 0.09);
          const botY = yBody + bodyH - bodyDepth * 0.55;
          roundRectPath(g, x, botY, s, bodyDepth + bodyDepth * 0.55, r);
          const ext = g.createLinearGradient(x, botY, x + s, botY + bodyDepth);
          ext.addColorStop(0, pal.leftA); ext.addColorStop(0.35, pal.botA); ext.addColorStop(0.75, pal.extrudeA); ext.addColorStop(1, pal.extrudeB);
          g.fillStyle = ext; g.fill();

          if (s >= 22) {
            const tubeW = s * 0.34, tubeH = Math.max(2.5, bodyDepth * 0.45), tx = x + s * 0.5 - tubeW * 0.5, ty = botY + bodyDepth + 0.5;
            roundRectPath(g, tx, ty, tubeW, tubeH, 2); g.fillStyle = pal.extrudeB; g.fill();
            g.strokeStyle = 'rgba(255, 255, 255, 0.16)'; g.lineWidth = 0.8; g.stroke();
          }

          g.save(); roundRectPath(g, x, yBody, s, bodyH, r); g.clip();
          const topGrad = g.createLinearGradient(x, yBody, x + s, yBody + bodyH);
          topGrad.addColorStop(0, pal.topA); topGrad.addColorStop(0.55, pal.coreMid); topGrad.addColorStop(1, pal.coreDark);
          g.fillStyle = topGrad; g.fillRect(x, yBody, s, bodyH);

          roundRectPath(g, x + bev * 0.5, yBody + bev * 0.5, s - bev, bodyH - bev, Math.max(2, r * 0.8));
          g.strokeStyle = 'rgba(255, 255, 255, 0.28)'; g.lineWidth = 1; g.stroke();

          roundRectPath(g, x + 0.5, yBody + 0.5, s - 1, bodyH - 1, r);
          g.strokeStyle = 'rgba(255, 255, 255, 0.36)'; g.lineWidth = 1.1; g.stroke();
          g.restore();

          const scx = x + s * 0.5, scy = yBody + bodyH * 0.46, studR = s * 0.275, studTopY = scy - studH;
          const cylGrad = g.createLinearGradient(scx - studR, studTopY, scx + studR, scy);
          cylGrad.addColorStop(0, pal.leftA); cylGrad.addColorStop(0.35, pal.coreMid); cylGrad.addColorStop(0.75, pal.rightB); cylGrad.addColorStop(1, pal.extrudeB);

          g.beginPath(); g.ellipse(scx, scy, studR, studR * 0.86, 0, 0, Math.PI); g.lineTo(scx - studR, studTopY);
          g.ellipse(scx, studTopY, studR, studR * 0.86, 0, Math.PI, 0, true); g.closePath();
          g.fillStyle = cylGrad; g.fill(); g.strokeStyle = 'rgba(255, 255, 255, 0.25)'; g.lineWidth = 0.9; g.stroke();

          const capGrad = g.createRadialGradient(scx - studR * 0.32, studTopY - studR * 0.28, studR * 0.06, scx, studTopY, studR);
          capGrad.addColorStop(0, pal.specCorner); capGrad.addColorStop(0.45, pal.coreBright); capGrad.addColorStop(0.85, pal.coreMid); capGrad.addColorStop(1, pal.botA);

          g.beginPath(); g.ellipse(scx, studTopY, studR, studR * 0.86, 0, 0, 6.283); g.fillStyle = capGrad; g.fill();
          g.beginPath(); g.ellipse(scx, studTopY, studR * 0.92, studR * 0.78, 0, 0, 6.283); g.strokeStyle = 'rgba(255, 255, 255, 0.58)'; g.lineWidth = 1; g.stroke();
          g.beginPath(); g.ellipse(scx - studR * 0.26, studTopY - studR * 0.22, studR * 0.42, studR * 0.26, -0.45, 0, 6.283); g.fillStyle = 'rgba(255, 255, 255, 0.44)'; g.fill();

          if (variant === 'flash') { g.save(); roundRectPath(g, x, studTopY - studR * 0.8, s, totalH, r); g.fillStyle = 'rgba(255, 255, 255, 0.48)'; g.fill(); g.restore(); }
          else if (variant === 'dim') { g.save(); roundRectPath(g, x, studTopY - studR * 0.8, s, totalH + studR, r); g.fillStyle = 'rgba(6, 10, 24, 0.58)'; g.fill(); g.restore(); }

          cached = { canvas: c, pad, size: s, studH, bodyDepth, totalH };
          spriteCache.set(key, cached); return cached;
        }

        function getIceSprite(sizePx, dprVal) {
          const sRound = Math.round(sizePx), key = `ice_lego_${sRound}_${dprVal}`;
          let cached = spriteCache.get(key); if (cached) return cached;
          const pad = 4, c = document.createElement('canvas'); c.width = Math.ceil((sRound + pad * 2) * dprVal); c.height = Math.ceil((sRound + pad * 2) * dprVal);
          const g = c.getContext('2d'); g.scale(dprVal, dprVal);
          const x = pad, y = pad, s = sRound, r = Math.max(3, s * 0.14);
          g.save(); roundRectPath(g, x, y, s, s * 0.90, r);
          const gr = g.createLinearGradient(x, y, x + s, y + s * 0.9);
          gr.addColorStop(0, 'rgba(235, 252, 255, 0.78)'); gr.addColorStop(0.45, 'rgba(145, 224, 248, 0.42)'); gr.addColorStop(1, 'rgba(72, 182, 228, 0.64)');
          g.fillStyle = gr; g.fill(); g.strokeStyle = 'rgba(255, 255, 255, 0.92)'; g.lineWidth = Math.max(1.5, s * 0.045); g.stroke();
          g.clip(); g.strokeStyle = 'rgba(255, 255, 255, 0.78)'; g.lineWidth = 1.3; g.lineCap = 'round';
          g.beginPath();
          g.moveTo(x + s * 0.16, y + s * 0.14); g.lineTo(x + s * 0.36, y + s * 0.34); g.lineTo(x + s * 0.26, y + s * 0.56);
          g.moveTo(x + s * 0.36, y + s * 0.34); g.lineTo(x + s * 0.62, y + s * 0.26);
          g.moveTo(x + s * 0.78, y + s * 0.74); g.lineTo(x + s * 0.54, y + s * 0.54); g.lineTo(x + s * 0.68, y + s * 0.42);
          g.stroke(); g.restore();
          cached = { canvas: c, pad }; spriteCache.set(key, cached); return cached;
        }

        function getArmorSprite(sizePx, dprVal) {
          const sRound = Math.round(sizePx), key = `armor_lego_${sRound}_${dprVal}`;
          let cached = spriteCache.get(key); if (cached) return cached;
          const pad = 4, c = document.createElement('canvas'); c.width = Math.ceil((sRound + pad * 2) * dprVal); c.height = Math.ceil((sRound + pad * 2) * dprVal);
          const g = c.getContext('2d'); g.scale(dprVal, dprVal);
          const x = pad, y = pad, s = sRound, r = Math.max(3, s * 0.14);
          g.save(); roundRectPath(g, x, y, s, s * 0.90, r);
          g.strokeStyle = '#e2e8f0'; g.lineWidth = Math.max(2, s * 0.06); g.stroke();
          const off = s * 0.14, rad = Math.max(1.5, s * 0.035); g.fillStyle = '#f8fafc';
          for (const [rx, ry] of [[x + off, y + off], [x + s - off, y + off], [x + off, y + s * 0.9 - off], [x + s - off, y + s * 0.9 - off]]) {
            g.beginPath(); g.arc(rx, ry, rad, 0, 6.283); g.fill();
          }
          g.restore(); cached = { canvas: c, pad }; spriteCache.set(key, cached); return cached;
        }

        const GEM_V = (() => {
          const v = [];
          for (let i = 0; i < 6; i++) { const a = (i * Math.PI) / 3; v.push([Math.cos(a) * 0.48, 0.74, Math.sin(a) * 0.48]); }
          for (let i = 0; i < 6; i++) { const a = (i * Math.PI) / 3; v.push([Math.cos(a) * 0.92, 0.18, Math.sin(a) * 0.92]); }
          v.push([0, -1.08, 0]); return v;
        })();
        const GEM_F = (() => {
          const f = [[0,1,2,3,4,5]];
          for (let i = 0; i < 6; i++) { const n = (i + 1) % 6; f.push([i, n, 6 + n, 6 + i]); }
          for (let i = 0; i < 6; i++) { const n = (i + 1) % 6; f.push([6 + i, 6 + n, 12]); }
          return f;
        })();
        const gemRot = Array.from({ length: 13 }, () => [0, 0, 0]);

        function drawCrystal3D(c, cx, cy, rad, time, phase) {
          const ay = time * 1.5 + phase, ax = 0.34 + Math.sin(time * 1.7 + phase) * 0.07;
          const cyY = Math.cos(ay), syY = Math.sin(ay), cxX = Math.cos(ax), sxX = Math.sin(ax);
          const bob = Math.sin(time * 2.8 + phase) * rad * 0.08;
          for (let i = 0; i < 13; i++) {
            const [vx, vy, vz] = GEM_V[i], x1 = vx * cyY + vz * syY, z1 = -vx * syY + vz * cyY;
            gemRot[i][0] = x1; gemRot[i][1] = vy * cxX - z1 * sxX; gemRot[i][2] = vy * sxX + z1 * cxX;
          }
          const halo = getGlowTex('rgba(125, 224, 255, 0.72)'), hs = rad * 2.5;
          c.drawImage(halo, cx - hs * 0.5, cy + bob - hs * 0.5, hs, hs);

          for (let f = 0; f < GEM_F.length; f++) {
            const idx = GEM_F[f], p0 = gemRot[idx[0]], p1 = gemRot[idx[1]], p2 = gemRot[idx[2]];
            let mx = 0, my = 0, mz = 0;
            for (let k = 0; k < idx.length; k++) { mx += gemRot[idx[k]][0]; my += gemRot[idx[k]][1]; mz += gemRot[idx[k]][2]; }
            const invL = 1 / idx.length; mx *= invL; my *= invL; mz *= invL;
            const e1x = p1[0] - p0[0], e1y = p1[1] - p0[1], e1z = p1[2] - p0[2];
            const e2x = p2[0] - p0[0], e2y = p2[1] - p0[1], e2z = p2[2] - p0[2];
            let nx = e1y * e2z - e1z * e2y, ny = e1z * e2x - e1x * e2z, nz = e1x * e2y - e1y * e2x;
            if (nx * mx + ny * my + nz * mz < 0) { nx = -nx; ny = -ny; nz = -nz; }
            if (nz <= -0.04) continue;
            const len = Math.hypot(nx, ny, nz) || 1; nx /= len; ny /= len; nz /= len;
            const diff = Math.max(0, nx * -0.45 + ny * 0.62 + nz * 0.64);
            const spec = Math.pow(Math.max(0, nx * -0.25 + ny * 0.34 + nz * 0.90), 9);
            c.beginPath();
            for (let k = 0; k < idx.length; k++) { const p = gemRot[idx[k]], sx = cx + p[0] * rad, sy = cy + bob - p[1] * rad; if (k === 0) c.moveTo(sx, sy); else c.lineTo(sx, sy); }
            c.closePath();
            c.fillStyle = `rgb(${Math.min(255, (72 + diff * 135 + spec * 150) | 0)},${Math.min(255, (190 + diff * 62 + spec * 90) | 0)},255)`;
            c.fill(); c.strokeStyle = `rgba(255,255,255,${0.32 + spec * 0.5})`; c.lineWidth = 0.85; c.stroke();
          }
        }

        function drawBomb3D(c, cx, cy, cs, timer, time) {
          const urgent = timer <= 3, pulse = 0.5 + 0.5 * Math.sin(time * (urgent ? 12 : 4.2)), r = cs * 0.33;
          const halo = getGlowTex(urgent ? 'rgba(255, 60, 85, 0.92)' : 'rgba(239, 68, 68, 0.55)'), hs = r * (2.5 + pulse * 0.55);
          c.drawImage(halo, cx - hs * 0.5, cy - hs * 0.5, hs, hs);

          c.save(); c.fillStyle = '#475569'; c.strokeStyle = '#94a3b8'; c.lineWidth = 1;
          roundRectPath(c, cx - r * 0.28, cy - r * 1.12, r * 0.56, r * 0.36, 3); c.fill(); c.stroke(); c.restore();

          const fx = cx + r * 0.52, fy = cy - r * 1.05;
          c.strokeStyle = '#d6d3d1'; c.lineWidth = 2.2; c.lineCap = 'round';
          c.beginPath(); c.moveTo(cx + r * 0.08, cy - r * 1.08); c.quadraticCurveTo(cx + r * 0.32, cy - r * 1.48, fx, fy); c.stroke();

          const sparkR = 2.4 + pulse * 2.2;
          c.fillStyle = '#fb923c'; c.beginPath(); c.arc(fx, fy, sparkR + 1.4, 0, 6.283); c.fill();
          c.fillStyle = '#fef08a'; c.beginPath(); c.arc(fx, fy, sparkR * 0.7, 0, 6.283); c.fill();

          const sphere = c.createRadialGradient(cx - r * 0.32, cy - r * 0.32, r * 0.1, cx, cy, r);
          sphere.addColorStop(0, '#475569'); sphere.addColorStop(0.35, '#1e293b'); sphere.addColorStop(0.8, '#0b1120'); sphere.addColorStop(1, '#020617');
          c.beginPath(); c.arc(cx, cy + 1, r, 0, 6.283); c.fillStyle = sphere; c.fill();
          c.lineWidth = urgent ? 2.4 : 1.6; c.strokeStyle = urgent ? `rgba(251, 113, 133, ${0.75 + pulse * 0.25})` : 'rgba(248, 113, 113, 0.72)'; c.stroke();

          c.beginPath(); c.ellipse(cx - r * 0.32, cy - r * 0.30, r * 0.28, r * 0.16, -0.65, 0, 6.283);
          c.fillStyle = 'rgba(255, 255, 255, 0.30)'; c.fill();

          if (timer !== null) {
            c.font = `900 ${Math.round(cs * 0.33)}px Inter, 'Segoe UI', sans-serif`; c.textAlign = 'center'; c.textBaseline = 'middle';
            c.fillStyle = urgent ? '#fecdd3' : '#fca5a5'; c.fillText(String(timer), cx, cy + 2);
          }
        }

        /* ================= ЖИВЫЕ 3D-ВИТРИНЫ В МЕНЮ ================= */
        const logoCtx = document.getElementById('logo-canvas').getContext('2d');
        const artCampaignCtx = document.getElementById('art-campaign').getContext('2d');
        const artEndlessCtx = document.getElementById('art-endless').getContext('2d');
        const artBlitzCtx = document.getElementById('art-blitz').getContext('2d');
        const artBombsCtx = document.getElementById('art-bombs').getContext('2d');

        function renderMenuArtworks(time) {
          logoCtx.clearRect(0, 0, 408, 184);
          const ls = 48;
          for (const [bx, by, col] of [[52,92,1],[110,92,5],[168,92,3],[226,92,6],[284,92,4],[110,30,2],[226,30,1]]) {
            const sp = getBlockSprite(col, ls, 1, 'normal'); logoCtx.drawImage(sp.canvas, bx - sp.pad, by - sp.pad - sp.studH * 0.5);
          }
          drawCrystal3D(logoCtx, 194, 58, 26, time * 1.2, 0.5);

          {
            const c = artCampaignCtx; c.clearRect(0, 0, 320, 210); c.drawImage(getGlowTex('rgba(56, 189, 248, 0.68)'), 40, -15, 240, 240);
            const s = 42, iceSp = getIceSprite(s, 1);
            for (const [x, y, col, ice] of [[88,128,1,1],[138,128,4,0],[188,128,5,1],[113,78,1,0],[163,78,3,0]]) {
              const sp = getBlockSprite(col, s, 1, 'normal'); c.drawImage(sp.canvas, x - sp.pad, y - sp.pad - sp.studH * 0.5);
              if (ice) c.drawImage(iceSp.canvas, x - iceSp.pad, y - iceSp.pad);
            }
            drawCrystal3D(c, 160, 56, 28, time, 0);
          }
          {
            const c = artEndlessCtx; c.clearRect(0, 0, 320, 210); c.drawImage(getGlowTex('rgba(244, 114, 182, 0.68)'), 40, -15, 240, 240);
            c.strokeStyle = 'rgba(255, 190, 230, 0.42)'; c.lineWidth = 3; c.beginPath();
            for (let i = 0; i <= 48; i++) { const a = (i / 48) * 6.283, px = 160 + Math.cos(a) * 95, py = 108 + Math.sin(a * 2) * 34; if (i === 0) c.moveTo(px, py); else c.lineTo(px, py); }
            c.stroke();
            const s = 36;
            for (let i = 0; i < 6; i++) {
              const a = time * 0.9 + (i * 6.283) / 6, px = 160 + Math.cos(a) * 86, py = 104 + Math.sin(a * 2) * 32, sc = 0.8 + 0.24 * Math.sin(a);
              const sp = getBlockSprite(1 + i, s, 1, 'normal');
              c.save(); c.translate(px, py); c.scale(sc, sc); c.drawImage(sp.canvas, -s * 0.5 - sp.pad, -s * 0.5 - sp.pad - sp.studH * 0.5); c.restore();
            }
          }
          {
            const c = artBlitzCtx; c.clearRect(0, 0, 320, 210); c.drawImage(getGlowTex('rgba(251, 191, 36, 0.72)'), 40, -15, 240, 240);
            c.save(); c.translate(160, 105);
            c.strokeStyle = 'rgba(253, 224, 71, 0.32)'; c.lineWidth = 5; c.beginPath(); c.arc(0, 0, 68, 0, 6.283); c.stroke();
            c.strokeStyle = '#fde047'; c.lineWidth = 6; c.lineCap = 'round'; c.beginPath(); c.arc(0, 0, 68, time * 2.4, time * 2.4 + 3.5); c.stroke();
            c.strokeStyle = 'rgba(255,255,255,0.72)'; c.lineWidth = 2.5; c.beginPath(); c.arc(0, 0, 52, -time * 1.8, -time * 1.8 + 2.4); c.stroke();
            c.restore();
            const s = 34, sp3 = getBlockSprite(3, s, 1, 'normal'), sp2 = getBlockSprite(2, s, 1, 'normal'), bob = Math.sin(time * 4) * 5;
            c.drawImage(sp3.canvas, 66 - sp3.pad, 92 + bob - sp3.pad - sp3.studH * 0.5);
            c.drawImage(sp2.canvas, 218 - sp2.pad, 84 - bob - sp2.pad - sp2.studH * 0.5);
            c.font = '900 38px Inter, Segoe UI, sans-serif'; c.textAlign = 'center'; c.textBaseline = 'middle';
            c.fillStyle = 'rgba(0,0,0,0.45)'; c.fillText('90s', 160, 109); c.fillStyle = '#fffbeb'; c.fillText('90s', 160, 106);
          }
          {
            const c = artBombsCtx; c.clearRect(0, 0, 320, 210); const pulse = 0.5 + 0.5 * Math.sin(time * 5);
            c.drawImage(getGlowTex('rgba(244, 63, 94, 0.8)'), 30, -25, 260, 260);
            c.strokeStyle = `rgba(251, 113, 133, ${0.22 + pulse * 0.35})`; c.lineWidth = 2;
            c.beginPath(); c.arc(160, 105, 58 + pulse * 14, 0, 6.283); c.stroke();
            c.beginPath(); c.arc(160, 105, 76 + pulse * 10, 0, 6.283); c.stroke();
            const s = 40, spR = getBlockSprite(2, s, 1, 'normal'), spO = getBlockSprite(3, s, 1, 'normal');
            c.drawImage(spR.canvas, 92 - spR.pad, 114 - spR.pad - spR.studH * 0.5);
            c.drawImage(spO.canvas, 186 - spO.pad, 114 - spO.pad - spO.studH * 0.5);
            c.drawImage(spR.canvas, 139 - spR.pad, 84 - spR.pad - spR.studH * 0.5);
            drawBomb3D(c, 160, 105, 118, 3, time * 1.4);
          }
        }

        /* ================= CANVAS, ИСТОЧНИК СВЕТА И КЭШ ================= */
        const canvas = document.getElementById('stage');
        const ctx = canvas.getContext('2d', { alpha: false });
        const bgCache = document.createElement('canvas');
        const boardBgCache = document.createElement('canvas');
        const dockBgCache = document.createElement('canvas');

        let W = window.innerWidth, H = window.innerHeight;
        let dpr = Math.min(window.devicePixelRatio || 1, 1.5);

        const layout = { boardX: 0, boardY: 0, boardSize: 440, pad: 12, gap: 6, cellSize: 48, step: 54, dockX: 0, dockY: 0, dockW: 460, dockH: 120, slotCenters: [[0,0],[0,0],[0,0]], miniCell: 22 };
        const BG_SHAPES = [[[1,1],[1,1]], [[1,1,1],[0,1,0]], [[1,0],[1,0],[1,1]], [[1,1,0],[0,1,1]], [[1,1,1]], [[1,1],[1,0]]];
        const bgDrifters = Array.from({ length: 11 }, (_, i) => ({ x: Math.random(), y: Math.random(), vx: (Math.random() - 0.5) * 0.012, vy: -0.012 - Math.random() * 0.018, rot: Math.random() * 6.28, vrot: (Math.random() - 0.5) * 0.22, scale: 0.72 + Math.random() * 0.55, spriteIdx: i % BG_SHAPES.length }));
        const bgMosaicPulses = Array.from({ length: 14 }, () => ({ gx: Math.floor(Math.random() * 24), gy: Math.floor(Math.random() * 16), phase: Math.random() * 6.28, spd: 0.65 + Math.random() * 0.85 }));
        let themeFlash = 0, bombFlash = 0;

        function bakeThemeAssets() {
          const th = currentTheme;
          bgCache.width = Math.max(1, Math.round(W)); bgCache.height = Math.max(1, Math.round(H));
          const bg = bgCache.getContext('2d');
          const lx = W * LIGHT_POS.x, ly = H * LIGHT_POS.y;
          const gr = bg.createRadialGradient(lx, ly, 16, lx, ly, Math.max(W, H) * 1.05);
          gr.addColorStop(0, th.bgTop); gr.addColorStop(0.45, th.bgMid); gr.addColorStop(1, th.bgBot);
          bg.fillStyle = gr; bg.fillRect(0, 0, W, H);

          const cone = bg.createLinearGradient(lx, ly, W * 0.78, H * 0.92);
          cone.addColorStop(0, 'rgba(255, 255, 255, 0.09)'); cone.addColorStop(0.5, 'rgba(255, 255, 255, 0.025)'); cone.addColorStop(1, 'rgba(255, 255, 255, 0)');
          bg.fillStyle = cone; bg.fillRect(0, 0, W, H);

          const tile = 64;
          bg.strokeStyle = th.gridLine; bg.lineWidth = 1; bg.beginPath();
          for (let x = 0; x <= W; x += tile) { bg.moveTo(x + 0.5, 0); bg.lineTo(x + 0.5, H); }
          for (let y = 0; y <= H; y += tile) { bg.moveTo(0, y + 0.5); bg.lineTo(W, y + 0.5); }
          bg.stroke();

          bg.fillStyle = 'rgba(255, 255, 255, 0.016)';
          for (let x = 0; x < W; x += tile) for (let y = 0; y < H; y += tile)
            if (((x / tile) + (y / tile)) % 2 === 0) { roundRectPath(bg, x + 5, y + 5, tile - 10, tile - 10, 8); bg.fill(); }

          bgPieceSprites.length = 0;
          const bs = 22, bgap = 3;
          for (let i = 0; i < BG_SHAPES.length; i++) {
            const sh = BG_SHAPES[i], rows = sh.length, cols = sh[0].length;
            const c = document.createElement('canvas'); c.width = cols * (bs + bgap) + 18; c.height = rows * (bs + bgap) + 18;
            const g = c.getContext('2d'), sp = getBlockSprite(1 + (i % 6), bs, 1, 'normal');
            g.globalAlpha = 0.24;
            for (let r = 0; r < rows; r++) for (let col = 0; col < cols; col++)
              if (sh[r][col]) g.drawImage(sp.canvas, 9 + col * (bs + bgap) - sp.pad, 9 + r * (bs + bgap) - sp.pad - sp.studH * 0.5);
            bgPieceSprites.push(c);
          }

          const padOut = 16;
          boardBgCache.width = Math.ceil((layout.boardSize + padOut * 2) * dpr);
          boardBgCache.height = Math.ceil((layout.boardSize + padOut * 2 + 6) * dpr);
          const bc = boardBgCache.getContext('2d'); bc.scale(dpr, dpr);
          const ox = padOut, oy = padOut, bs2 = layout.boardSize;

          roundRectPath(bc, ox - 6, oy + 4, bs2 + 12, bs2 + 12, 24); bc.fillStyle = 'rgba(2, 5, 14, 0.72)'; bc.fill();
          roundRectPath(bc, ox - 6, oy - 6, bs2 + 12, bs2 + 12, 24);
          const fg = bc.createLinearGradient(ox, oy - 6, ox, oy + bs2 + 6); fg.addColorStop(0, th.frameTop); fg.addColorStop(1, th.frameBot);
          bc.fillStyle = fg; bc.fill(); bc.strokeStyle = th.border; bc.lineWidth = 1.6; bc.stroke();
          roundRectPath(bc, ox, oy, bs2, bs2, 18); bc.fillStyle = th.boardBg; bc.fill();

          const cellR = Math.max(4, layout.cellSize * 0.16);
          for (let r = 0; r < GRID; r++) for (let c = 0; c < GRID; c++) {
            const x = ox + layout.pad + c * layout.step, y = oy + layout.pad + r * layout.step;
            roundRectPath(bc, x, y, layout.cellSize, layout.cellSize, cellR);
            bc.fillStyle = (r + c) % 2 === 0 ? th.cellA : th.cellB; bc.fill();
            bc.strokeStyle = 'rgba(0, 0, 0, 0.44)'; bc.lineWidth = 1; bc.stroke();
          }

          dockBgCache.width = Math.ceil((layout.dockW + 8) * dpr);
          dockBgCache.height = Math.ceil((layout.dockH + 12) * dpr);
          const dc = dockBgCache.getContext('2d'); dc.scale(dpr, dpr);
          roundRectPath(dc, 4, 8, layout.dockW, layout.dockH, 20); dc.fillStyle = 'rgba(2, 5, 14, 0.56)'; dc.fill();
          roundRectPath(dc, 4, 4, layout.dockW, layout.dockH, 20);
          const dg = dc.createLinearGradient(0, 4, 0, 4 + layout.dockH); dg.addColorStop(0, th.dockTop); dg.addColorStop(1, th.dockBot);
          dc.fillStyle = dg; dc.fill(); dc.strokeStyle = th.border; dc.lineWidth = 1.3; dc.stroke();
          dc.strokeStyle = 'rgba(255,255,255,0.07)'; dc.lineWidth = 1;
          for (let i = 1; i <= 2; i++) { const sx = 4 + (layout.dockW / 3) * i; dc.beginPath(); dc.moveTo(sx, 20); dc.lineTo(sx, layout.dockH - 12); dc.stroke(); }
        }

        function applyWorldTheme(index, withWave = false) {
          const idx = ((index % WORLD_THEMES.length) + WORLD_THEMES.length) % WORLD_THEMES.length;
          currentTheme = WORLD_THEMES[idx]; rebuildBlockPal(currentTheme);
          const root = document.documentElement.style;
          root.setProperty('--bg-deep', currentTheme.bgBot); root.setProperty('--surface', currentTheme.surface);
          root.setProperty('--surface-hi', currentTheme.surfaceHi); root.setProperty('--border', currentTheme.border);
          root.setProperty('--border-hi', currentTheme.borderHi); root.setProperty('--accent', currentTheme.accent);
          root.setProperty('--accent-2', currentTheme.accent2); root.setProperty('--muted', currentTheme.muted);
          spriteCache.clear(); glowCache.clear(); bakeThemeAssets();
          if (withWave) themeFlash = 1;
        }

        function drawGameBackdrop(dt, time, inGame) {
          ctx.drawImage(bgCache, 0, 0, W, H);
          const lx = W * LIGHT_POS.x, ly = H * LIGHT_POS.y;
          const pulse = 0.88 + 0.12 * Math.sin(time * 2.1);
          const lampGlow = getGlowTex('rgba(224, 244, 255, 0.55)'), lampR = Math.min(W, H) * 0.42 * pulse;
          ctx.save(); ctx.globalCompositeOperation = 'lighter'; ctx.globalAlpha = (inGame ? 0.45 : 0.75) * pulse;
          ctx.drawImage(lampGlow, lx - lampR, ly - lampR, lampR * 2, lampR * 2); ctx.restore();

          const tile = 64; ctx.fillStyle = currentTheme.tilePulse;
          for (let i = 0; i < bgMosaicPulses.length; i++) {
            const m = bgMosaicPulses[i], a = 0.5 + 0.5 * Math.sin(time * m.spd + m.phase);
            if (a < 0.08) continue;
            ctx.globalAlpha = a * (inGame ? 0.55 : 0.9);
            ctx.fillRect((m.gx * tile) % (W + tile) + 5, (m.gy * tile) % (H + tile) + 5, tile - 10, tile - 10);
          }
          ctx.globalAlpha = inGame ? 0.45 : 0.85;
          for (let i = 0; i < bgDrifters.length; i++) {
            const d = bgDrifters[i]; d.x += d.vx * dt; d.y += d.vy * dt; d.rot += d.vrot * dt;
            if (d.y < -0.14) { d.y = 1.14; d.x = Math.random(); }
            if (d.x < -0.12) d.x = 1.12; if (d.x > 1.12) d.x = -0.12;
            const sp = bgPieceSprites[d.spriteIdx]; if (!sp) continue;
            ctx.save(); ctx.translate(d.x * W, d.y * H); ctx.rotate(d.rot); ctx.scale(d.scale, d.scale);
            ctx.drawImage(sp, -sp.width * 0.5, -sp.height * 0.5); ctx.restore();
          }
          ctx.globalAlpha = 1;
          if (themeFlash > 0) { themeFlash = Math.max(0, themeFlash - dt * 1.45); ctx.save(); ctx.globalAlpha = themeFlash * 0.32; ctx.fillStyle = currentTheme.accent; ctx.fillRect(0, 0, W, H); ctx.restore(); }
          if (bombFlash > 0) { bombFlash = Math.max(0, bombFlash - dt * 1.8); ctx.save(); ctx.globalAlpha = bombFlash * 0.48; ctx.fillStyle = '#ff3b30'; ctx.fillRect(0, 0, W, H); ctx.restore(); }
        }

        function updateLayout() {
          W = window.innerWidth; H = window.innerHeight;
          dpr = Math.min(window.devicePixelRatio || 1, 1.5);
          canvas.width = Math.round(W * dpr); canvas.height = Math.round(H * dpr);
          const compact = W <= 1080, topSpace = compact ? 156 : 86, availH = Math.max(360, H - topSpace - 18);
          const availW = Math.max(300, W - (compact ? 24 : Math.min(540, W * 0.42)));
          const dockRatio = 0.245, dockGap = 18;
          const boardSize = Math.floor(Math.max(270, Math.min(520, availW, (availH - dockGap) / (1 + dockRatio))));
          const pad = Math.round(boardSize * 0.026), gap = boardSize >= 420 ? 6 : 5;
          const cellSize = (boardSize - pad * 2 - gap * (GRID - 1)) / GRID;
          const dockH = Math.round(Math.max(92, Math.min(130, boardSize * dockRatio)));
          const dockW = Math.round(boardSize + (compact ? 0 : 34));
          const totalH = boardSize + dockGap + dockH;
          layout.boardSize = boardSize; layout.pad = pad; layout.gap = gap; layout.cellSize = cellSize; layout.step = cellSize + gap;
          layout.boardX = Math.round((W - boardSize) / 2); layout.boardY = Math.round(topSpace + (availH - totalH) / 2);
          layout.dockW = dockW; layout.dockH = dockH; layout.dockX = Math.round((W - dockW) / 2); layout.dockY = layout.boardY + boardSize + dockGap;
          layout.miniCell = Math.max(14, Math.min(23, Math.floor((dockH - 22) / 4.4)));
          const slotW = dockW / 3;
          for (let i = 0; i < 3; i++) layout.slotCenters[i] = [layout.dockX + slotW * (i + 0.5), layout.dockY + dockH / 2];
          spriteCache.clear(); bakeThemeAssets();
        }
        window.addEventListener('resize', updateLayout);

        /* ================= ПУЛ ЧАСТИЦ И VFX ================= */
        const MAX_P = 220;
        const pPool = Array.from({ length: MAX_P }, () => ({ active: false }));
        const clearingCells = [], shockwaves = [], lineBeams = [], floatingTexts = [], flyingGems = [];
        const iceShards = [], explosions = [];
        const cellPop = Array.from({ length: GRID }, () => new Float32Array(GRID));
        const cellRipple = Array.from({ length: GRID }, () => new Float32Array(GRID));
        const cellShadow = Array.from({ length: GRID }, () => new Float32Array(GRID));
        const hintR = new Uint8Array(GRID), hintC = new Uint8Array(GRID);
        let screenShake = 0, boardKickY = 0;

        function spawnParticle(x, y, color, speedScale = 1, shard = false) {
          for (let i = 0; i < MAX_P; i++) {
            const p = pPool[i];
            if (!p.active) {
              const ang = Math.random() * 6.283, spd = (95 + Math.random() * 320) * speedScale;
              p.active = true; p.x = x; p.y = y; p.vx = Math.cos(ang) * spd; p.vy = Math.sin(ang) * spd - 95;
              p.size = shard ? (6 + Math.random() * 7) : (4 + Math.random() * 5.5);
              p.rot = Math.random() * 6.28; p.vrot = (Math.random() - 0.5) * 12; p.color = color; p.life = 1; p.decay = 1.45 + Math.random() * 0.9; p.shard = shard;
              return;
            }
          }
        }

        function spawnIceCrackAnim(cx, cy) {
          const cs = layout.cellSize;
          for (let i = 0; i < 8; i++) {
            const ang = (i / 8) * Math.PI * 2 + (Math.random() - 0.5) * 0.4, spd = 85 + Math.random() * 145;
            iceShards.push({ x: cx + Math.cos(ang) * cs * 0.16, y: cy + Math.sin(ang) * cs * 0.16, vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd - 80, rot: Math.random() * 6.28, vrot: (Math.random() - 0.5) * 9, size: cs * (0.16 + Math.random() * 0.14), life: 1 });
          }
          for (let i = 0; i < 8; i++) spawnParticle(cx + (Math.random() - 0.5) * cs * 0.5, cy + (Math.random() - 0.5) * cs * 0.5, i % 2 ? '#e0f7ff' : '#7dd3fc', 0.9, true);
        }

        function spawnBombExplosion(cx, cy) {
          explosions.push({ x: cx, y: cy, t: 0, dur: 0.72, maxR: layout.cellSize * 2.5 });
          shockwaves.push({ x: cx, y: cy, r: 10, maxR: layout.boardSize * 0.82, life: 1, color: '#ff6b4a' });
          shockwaves.push({ x: cx, y: cy, r: 6, maxR: layout.boardSize * 0.52, life: 1, color: '#fde047' });
          for (let i = 0; i < 34; i++) {
            const col = i % 4 === 0 ? '#fef08a' : (i % 4 === 1 ? '#fb923c' : (i % 4 === 2 ? '#ef4444' : '#334155'));
            spawnParticle(cx, cy, col, 1.35 + Math.random() * 0.8, i % 3 === 0);
          }
        }

        function burstShards(cx, cy, colorId, count = 7, isIce = false) {
          if (isIce) { spawnIceCrackAnim(cx, cy); return; }
          const pal = BLOCK_PAL[colorId];
          for (let i = 0; i < count; i++) spawnParticle(cx + (Math.random() - 0.5) * 16, cy + (Math.random() - 0.5) * 16, i % 3 === 0 ? pal.top : (i % 3 === 1 ? pal.faceA : pal.glow), 1, i % 2 === 0);
        }
        function addFloatText(x, y, text, color, size = 24, isBanner = false) {
          floatingTexts.push({ x, y, text, color, size, isBanner, life: 1, maxLife: isBanner ? 1.1 : 0.8 });
        }

        /* ================= СОСТОЯНИЕ ИГРЫ И AI ================= */
        let activeScreen = 'menu', selectedLevelId = Math.min(LEVELS.length, save.unlockedLevel), selectedChapter = 1, runToken = 0;
        let state = {
          mode: 'endless', levelObj: null, board: [], tray: [null, null, null], trayAnim: [1, 1, 1],
          score: 0, linesCleared: 0, gemsCollected: 0, iceBroken: 0, armorBroken: 0, bombsDefused: 0,
          combo: 0, movesSinceClear: 0, totalMoves: 0, eventsTriggered: 0, lastEventText: '',
          timeLeft: 90, paused: false, gameOver: false
        };
        let drag = null, returningPiece = null;
        const cellCenter = (r, c) => [layout.boardX + layout.pad + c * layout.step + layout.cellSize * 0.5, layout.boardY + layout.pad + r * layout.step + layout.cellSize * 0.5];

        function triggerEndlessRandomEvent() {
          const occupied = [], plainBlocks = [];
          for (let r = 0; r < GRID; r++) for (let c = 0; c < GRID; c++) {
            const cell = state.board[r][c]; if (!cell) continue;
            occupied.push([r, c, cell]);
            if (!cell.gem && !cell.ice && cell.armor <= 0 && cell.bomb <= 0) plainBlocks.push([r, c, cell]);
          }
          const ev = ['gems', 'frost', 'armor', 'mines', 'surge'][Math.floor(Math.random() * 5)];
          state.eventsTriggered++; sfx.event();

          if (ev === 'gems' && occupied.length > 0) {
            occupied.slice().sort(() => Math.random() - 0.5).slice(0, Math.min(3, occupied.length)).forEach(([r, c, cell]) => {
              cell.gem = true; cell.phase = Math.random() * 6.28; cellPop[r][c] = 1;
              const [cx, cy] = cellCenter(r, c); shockwaves.push({ x: cx, y: cy, r: 6, maxR: layout.cellSize * 1.5, life: 1, color: '#38bdf8' });
            });
            state.lastEventText = 'Кристальный дождь: алмазы на поле';
            addFloatText(W / 2, layout.boardY + layout.boardSize * 0.36, 'КРИСТАЛЬНЫЙ ДОЖДЬ!', '#38bdf8', 32, true);
          } else if (ev === 'frost' && plainBlocks.length > 0) {
            plainBlocks.slice().sort(() => Math.random() - 0.5).slice(0, Math.min(3, plainBlocks.length)).forEach(([r, c, cell]) => {
              cell.ice = true; cellPop[r][c] = 1; const [cx, cy] = cellCenter(r, c); spawnIceCrackAnim(cx, cy);
            });
            state.lastEventText = 'Морозная волна: блоки во льду';
            addFloatText(W / 2, layout.boardY + layout.boardSize * 0.36, 'МОРОЗНАЯ ВОЛНА!', '#a5f3fc', 32, true);
          } else if (ev === 'armor' && plainBlocks.length > 0) {
            plainBlocks.slice().sort(() => Math.random() - 0.5).slice(0, Math.min(2, plainBlocks.length)).forEach(([r, c, cell]) => {
              cell.armor = 2; cellPop[r][c] = 1; const [cx, cy] = cellCenter(r, c); shockwaves.push({ x: cx, y: cy, r: 6, maxR: layout.cellSize * 1.4, life: 1, color: '#e2e8f0' });
            });
            state.lastEventText = 'Броневой щит: усиленная броня';
            addFloatText(W / 2, layout.boardY + layout.boardSize * 0.36, 'БРОНЕВОЙ ЩИТ!', '#e2e8f0', 32, true);
          } else if (ev === 'mines' && plainBlocks.length > 0) {
            const [r, c, cell] = plainBlocks[Math.floor(Math.random() * plainBlocks.length)];
            cell.bomb = 9; cellPop[r][c] = 1; const [cx, cy] = cellCenter(r, c);
            shockwaves.push({ x: cx, y: cy, r: 6, maxR: layout.cellSize * 1.8, life: 1, color: '#fb7185' });
            state.lastEventText = 'Мина на поле: обезвредьте за +250';
            addFloatText(W / 2, layout.boardY + layout.boardSize * 0.36, 'ТРЕВОГА: МИНА!', '#fb7185', 32, true);
          } else {
            const bonus = 250; state.score += bonus; if (state.combo < 3) state.combo++;
            state.lastEventText = `Золотой импульс: +${bonus} очков`;
            addFloatText(W / 2, layout.boardY + layout.boardSize * 0.36, `ЗОЛОТОЙ ИМПУЛЬС +${bonus}!`, '#fbbf24', 32, true);
          }
        }

        function canPlaceOnMask(mask, shape, row, col) {
          for (let r = 0; r < shape.length; r++) for (let c = 0; c < shape[r].length; c++) {
            if (!shape[r][c]) continue;
            const br = row + r, bc = col + c;
            if (br < 0 || br >= GRID || bc < 0 || bc >= GRID || mask[br * GRID + bc]) return false;
          }
          return true;
        }
        function canPlace(shape, row, col) {
          for (let r = 0; r < shape.length; r++) for (let c = 0; c < shape[r].length; c++) {
            if (!shape[r][c]) continue;
            const br = row + r, bc = col + c;
            if (br < 0 || br >= GRID || bc < 0 || bc >= GRID || state.board[br][bc] !== null) return false;
          }
          return true;
        }
        function canPlaceAnywhere(shape) {
          for (let r = 0; r <= GRID - shape.length; r++) for (let c = 0; c <= GRID - shape[0].length; c++) if (canPlace(shape, r, c)) return true;
          return false;
        }
        function countMask(mask) { let n = 0; for (let i = 0; i < 64; i++) n += mask[i]; return n; }

        function findOneMoveAllClear(mask) {
          const res = [];
          for (let i = 0; i < SHAPES.length; i++) {
            const sh = SHAPES[i];
            for (let r = 0; r <= GRID - sh.length; r++) {
              for (let c = 0; c <= GRID - sh[0].length; c++) {
                if (!canPlaceOnMask(mask, sh, r, c)) continue;
                const copy = mask.slice(); applyMoveToMask(copy, sh, r, c);
                if (countMask(copy) === 0) { res.push({ idx: i, r, c, cells: SHAPE_CELLS[i] }); break; }
              }
            }
          }
          return res;
        }

        function applyMoveToMask(mask, sh, r, c) {
          for (let sr = 0; sr < sh.length; sr++) for (let sc = 0; sc < sh[0].length; sc++) if (sh[sr][sc]) mask[(r + sr) * GRID + (c + sc)] = 1;
          const fr = [], fc = [];
          for (let rr = 0; rr < GRID; rr++) { let ok = true; for (let cc = 0; cc < GRID; cc++) if (!mask[rr * GRID + cc]) { ok = false; break; } if (ok) fr.push(rr); }
          for (let cc = 0; cc < GRID; cc++) { let ok = true; for (let rr = 0; rr < GRID; rr++) if (!mask[rr * GRID + cc]) { ok = false; break; } if (ok) fc.push(cc); }
          fr.forEach(rr => { for (let cc = 0; cc < GRID; cc++) mask[rr * GRID + cc] = 0; });
          fc.forEach(cc => { for (let rr = 0; rr < GRID; rr++) mask[rr * GRID + cc] = 0; });
        }

        function evaluateShapesOnMask(mask, prioR, prioC) {
          const res = [], before = countMask(mask);
          for (let i = 0; i < SHAPES.length; i++) {
            const sh = SHAPES[i], maxR = GRID - sh.length, maxC = GRID - sh[0].length;
            let fits = 0, bestScore = -1, bestMove = null, bestClears = 0, bestRem = 64;
            for (let r = 0; r <= maxR; r++) {
              for (let c = 0; c <= maxC; c++) {
                if (!canPlaceOnMask(mask, sh, r, c)) continue;
                fits++;
                let clears = 0, prio = 0, near = 0;
                for (let sr = 0; sr < sh.length; sr++) {
                  const br = r + sr; let cnt = 0;
                  for (let bc = 0; bc < GRID; bc++) { const inS = bc >= c && bc < c + sh[0].length && sh[sr][bc - c]; if (mask[br * GRID + bc] || inS) cnt++; }
                  if (cnt === GRID) { clears++; prio += prioR[br]; } else if (cnt === GRID - 1) near++;
                }
                for (let sc = 0; sc < sh[0].length; sc++) {
                  const bc = c + sc; let cnt = 0;
                  for (let br = 0; br < GRID; br++) { const inS = br >= r && br < r + sh.length && sh[br - r][sc]; if (mask[br * GRID + bc] || inS) cnt++; }
                  if (cnt === GRID) { clears++; prio += prioC[bc]; } else if (cnt === GRID - 1) near++;
                }
                let rem = before + SHAPE_CELLS[i];
                if (clears > 0) { const copy = mask.slice(); applyMoveToMask(copy, sh, r, c); rem = countMask(copy); }
                const allClearBonus = (rem === 0) ? 260 : (rem <= 6 && clears > 0 ? 45 : 0);
                const score = allClearBonus + clears * 44 + prio * 36 + near * 6 + ((SHAPE_CELLS[i] >= 3 && SHAPE_CELLS[i] <= 5) ? 6 : (SHAPE_CELLS[i] === 2 ? 3 : 0));
                if (score > bestScore) { bestScore = score; bestMove = [r, c]; bestClears = clears; bestRem = rem; }
              }
            }
            if (fits > 0) res.push({ idx: i, fits, bestScore, bestMove, bestClears, bestRem, cells: SHAPE_CELLS[i] });
          }
          return res;
        }

        function spawnTray(playSound = false) {
          const mask = new Uint8Array(64), prioR = new Float32Array(GRID), prioC = new Float32Array(GRID);
          let filled = 0, urgentBomb = false, hasShield = false;
          for (let r = 0; r < GRID; r++) for (let c = 0; c < GRID; c++) {
            const cell = state.board[r][c]; if (!cell) continue;
            mask[r * GRID + c] = 1; filled++;
            if (cell.bomb > 0) { const w = cell.bomb <= 3 ? 6 : (cell.bomb <= 5 ? 3 : 1.5); if (cell.bomb <= 4) urgentBomb = true; prioR[r] += w; prioC[c] += w; }
            if (cell.gem) { prioR[r] += 1.8; prioC[c] += 1.8; }
            if (cell.ice || cell.armor > 0) { prioR[r] += 1.6; prioC[c] += 1.6; hasShield = true; }
          }

          const chosen = [];
          if (!hasShield && filled > 0 && filled <= 20 && Math.random() < 0.78) {
            const direct = findOneMoveAllClear(mask);
            if (direct.length > 0) {
              direct.sort((a, b) => b.cells - a.cells);
              const pick = direct[Math.floor(Math.random() * Math.min(2, direct.length))];
              chosen.push(pick.idx);
              while (chosen.length < 3) {
                const pool = [1,2,3,4,5,6,9,10,13,14,15,16,25,26];
                chosen.push(pool[Math.floor(Math.random() * pool.length)]);
              }
            }
          }

          if (chosen.length < 3) {
            const occ = filled / 64;
            const assistChance = urgentBomb ? 0.96 : (occ > 0.52 ? 0.90 : (filled <= 26 ? 0.85 : (state.mode === 'level' ? 0.74 : 0.62)));
            while (chosen.length < 3) {
              const slot = chosen.length, cand = evaluateShapesOnMask(mask, prioR, prioC);
              if (!cand.length) { chosen.push(Math.floor(Math.random() * SHAPES.length)); continue; }
              cand.sort((a, b) => b.bestScore - a.bestScore);
              const help = (slot === 0 && Math.random() < assistChance) || (slot === 1 && (occ > 0.44 || filled <= 24 || urgentBomb) && Math.random() < 0.75) || (slot === 2 && (occ > 0.56 || countMask(mask) <= 14));
              let pick;
              if (help && cand[0].bestRem === 0) pick = cand[0];
              else if (help && cand[0].bestClears > 0) { const top = cand.filter(x => x.bestClears > 0).slice(0, 3); pick = top[Math.floor(Math.random() * top.length)]; }
              else if (help) { const top = cand.slice(0, Math.min(6, cand.length)); pick = top[Math.floor(Math.random() * top.length)]; }
              else { const nat = cand.filter(x => x.cells >= 2 && x.cells <= 6); const pool = nat.length >= 4 ? nat : cand; pick = pool[Math.floor(Math.random() * pool.length)]; }
              chosen.push(pick.idx);
              if (pick.bestMove) applyMoveToMask(mask, SHAPES[pick.idx], pick.bestMove[0], pick.bestMove[1]);
            }
          }

          for (let i = 2; i > 0; i--) { const j = Math.floor(Math.random() * (i + 1)); [chosen[i], chosen[j]] = [chosen[j], chosen[i]]; }
          state.tray = chosen.map(idx => ({ shape: SHAPES[idx], color: 1 + Math.floor(Math.random() * 6) }));
          state.trayAnim = [-0.10, -0.24, -0.38];
          if (playSound) sfx.newTray();
        }

        function findSmartPlacement(shape, leftX, topY) {
          const ec = (leftX - (layout.boardX + layout.pad)) / layout.step, er = (topY - (layout.boardY + layout.pad)) / layout.step;
          const rc = Math.round(ec), rr = Math.round(er);
          if (canPlace(shape, rr, rc)) return [rr, rc];
          let best = null, bestD = 0.5;
          for (let dr = -1; dr <= 1; dr++) for (let dc = -1; dc <= 1; dc++) {
            const nr = rr + dr, nc = rc + dc;
            if (canPlace(shape, nr, nc)) { const d = Math.hypot(nr - er, nc - ec); if (d < bestD) { bestD = d; best = [nr, nc]; } }
          }
          return best;
        }

        function computePreviewClears(shape, row, col) {
          const rows = [], cols = [];
          for (let r = 0; r < GRID; r++) {
            let full = true;
            for (let c = 0; c < GRID; c++) { const inS = r >= row && r < row + shape.length && c >= col && c < col + shape[0].length && shape[r - row][c - col]; if (!state.board[r][c] && !inS) { full = false; break; } }
            if (full) rows.push(r);
          }
          for (let c = 0; c < GRID; c++) {
            let full = true;
            for (let r = 0; r < GRID; r++) { const inS = r >= row && r < row + shape.length && c >= col && c < col + shape[0].length && shape[r - row][c - col]; if (!state.board[r][c] && !inS) { full = false; break; } }
            if (full) cols.push(c);
          }
          return { rows, cols };
        }

        /* ================= ХОД И ОЧИСТКА ЛИНИЙ ================= */
        function placePiece(slotIndex, piece, row, col) {
          let placed = 0, origR = 0, origC = 0;
          const placedCoords = [];
          for (let r = 0; r < piece.shape.length; r++) for (let c = 0; c < piece.shape[r].length; c++) {
            if (!piece.shape[r][c]) continue;
            const br = row + r, bc = col + c;
            state.board[br][bc] = { color: piece.color, gem: false, ice: false, armor: 0, bomb: 0, phase: Math.random() * 6.28 };
            cellPop[br][bc] = 1; cellShadow[br][bc] = 1;
            placed++; origR += br; origC += bc; placedCoords.push([br, bc]);
            const [cx, cy] = cellCenter(br, bc);
            spawnParticle(cx + (Math.random() - 0.5) * 18, cy + layout.cellSize * 0.35, BLOCK_PAL[piece.color].top, 0.42, false);
            for (let nr = Math.max(0, br - 1); nr <= Math.min(GRID - 1, br + 1); nr++)
              for (let nc = Math.max(0, bc - 1); nc <= Math.min(GRID - 1, bc + 1); nc++)
                if (nr !== br || nc !== bc) cellRipple[nr][nc] = Math.max(cellRipple[nr][nc], 0.9);
          }
          origR /= placed; origC /= placed;
          state.tray[slotIndex] = null; state.score += placed * 10; state.totalMoves++;
          boardKickY = 4.2; sfx.place(placed);

          const fullRows = [], fullCols = [];
          for (let r = 0; r < GRID; r++) if (state.board[r].every(Boolean)) fullRows.push(r);
          for (let c = 0; c < GRID; c++) if (state.board.every(arr => arr[c])) fullCols.push(c);
          const totalLines = fullRows.length + fullCols.length;
          let explodedBomb = false;

          if (totalLines > 0) {
            state.combo++; state.movesSinceClear = 0; state.linesCleared += totalLines;
            save.stats.totalLines += totalLines;
            if (totalLines >= 2) save.stats.multiClears++;
            if (totalLines >= 3) save.stats.tripleClears++;
            if (state.combo > save.stats.maxCombo) save.stats.maxCombo = state.combo;

            fullRows.forEach(r => { const [, cy] = cellCenter(r, 0); lineBeams.push({ x: layout.boardX + layout.pad, y: cy - layout.cellSize * 0.5, w: layout.boardSize - layout.pad * 2, h: layout.cellSize, life: 1, horiz: true }); });
            fullCols.forEach(c => { const [cx] = cellCenter(0, c); lineBeams.push({ x: cx - layout.cellSize * 0.5, y: layout.boardY + layout.pad, w: layout.cellSize, h: layout.boardSize - layout.pad * 2, life: 1, horiz: false }); });

            const seen = new Uint8Array(64);
            let sumX = 0, sumY = 0, hitCount = 0, iceHit = false, armorHit = false, bombHit = false;
            const proc = (r, c) => {
              const id = r * GRID + c; if (seen[id]) return; seen[id] = 1;
              const cell = state.board[r][c]; if (!cell) return;
              const [cx, cy] = cellCenter(r, c); sumX += cx; sumY += cy; hitCount++;
              const delay = Math.hypot(r - origR, c - origC) * 0.02;
              if (cell.ice) {
                cell.ice = false; state.iceBroken++; save.stats.totalIce++; iceHit = true; cellPop[r][c] = 1;
                clearingCells.push({ cx, cy, color: cell.color, delay, t: 0, popped: false, isIceCrack: true });
              } else if (cell.armor > 1) {
                cell.armor--; armorHit = true; cellPop[r][c] = 1;
                burstShards(cx, cy, cell.color, 6, false);
              } else {
                if (cell.armor === 1) { cell.armor = 0; state.armorBroken++; save.stats.totalArmor++; }
                if (cell.gem) {
                  state.gemsCollected++; save.stats.totalGems++;
                  const card = document.getElementById('hud-goals-card');
                  const rect = card ? card.getBoundingClientRect() : { left: 100, top: 200, width: 120, height: 60 };
                  flyingGems.push({ sx: cx, sy: cy, tx: rect.left + rect.width * 0.5, ty: rect.top + rect.height * 0.5, cx: (cx + rect.left) * 0.5 - 40, cy: Math.min(cy, rect.top) - 90, t: -delay * 2 });
                }
                if (cell.bomb > 0) {
                  state.bombsDefused++; save.stats.totalBombs++; state.score += 250; bombHit = true;
                  shockwaves.push({ x: cx, y: cy, r: 8, maxR: layout.cellSize * 2.2, life: 1, color: '#fbbf24' });
                  addFloatText(cx, cy - 16, '+250', '#fde047', 22, false);
                }
                clearingCells.push({ cx, cy, color: cell.color, delay, t: 0, popped: false, isIceCrack: false });
                state.board[r][c] = null;
              }
            };

            fullRows.forEach(r => { for (let c = 0; c < GRID; c++) proc(r, c); });
            fullCols.forEach(c => { for (let r = 0; r < GRID; r++) proc(r, c); });

            const bonus = totalLines * totalLines * 100 * Math.max(1, state.combo);
            state.score += bonus;

            if (state.mode === 'blitz') {
              const addSec = totalLines * 3 + (totalLines > 1 ? 2 : 0);
              state.timeLeft = Math.min(99, state.timeLeft + addSec);
              addFloatText(W * 0.5 + 95, 58, `+${addSec}с`, '#34d399', 20, false);
            }

            sfx.legoBreak(totalLines, state.combo - 1);
            if (iceHit) sfx.ice();
            if (armorHit) sfx.armor();
            if (bombHit) sfx.defuse();
            screenShake = Math.min(12, 3.2 + totalLines * 2.4 + state.combo);

            if (hitCount > 0) {
              const ax = sumX / hitCount, ay = sumY / hitCount;
              shockwaves.push({ x: ax, y: ay, r: 16, maxR: layout.boardSize * 0.52, life: 1, color: state.combo >= 2 ? '#fbbf24' : currentTheme.accent });
              addFloatText(ax, ay - 6, `+${bonus}`, '#ffffff', 26, false);
            }

            if (totalLines >= 3) addFloatText(W / 2, layout.boardY + layout.boardSize * 0.38, 'УЛЬТРА-ВЗРЫВ!', '#fb7185', 40, true);
            else if (totalLines === 2) addFloatText(W / 2, layout.boardY + layout.boardSize * 0.38, 'ДВОЙНОЙ УДАР!', currentTheme.accent, 36, true);
            else if (state.combo >= 2) addFloatText(W / 2, layout.boardY + layout.boardSize * 0.38, `COMBO ×${state.combo}`, '#fbbf24', 36, true);

            if (state.board.every(arr => arr.every(c => c === null))) {
              state.score += 500; save.stats.allClears++; save.worldIndex = (save.worldIndex + 1) % WORLD_THEMES.length; persist();
              applyWorldTheme(save.worldIndex, true); sfx.allClear(); screenShake = 13;
              shockwaves.push({ x: layout.boardX + layout.boardSize * 0.5, y: layout.boardY + layout.boardSize * 0.5, r: 20, maxR: layout.boardSize * 0.9, life: 1, color: currentTheme.accent });
              addFloatText(W / 2, layout.boardY + layout.boardSize * 0.45, 'ПОЛЕ ЧИСТОЕ! +500', '#34d399', 34, true);
              addFloatText(W / 2, layout.boardY + layout.boardSize * 0.56, `НОВЫЙ СТИЛЬ: ${currentTheme.name.toUpperCase()}`, currentTheme.accent, 22, true);
            }
          } else {
            state.movesSinceClear++;
            if (state.movesSinceClear >= 3) state.combo = 0;
          }

          let urgentTick = false;
          for (let r = 0; r < GRID; r++) for (let c = 0; c < GRID; c++) {
            const cell = state.board[r][c];
            if (cell && cell.bomb > 0) {
              cell.bomb--;
              if (cell.bomb <= 0) {
                explodedBomb = true; const [cx, cy] = cellCenter(r, c);
                spawnBombExplosion(cx, cy); state.board[r][c] = null;
              } else if (cell.bomb <= 3) urgentTick = true;
            }
          }
          if (urgentTick && !explodedBomb) sfx.bombTick();

          if (explodedBomb) {
            sfx.boom(); screenShake = 24; bombFlash = 1; state.gameOver = true; updateRecordsAndHUD(true);
            const tok = runToken; setTimeout(() => { if (tok === runToken) handleGameOver('bomb'); }, 750); return;
          }

          const bombInt = state.mode === 'bombs' ? 4 : (state.levelObj && state.levelObj.bombSpawn ? state.levelObj.bombSpawn : 0);
          if (bombInt > 0 && state.totalMoves % bombInt === 0) spawnNewBomb(placedCoords);

          if (state.mode === 'endless' && state.totalMoves > 0 && state.totalMoves % 5 === 0) {
            triggerEndlessRandomEvent();
          }

          if (state.tray.every(p => p === null)) spawnTray(true);

          updateRecordsAndHUD(true);
          checkAchievements();

          if (state.mode === 'level' && checkVictory()) {
            state.gameOver = true; const tok = runToken; setTimeout(() => { if (tok === runToken) handleVictory(); }, 420); return;
          }
          if (!state.tray.some(p => p && canPlaceAnywhere(p.shape))) {
            state.gameOver = true; const tok = runToken; setTimeout(() => { if (tok === runToken) handleGameOver('nomoves'); }, 420);
          }
        }

        function spawnNewBomb(prefer) {
          let cur = 0; const cand = [];
          for (let r = 0; r < GRID; r++) for (let c = 0; c < GRID; c++) {
            const cell = state.board[r][c]; if (!cell) continue;
            if (cell.bomb > 0) cur++; else if (!cell.gem && !cell.ice && cell.armor <= 0) cand.push([r, c]);
          }
          if (cur >= (state.mode === 'bombs' ? 3 : 2) || !cand.length) return;
          const fresh = prefer.filter(([r, c]) => state.board[r][c] && !state.board[r][c].bomb && !state.board[r][c].gem && !state.board[r][c].ice && state.board[r][c].armor <= 0);
          const pool = fresh.length ? fresh : cand, [br, bc] = pool[Math.floor(Math.random() * pool.length)];
          state.board[br][bc].bomb = state.mode === 'bombs' ? Math.max(7, 10 - Math.floor(state.bombsDefused / 4)) : 10;
          cellPop[br][bc] = 1;
        }

        function checkVictory() {
          const g = state.levelObj.goal;
          if (g.score && state.score < g.score) return false;
          if (g.gems && state.gemsCollected < g.gems) return false;
          if (g.ice && state.iceBroken < g.ice) return false;
          if (g.armor && state.armorBroken < g.armor) return false;
          if (g.lines && state.linesCleared < g.lines) return false;
          if (g.bombs && state.bombsDefused < g.bombs) return false;
          return true;
        }

        function updateRecordsAndHUD(bumped) {
          if (state.score > save.bestSingleMatch) save.bestSingleMatch = state.score;
          if (state.mode === 'endless' && state.score > save.bestEndless) save.bestEndless = state.score;
          if (state.mode === 'blitz' && state.score > save.bestBlitz) save.bestBlitz = state.score;
          if (state.mode === 'bombs' && state.score > save.bestBombs) save.bestBombs = state.score;
          persist(); updateHUD(bumped);
        }

        /* ================= УПРАВЛЕНИЕ ПЕРЕТАСКИВАНИЕМ ================= */
        canvas.addEventListener('pointerdown', (e) => {
          if (activeScreen !== 'game' || state.gameOver || state.paused || e.button === 2) return;
          const px = e.clientX, py = e.clientY;
          if (py >= layout.dockY - 12 && py <= layout.dockY + layout.dockH + 22 && px >= layout.dockX - 10 && px <= layout.dockX + layout.dockW + 10) {
            const idx = Math.max(0, Math.min(2, Math.floor((px - layout.dockX) / (layout.dockW / 3))));
            const piece = state.tray[idx]; if (!piece || !canPlaceAnywhere(piece.shape)) return;
            e.preventDefault(); ensureAudio(); sfx.pick();
            const touchOffset = e.pointerType === 'touch' ? 78 : 0;
            drag = { index: idx, piece, x: px, y: py - touchOffset, tx: px, ty: py - touchOffset, vx: 0, tilt: 0, scale: layout.miniCell / layout.cellSize, touchOffset, targetRow: null, targetCol: null, previewRows: [], previewCols: [], trailAcc: 0 };
            canvas.setPointerCapture(e.pointerId); updateDragTarget();
          }
        });

        function updateDragTarget() {
          if (!drag) return;
          const rows = drag.piece.shape.length, cols = drag.piece.shape[0].length;
          const pw = cols * layout.cellSize + (cols - 1) * layout.gap, ph = rows * layout.cellSize + (rows - 1) * layout.gap;
          const found = findSmartPlacement(drag.piece.shape, drag.tx - pw * 0.5, drag.ty - ph * 0.5);
          if (found) {
            drag.targetRow = found[0]; drag.targetCol = found[1];
            const cl = computePreviewClears(drag.piece.shape, found[0], found[1]);
            drag.previewRows = cl.rows; drag.previewCols = cl.cols;
          } else { drag.targetRow = null; drag.targetCol = null; drag.previewRows = []; drag.previewCols = []; }
        }

        canvas.addEventListener('pointermove', (e) => {
          if (!drag) return; e.preventDefault();
          const nx = e.clientX, ny = e.clientY - drag.touchOffset;
          drag.vx = nx - drag.tx; drag.tx = nx; drag.ty = ny; updateDragTarget();
        });

        function releaseDrag(e) {
          if (!drag) return;
          try { canvas.releasePointerCapture(e.pointerId); } catch (_) {}
          const d = drag; drag = null;
          if (d.targetRow !== null && d.targetCol !== null && canPlace(d.piece.shape, d.targetRow, d.targetCol)) placePiece(d.index, d.piece, d.targetRow, d.targetCol);
          else { sfx.ret(); const [sx, sy] = layout.slotCenters[d.index]; returningPiece = { index: d.index, piece: d.piece, sx: d.x, sy: d.y, tx: sx, ty: sy, t: 0 }; }
        }
        canvas.addEventListener('pointerup', releaseDrag);
        canvas.addEventListener('pointercancel', releaseDrag);

        /* ================= ОТРИСОВКА СЦЕНЫ И 3D LEGO-БЛОКОВ ================= */
        function drawPieceAt(piece, cx, cy, cellSz, gapSz, alpha = 1, variant = 'normal', angle = 0) {
          const rows = piece.shape.length, cols = piece.shape[0].length, step = cellSz + gapSz;
          const tw = cols * cellSz + (cols - 1) * gapSz, th = rows * cellSz + (rows - 1) * gapSz;
          const sp = getBlockSprite(piece.color, cellSz, dpr, variant), sw = sp.canvas.width / dpr, sh = sp.canvas.height / dpr;
          ctx.save(); ctx.globalAlpha = alpha; ctx.translate(cx, cy);
          if (angle !== 0) ctx.rotate(angle);
          const ox = -tw * 0.5, oy = -th * 0.5;
          for (let r = 0; r < rows; r++) for (let c = 0; c < cols; c++) {
            if (!piece.shape[r][c]) continue;
            ctx.drawImage(sp.canvas, ox + c * step - sp.pad, oy + r * step - sp.pad - sp.studH * 0.5, sw, sh);
          }
          ctx.restore();
        }

        function drawSoftShadowGroup(piece, cx, cy, cellSz, gapSz, offX, offY, opacity, mode, angle) {
          const rows = piece.shape.length, cols = piece.shape[0].length, step = cellSz + gapSz;
          const tw = cols * cellSz + (cols - 1) * gapSz, th = rows * cellSz + (rows - 1) * gapSz;
          const blob = getSoftBlockShadow(cellSz, dpr, mode), bw = blob.canvas.width / dpr, bh = blob.canvas.height / dpr;
          ctx.save(); ctx.globalAlpha = opacity; ctx.translate(cx + offX, cy + offY);
          if (angle !== 0) ctx.rotate(angle);
          const ox = -tw * 0.5, oy = -th * 0.5;
          for (let r = 0; r < rows; r++) for (let c = 0; c < cols; c++) {
            if (!piece.shape[r][c]) continue;
            ctx.drawImage(blob.canvas, ox + c * step + cellSz * 0.5 - bw * 0.5, oy + r * step + cellSz * 0.5 - bh * 0.5, bw, bh);
          }
          ctx.restore();
        }

        function drawDraggedPieceWithDynamicLight(d) {
          const cs = layout.cellSize, curCell = cs * d.scale, gapSz = layout.gap * d.scale;
          const rows = d.piece.shape.length, cols = d.piece.shape[0].length, step = curCell + gapSz;
          const tw = cols * curCell + (cols - 1) * gapSz, th = rows * curCell + (rows - 1) * gapSz;

          const lightX = W * LIGHT_POS.x, lightY = H * LIGHT_POS.y;
          const dxL = d.x - lightX, dyL = d.y - lightY, lenL = Math.hypot(dxL, dyL) || 1;
          const dirX = dxL / lenL, dirY = dyL / lenL;
          const nearDrop = d.targetRow !== null, lift = nearDrop ? 0.55 : 1.0;

          const shX = (dirX * 16 + SHADOW_OFFSET.x * 12) * lift, shY = (dirY * 16 + SHADOW_OFFSET.y * 16) * lift;
          drawSoftShadowGroup(d.piece, d.x, d.y, curCell * (nearDrop ? 1.0 : 1.08), gapSz, shX, shY, nearDrop ? 0.92 : 0.78, 'drag', d.tilt);
          drawPieceAt(d.piece, d.x, d.y, curCell, gapSz, 1, 'normal', d.tilt);

          const r = Math.max(3, curCell * 0.13);
          ctx.save(); ctx.translate(d.x, d.y);
          if (d.tilt !== 0) ctx.rotate(d.tilt);
          const ox = -tw * 0.5, oy = -th * 0.5;
          for (let rr = 0; rr < rows; rr++) for (let cc = 0; cc < cols; cc++) {
            if (!d.piece.shape[rr][cc]) continue;
            const bx = ox + cc * step, by = oy + rr * step;
            roundRectPath(ctx, bx, by, curCell, curCell, r);
            const gLight = ctx.createLinearGradient(bx + curCell * (0.5 - dirX * 0.45), by + curCell * (0.5 - dirY * 0.45), bx + curCell * (0.5 + dirX * 0.45), by + curCell * (0.5 + dirY * 0.45));
            gLight.addColorStop(0, 'rgba(255, 255, 255, 0.28)'); gLight.addColorStop(0.5, 'rgba(255, 255, 255, 0)'); gLight.addColorStop(1, 'rgba(0, 0, 0, 0.22)');
            ctx.fillStyle = gLight; ctx.fill();
          }
          ctx.restore();
        }

        function drawGameScene(dt, time) {
          ctx.save();
          let offX = 0, offY = 0;
          if (screenShake > 0.12) { offX = (Math.random() - 0.5) * screenShake; offY = (Math.random() - 0.5) * screenShake; screenShake *= Math.pow(0.0008, dt); } else screenShake = 0;
          if (Math.abs(boardKickY) > 0.05) { offY += boardKickY; boardKickY *= Math.pow(0.0001, dt); } else boardKickY = 0;
          if (offX !== 0 || offY !== 0) ctx.translate(offX, offY);

          const { boardX: bx, boardY: by, boardSize: bs, pad, cellSize: cs, step, gap } = layout;
          if (state.combo >= 2) {
            roundRectPath(ctx, bx - 11, by - 11, bs + 22, bs + 22, 27);
            ctx.fillStyle = `rgba(251, 191, 36, ${0.11 + 0.05 * Math.sin(time * 7)})`; ctx.fill();
          }
          ctx.drawImage(boardBgCache, bx - 16, by - 16, boardBgCache.width / dpr, boardBgCache.height / dpr);

          for (let r = 0; r < GRID; r++) for (let c = 0; c < GRID; c++) {
            const rip = cellRipple[r][c];
            if (rip > 0.01) { cellRipple[r][c] = Math.max(0, rip - dt * 4.5); ctx.fillStyle = `rgba(255, 255, 255, ${rip * 0.14})`; ctx.fillRect(bx + pad + c * step + 2, by + pad + r * step + 2, cs - 4, cs - 4); }
          }

          hintR.fill(0); hintC.fill(0);
          const cellR = Math.max(4, cs * 0.16);
          if (drag && (drag.previewRows.length || drag.previewCols.length)) {
            const pulse = 0.5 + 0.5 * Math.sin(time * 12);
            ctx.fillStyle = currentTheme.hintFill; ctx.strokeStyle = currentTheme.hintStroke; ctx.lineWidth = 2;
            for (const r of drag.previewRows) { hintR[r] = 1; roundRectPath(ctx, bx + pad - 2, by + pad + r * step - 2, bs - pad * 2 + 4, cs + 4, cellR + 2); ctx.fill(); ctx.globalAlpha = 0.55 + pulse * 0.4; ctx.stroke(); ctx.globalAlpha = 1; }
            for (const c of drag.previewCols) { hintC[c] = 1; roundRectPath(ctx, bx + pad + c * step - 2, by + pad - 2, cs + 4, bs - pad * 2 + 4, cellR + 2); ctx.fill(); ctx.globalAlpha = 0.55 + pulse * 0.4; ctx.stroke(); ctx.globalAlpha = 1; }
          }

          if (drag && drag.targetRow !== null) {
            const sp = getBlockSprite(drag.piece.color, cs, dpr, 'normal'), sw = sp.canvas.width / dpr, sh = sp.canvas.height / dpr;
            ctx.globalAlpha = 0.42;
            for (let r = 0; r < drag.piece.shape.length; r++) for (let c = 0; c < drag.piece.shape[r].length; c++) {
              if (!drag.piece.shape[r][c]) continue;
              ctx.drawImage(sp.canvas, bx + pad + (drag.targetCol + c) * step - sp.pad, by + pad + (drag.targetRow + r) * step - sp.pad - sp.studH * 0.5, sw, sh);
            }
            ctx.globalAlpha = 1;
          }

          const blob = getSoftBlockShadow(cs, dpr, 'board'), bw = blob.canvas.width / dpr, bh = blob.canvas.height / dpr;
          for (let r = 0; r < GRID; r++) for (let c = 0; c < GRID; c++) {
            const cell = state.board[r][c]; if (!cell) continue;
            const [cx, cy] = cellCenter(r, c);
            if (cellShadow[r][c] > 0) cellShadow[r][c] = Math.max(0, cellShadow[r][c] - dt * 2.4);
            const liftOff = cellShadow[r][c] * 7;
            ctx.save(); ctx.globalAlpha = 0.85;
            ctx.drawImage(blob.canvas, cx + SHADOW_OFFSET.x * (6 + liftOff) - bw * 0.5, cy + SHADOW_OFFSET.y * (8 + liftOff) - bh * 0.5, bw, bh);
            ctx.restore();
          }

          const iceSp = getIceSprite(cs, dpr), iceW = iceSp.canvas.width / dpr, iceH = iceSp.canvas.height / dpr;
          const armSp = getArmorSprite(cs, dpr), armW = armSp.canvas.width / dpr, armH = armSp.canvas.height / dpr;
          for (let r = 0; r < GRID; r++) for (let c = 0; c < GRID; c++) {
            const cell = state.board[r][c]; if (!cell) continue;
            const [cx, cy] = cellCenter(r, c), sp = getBlockSprite(cell.color, cs, dpr, (hintR[r] || hintC[c]) ? 'flash' : 'normal');
            const sw = sp.canvas.width / dpr, sh = sp.canvas.height / dpr;
            let sx = 1, sy = 1;
            if (cellPop[r][c] > 0) { cellPop[r][c] = Math.max(0, cellPop[r][c] - dt * 5.8); const t = 1 - cellPop[r][c], b = Math.sin(t * Math.PI * 1.4) * (1 - t) * 0.22; sx = 1 + b; sy = 1 - b * 0.85; }
            ctx.save(); ctx.translate(cx, cy); if (sx !== 1 || sy !== 1) ctx.scale(sx, sy);
            ctx.drawImage(sp.canvas, -cs * 0.5 - sp.pad, -cs * 0.5 - sp.pad - sp.studH * 0.5, sw, sh);
            if (cell.armor > 0) ctx.drawImage(armSp.canvas, -cs * 0.5 - armSp.pad, -cs * 0.5 - armSp.pad, armW, armH);
            if (cell.ice) ctx.drawImage(iceSp.canvas, -cs * 0.5 - iceSp.pad, -cs * 0.5 - iceSp.pad, iceW, iceH);
            if (cell.gem) drawCrystal3D(ctx, 0, -1, cs * 0.34, time, cell.phase);
            if (cell.bomb > 0) drawBomb3D(ctx, 0, -1, cs, cell.bomb, time);
            ctx.restore();
          }

          for (let i = clearingCells.length - 1; i >= 0; i--) {
            const cc = clearingCells[i];
            if (cc.delay > 0) {
              cc.delay -= dt;
              if (!cc.isIceCrack) { const sp = getBlockSprite(cc.color, cs, dpr, 'flash'); ctx.drawImage(sp.canvas, cc.cx - cs * 0.5 - sp.pad, cc.cy - cs * 0.5 - sp.pad - sp.studH * 0.5, sp.canvas.width / dpr, sp.canvas.height / dpr); }
              continue;
            }
            if (!cc.popped) { cc.popped = true; burstShards(cc.cx, cc.cy, cc.color, 6, cc.isIceCrack); }
            cc.t += dt * 6.8; if (cc.t >= 1) { clearingCells.splice(i, 1); continue; }
            if (!cc.isIceCrack) {
              const p = cc.t, sc = p < 0.26 ? (1 + (p / 0.26) * 0.16) : (1.16 * (1 - (p - 0.26) / 0.74)), sp = getBlockSprite(cc.color, cs, dpr, 'flash');
              ctx.save(); ctx.globalAlpha = 1 - p; ctx.translate(cc.cx, cc.cy); ctx.rotate(p * 0.35); ctx.scale(Math.max(0.05, sc), Math.max(0.05, sc));
              ctx.drawImage(sp.canvas, -cs * 0.5 - sp.pad, -cs * 0.5 - sp.pad - sp.studH * 0.5, sp.canvas.width / dpr, sp.canvas.height / dpr); ctx.restore();
            }
          }

          for (let i = iceShards.length - 1; i >= 0; i--) {
            const s = iceShards[i]; s.life -= dt * 1.65;
            if (s.life <= 0) { iceShards.splice(i, 1); continue; }
            s.x += s.vx * dt; s.y += s.vy * dt; s.vy += 420 * dt; s.rot += s.vrot * dt;
            ctx.save(); ctx.globalAlpha = Math.min(1, s.life * 1.3); ctx.translate(s.x, s.y); ctx.rotate(s.rot);
            const sz = s.size;
            ctx.beginPath(); ctx.moveTo(-sz * 0.7, -sz * 0.4); ctx.lineTo(sz * 0.8, -sz * 0.2); ctx.lineTo(sz * 0.3, sz * 0.7); ctx.lineTo(-sz * 0.5, sz * 0.4); ctx.closePath();
            ctx.fillStyle = 'rgba(186, 240, 255, 0.88)'; ctx.fill(); ctx.strokeStyle = 'rgba(255, 255, 255, 0.95)'; ctx.lineWidth = 1.2; ctx.stroke();
            ctx.restore();
          }

          const { dockX: dx, dockY: dy, miniCell } = layout;
          ctx.drawImage(dockBgCache, dx - 4, dy - 4, dockBgCache.width / dpr, dockBgCache.height / dpr);

          for (let i = 0; i < 3; i++) {
            const piece = state.tray[i]; if (!piece || (drag && drag.index === i) || (returningPiece && returningPiece.index === i)) continue;
            if (state.trayAnim[i] < 1) state.trayAnim[i] = Math.min(1, state.trayAnim[i] + dt * 4.8);
            const t = Math.max(0, state.trayAnim[i]), ease = t < 1 ? (1 + 2.1 * Math.pow(t - 1, 3) + 1.1 * Math.pow(t - 1, 2)) : 1;
            const maxDim = Math.max(piece.shape.length, piece.shape[0].length), fit = maxDim === 5 ? 0.78 : (maxDim === 4 ? 0.88 : 1);
            const sz = Math.max(8, miniCell * fit * (0.45 + 0.55 * ease)), [scx, scy] = layout.slotCenters[i];
            drawPieceAt(piece, scx, scy + (1 - Math.min(1, t)) * 22, sz, Math.max(2.5, sz * 0.15), Math.min(1, t * 1.4), canPlaceAnywhere(piece.shape) ? 'normal' : 'dim', 0);
          }

          if (returningPiece) {
            returningPiece.t += dt * 6.5;
            if (returningPiece.t >= 1) returningPiece = null;
            else {
              const e = 1 - Math.pow(1 - returningPiece.t, 3), sz = cs + (miniCell - cs) * e;
              drawPieceAt(returningPiece.piece, returningPiece.sx + (returningPiece.tx - returningPiece.sx) * e, returningPiece.sy + (returningPiece.ty - returningPiece.sy) * e, sz, gap * (sz / cs), 1, 'normal', 0);
            }
          }

          if (drag) {
            const lerp = Math.min(1, dt * 28);
            drag.x += (drag.tx - drag.x) * lerp; drag.y += (drag.ty - drag.y) * lerp; drag.scale += (1 - drag.scale) * Math.min(1, dt * 20);
            drag.tilt += (Math.max(-0.14, Math.min(0.14, drag.vx * 0.008)) - drag.tilt) * Math.min(1, dt * 16); drag.vx *= Math.pow(0.01, dt);
            drag.trailAcc += Math.abs(drag.vx);
            if (drag.trailAcc > 42) { drag.trailAcc = 0; spawnParticle(drag.x + (Math.random() - 0.5) * 28, drag.y + (Math.random() - 0.5) * 28, BLOCK_PAL[drag.piece.color].top, 0.28, false); }
            drawDraggedPieceWithDynamicLight(drag);
          }

          if (lineBeams.length) {
            ctx.save(); ctx.globalCompositeOperation = 'lighter'; ctx.fillStyle = currentTheme.beam;
            for (let i = lineBeams.length - 1; i >= 0; i--) {
              const b = lineBeams[i]; b.life -= dt * 4; if (b.life <= 0) { lineBeams.splice(i, 1); continue; }
              ctx.globalAlpha = b.life * 0.6;
              if (b.horiz) ctx.fillRect(b.x, b.y + b.h * (1 - b.life) * 0.35, b.w, b.h * (0.3 + b.life * 0.7));
              else ctx.fillRect(b.x + b.w * (1 - b.life) * 0.35, b.y, b.w * (0.3 + b.life * 0.7), b.h);
            }
            ctx.restore();
          }

          for (let i = explosions.length - 1; i >= 0; i--) {
            const ex = explosions[i]; ex.t += dt / ex.dur; if (ex.t >= 1) { explosions.splice(i, 1); continue; }
            const p = ex.t, r = ex.maxR * Math.pow(p, 0.55);
            ctx.save(); ctx.globalCompositeOperation = 'lighter';
            const fireGrad = ctx.createRadialGradient(ex.x, ex.y, r * 0.05, ex.x, ex.y, r);
            fireGrad.addColorStop(0, `rgba(255, 255, 220, ${(1 - p) * 0.95})`);
            fireGrad.addColorStop(0.32, `rgba(255, 165, 45, ${(1 - p) * 0.85})`);
            fireGrad.addColorStop(0.65, `rgba(239, 68, 68, ${(1 - p) * 0.6})`);
            fireGrad.addColorStop(1, 'rgba(0, 0, 0, 0)');
            ctx.fillStyle = fireGrad; ctx.beginPath(); ctx.arc(ex.x, ex.y, r, 0, 6.283); ctx.fill(); ctx.restore();
          }

          for (let i = shockwaves.length - 1; i >= 0; i--) {
            const sw = shockwaves[i]; sw.life -= dt * 2.6; if (sw.life <= 0) { shockwaves.splice(i, 1); continue; }
            ctx.globalAlpha = sw.life * 0.6; ctx.strokeStyle = sw.color; ctx.lineWidth = 2 + sw.life * 4;
            ctx.beginPath(); ctx.arc(sw.x, sw.y, sw.r + (sw.maxR - sw.r) * (1 - sw.life * sw.life), 0, 6.283); ctx.stroke();
          }
          ctx.globalAlpha = 1;

          for (let i = 0; i < MAX_P; i++) {
            const p = pPool[i]; if (!p.active) continue;
            p.life -= p.decay * dt; if (p.life <= 0) { p.active = false; continue; }
            p.x += p.vx * dt; p.y += p.vy * dt; p.vy += 620 * dt; p.vx *= Math.pow(0.45, dt); p.rot += p.vrot * dt;
            const sz = p.size * (0.3 + p.life * 0.7);
            ctx.save(); ctx.globalAlpha = Math.min(1, p.life * 1.2); ctx.translate(p.x, p.y); ctx.rotate(p.rot); ctx.fillStyle = p.color;
            if (p.shard) { ctx.beginPath(); ctx.moveTo(0, -sz); ctx.lineTo(sz * 0.58, 0); ctx.lineTo(0, sz); ctx.lineTo(-sz * 0.58, 0); ctx.closePath(); ctx.fill(); }
            else ctx.fillRect(-sz * 0.5, -sz * 0.5, sz, sz);
            ctx.restore();
          }

          for (let i = flyingGems.length - 1; i >= 0; i--) {
            const fg = flyingGems[i]; fg.t += dt * 1.95; if (fg.t < 0) continue;
            if (fg.t >= 1) { flyingGems.splice(i, 1); sfx.gem(); const el = document.querySelector('[data-goal="gems"]'); if (el) { el.classList.add('pulse'); setTimeout(() => el.classList.remove('pulse'), 200); } continue; }
            const t = fg.t, inv = 1 - t;
            drawCrystal3D(ctx, inv * inv * fg.sx + 2 * inv * t * fg.cx + t * t * fg.tx, inv * inv * fg.sy + 2 * inv * t * fg.cy + t * t * fg.ty, 14 * (1 - t * 0.25), time * 3.2, i);
          }

          for (let i = floatingTexts.length - 1; i >= 0; i--) {
            const ft = floatingTexts[i]; ft.life -= dt / ft.maxLife; if (ft.life <= 0) { floatingTexts.splice(i, 1); continue; }
            const p = 1 - ft.life, sc = p < 0.16 ? (0.55 + (p / 0.16) * 0.58) : (1.13 - (p - 0.16) * 0.16), al = p < 0.68 ? 1 : (1 - (p - 0.68) / 0.32);
            ctx.save(); ctx.globalAlpha = Math.max(0, al); ctx.translate(ft.x, ft.y - p * (ft.isBanner ? 54 : 42)); ctx.scale(sc, sc);
            ctx.font = `900 ${ft.size}px Inter, 'Segoe UI', sans-serif`; ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
            ctx.fillStyle = 'rgba(4, 8, 22, 0.85)'; ctx.fillText(ft.text, 0, 3); ctx.fillStyle = ft.color; ctx.fillText(ft.text, 0, 0); ctx.restore();
          }
          ctx.restore();
        }

        /* ================= 3D-ИНСПЕКТОР НА КАРТЕ ================= */
        const inspCanvas = document.getElementById('inspector-canvas');
        const inspCtx = inspCanvas.getContext('2d');
        function renderInspectorBoard(time) {
          const lvl = LEVELS.find(l => l.id === selectedLevelId) || LEVELS[0], c = inspCtx;
          c.clearRect(0, 0, 420, 420);
          const pad = 16, gap = 5, cs = (420 - pad * 2 - gap * 7) / 8, step = cs + gap;
          roundRectPath(c, 4, 4, 412, 412, 22); c.fillStyle = currentTheme.boardBg; c.fill(); c.strokeStyle = currentTheme.border; c.lineWidth = 2; c.stroke();
          for (let r = 0; r < 8; r++) for (let col = 0; col < 8; col++) { roundRectPath(c, pad + col * step, pad + r * step, cs, cs, 7); c.fillStyle = (r + col) % 2 === 0 ? currentTheme.cellA : currentTheme.cellB; c.fill(); }
          const iceSp = getIceSprite(cs, 1), armSp = getArmorSprite(cs, 1);
          for (const [r, col, colorId, type = ''] of lvl.preset) {
            const x = pad + col * step, y = pad + r * step, sp = getBlockSprite(colorId, cs, 1, 'normal');
            c.drawImage(sp.canvas, x - sp.pad, y - sp.pad - sp.studH * 0.5);
            if (type === 'armor') c.drawImage(armSp.canvas, x - armSp.pad, y - armSp.pad);
            if (type === 'ice') c.drawImage(iceSp.canvas, x - iceSp.pad, y - iceSp.pad);
            if (type === 'gem') drawCrystal3D(c, x + cs * 0.5, y + cs * 0.48, cs * 0.34, time, r * 0.8 + col * 0.6);
            if (type.startsWith('bomb')) drawBomb3D(c, x + cs * 0.5, y + cs * 0.48, cs, parseInt(type.split(':')[1], 10) || 9, time);
          }
        }

        /* ================= ГЛАВНЫЙ ЦИКЛ ================= */
        let lastTime = performance.now(), blitzTextCache = '', lastBlitzSec = 99;
        function loop(now) {
          requestAnimationFrame(loop);
          if (document.hidden) { lastTime = now; return; }
          const dt = Math.min(0.045, (now - lastTime) / 1000); lastTime = now;
          const time = now * 0.001;

          if (activeScreen === 'game' && state.mode === 'blitz' && !state.paused && !state.gameOver) {
            state.timeLeft = Math.max(0, state.timeLeft - dt);
            const sec = Math.ceil(state.timeLeft);
            if (sec !== lastBlitzSec) { lastBlitzSec = sec; if (sec <= 10 && sec > 0) sfx.blitzTick(); }
            const fmt = `${Math.floor(sec / 60)}:${String(sec % 60).padStart(2, '0')}`;
            if (fmt !== blitzTextCache) { blitzTextCache = fmt; const ex = document.getElementById('hud-extra'); ex.innerHTML = `${ICO.blitz}<span>${fmt}</span>`; ex.classList.toggle('urgent', state.timeLeft <= 15); }
            if (state.timeLeft <= 0) { state.gameOver = true; handleBlitzFinish(); }
          }

          ctx.save(); ctx.scale(dpr, dpr);
          drawGameBackdrop(dt, time, activeScreen === 'game');
          if (activeScreen === 'game') drawGameScene(dt, time);
          ctx.restore();

          if (activeScreen === 'menu') renderMenuArtworks(time);
          else if (activeScreen === 'levels') renderInspectorBoard(time);
        }

        /* ================= ЭКРАНЫ, КАРТА 50 УРОВНЕЙ И HUD ================= */
        function setScreen(name) {
          activeScreen = name;
          document.getElementById('ui-menu').classList.toggle('active', name === 'menu');
          document.getElementById('ui-levels').classList.toggle('active', name === 'levels');
          document.getElementById('ui-achievements').classList.toggle('active', name === 'achievements');
          document.getElementById('ui-game').classList.toggle('active', name === 'game');
          if (name === 'menu') updateMenuUI();
          if (name === 'levels') {
            selectedChapter = Math.min(5, Math.max(1, Math.ceil(selectedLevelId / 10)));
            renderCampaignMap();
          }
          if (name === 'achievements') renderAchievements();
        }
        const totalStars = () => Object.values(save.stars).reduce((a, b) => a + b, 0);

        function updateAudioButtonsUI() {
          const sIc = save.sound ? ICO.soundOn : ICO.soundOff;
          document.getElementById('ico-nav-sound').innerHTML = sIc;
          document.getElementById('label-sound-menu').textContent = save.sound ? 'Звук' : 'Выкл';
          document.getElementById('btn-sound-game').innerHTML = sIc;

          const mIc = save.music ? ICO.musicOn : ICO.musicOff;
          document.getElementById('ico-nav-music').innerHTML = mIc;
          document.getElementById('label-music-menu').textContent = save.music ? 'Музыка: Вкл' : 'Музыка: Выкл';
          document.getElementById('btn-music-menu').classList.toggle('music-on', save.music);
          document.getElementById('btn-music-game').innerHTML = mIc;
          document.getElementById('btn-music-game').style.color = save.music ? '#34d399' : '';
        }

        function toggleSound() { save.sound = !save.sound; persist(); updateAudioButtonsUI(); if (save.sound) sfx.click(); }
        function toggleMusic() {
          save.music = !save.music;
          persist();
          updateAudioButtonsUI();
          syncMusicLoop();
          sfx.click();
        }

        function updateMenuUI() {
          const done = Object.keys(save.stars).length, achCount = Object.keys(save.unlockedAch).length;
          document.getElementById('top-stars-pill').innerHTML = `${ICO.star}<span>${totalStars()} / ${LEVELS.length * 3}</span>`;
          document.getElementById('top-best-pill').innerHTML = `${ICO.trophy}<span>${save.bestSingleMatch.toLocaleString('ru-RU')}</span>`;
          document.getElementById('meta-campaign').textContent = `Ур. ${save.unlockedLevel} • ${done}/${LEVELS.length}`;
          document.getElementById('meta-endless').textContent = save.bestEndless.toLocaleString('ru-RU');
          document.getElementById('meta-blitz').textContent = save.bestBlitz.toLocaleString('ru-RU');
          document.getElementById('meta-bombs').textContent = save.bestBombs.toLocaleString('ru-RU');
          document.getElementById('menu-ach-count').textContent = `${achCount}/${ACHIEVEMENTS.length}`;
          updateAudioButtonsUI();
        }

        function goToChapter(ch) {
          const target = Math.min(5, Math.max(1, ch));
          if (target === selectedChapter) return;
          sfx.click();
          selectedChapter = target;
          selectedLevelId = (selectedChapter - 1) * 10 + 1;
          renderCampaignMap();
        }

        function renderCampaignMap() {
          document.getElementById('levels-star-badge').innerHTML = `${ICO.star}<span>${totalStars()} / ${LEVELS.length * 3}</span>`;
          document.querySelectorAll('#chapter-tabs .ch-tab').forEach(tb => {
            tb.classList.toggle('active', parseInt(tb.dataset.ch, 10) === selectedChapter);
          });
          document.getElementById('btn-ch-prev').disabled = selectedChapter <= 1;
          document.getElementById('btn-ch-next').disabled = selectedChapter >= 5;

          const gate = document.getElementById('btn-map-next-gate');
          if (selectedChapter < 5) {
            const romans = ['I', 'II', 'III', 'IV', 'V'];
            gate.style.display = 'inline-flex';
            document.getElementById('label-next-gate').textContent = `Глава ${romans[selectedChapter]} →`;
          } else {
            gate.style.display = 'none';
          }

          document.getElementById('map-chapter-banner').textContent = CHAPTER_META[selectedChapter - 1].title;

          const slice = LEVELS.slice((selectedChapter - 1) * 10, selectedChapter * 10);
          const coords = MAP_COORDS.slice(0, 10);

          const svg = document.getElementById('map-svg'); let paths = '';
          for (let i = 0; i < coords.length - 1; i++) {
            const [x1, y1] = coords[i], [x2, y2] = coords[i + 1];
            const sx1 = x1 * 10, sy1 = y1 * 6, sx2 = x2 * 10, sy2 = y2 * 6;
            const mx = (sx1 + sx2) * 0.5, my = (sy1 + sy2) * 0.5 + (i === 4 ? 26 : (i % 2 ? -22 : 22));
            if (slice[i + 1].id <= save.unlockedLevel) {
              paths += `<path d="M${sx1},${sy1} Q${mx},${my} ${sx2},${sy2}" fill="none" stroke="rgba(56,189,248,0.22)" stroke-width="10" stroke-linecap="round"/>`;
              paths += `<path d="M${sx1},${sy1} Q${mx},${my} ${sx2},${sy2}" fill="none" stroke="${currentTheme.accent}" stroke-width="3" stroke-linecap="round"/>`;
            } else paths += `<path d="M${sx1},${sy1} Q${mx},${my} ${sx2},${sy2}" fill="none" stroke="rgba(148,163,184,0.24)" stroke-width="2.5" stroke-dasharray="8 8" stroke-linecap="round"/>`;
          }
          // Линия перехода за пределы главы в следующую главу
          if (selectedChapter < 5) {
            const [lx, ly] = coords[9];
            paths += `<path d="M${lx * 10},${ly * 6} Q945,465 1000,456" fill="none" stroke="${currentTheme.accent}" stroke-width="3" stroke-dasharray="6 6" opacity="0.75"/>`;
          }
          svg.innerHTML = paths;

          const container = document.getElementById('map-nodes'); container.innerHTML = '';
          slice.forEach((lvl, idx) => {
            const [px, py] = coords[idx], unlocked = lvl.id <= save.unlockedLevel, stars = save.stars[lvl.id] || 0;
            const btn = document.createElement('button');
            btn.className = `map-node ${unlocked ? '' : 'locked'} ${stars ? 'completed' : ''} ${lvl.id === save.unlockedLevel ? 'current' : ''} ${lvl.id === selectedLevelId ? 'selected' : ''}`;
            btn.style.left = `${px}%`; btn.style.top = `${py}%`;
            btn.innerHTML = `<div class="node-gem"><span class="node-num">${unlocked ? lvl.id : `${ICO.lock}<span>${lvl.id}</span>`}</span></div>${unlocked ? `<div class="node-stars">${[1,2,3].map(s => `<span class="${s <= stars ? '' : 'off'}">${ICO.star}</span>`).join('')}</div>` : ''}`;
            btn.addEventListener('click', () => {
              if (unlocked) sfx.click(); else sfx.locked();
              selectedLevelId = lvl.id;
              container.querySelectorAll('.map-node').forEach(n => n.classList.remove('selected'));
              btn.classList.add('selected'); updateInspector();
            });
            if (unlocked) btn.addEventListener('dblclick', () => { sfx.click(); startGame('level', lvl); });
            container.appendChild(btn);
          });
          updateInspector();
        }

        function updateInspector() {
          const lvl = LEVELS.find(l => l.id === selectedLevelId) || LEVELS[0], unlocked = lvl.id <= save.unlockedLevel, stars = save.stars[lvl.id] || 0;
          document.getElementById('insp-chapter').textContent = `${lvl.chapter} • Ур. ${lvl.id}/50`;
          document.getElementById('insp-title').textContent = lvl.name;
          document.getElementById('insp-lock-tag').classList.toggle('show', !unlocked);
          document.getElementById('insp-stars').innerHTML = unlocked ? [1,2,3].map(s => `<span class="${s <= stars ? '' : 'off'}">${ICO.star}</span>`).join('') : `${ICO.lock}<span>Закрыт</span>`;

          const startBtn = document.getElementById('btn-start-selected');
          if (unlocked) {
            startBtn.disabled = false; startBtn.className = 'btn btn-primary';
            document.getElementById('ico-insp-play').innerHTML = ICO.play; document.getElementById('label-insp-play').textContent = `Играть • Уровень ${lvl.id}`;
          } else {
            startBtn.disabled = true; startBtn.className = 'btn btn-locked';
            document.getElementById('ico-insp-play').innerHTML = ICO.lock; document.getElementById('label-insp-play').textContent = `Пройдите уровень ${lvl.id - 1}`;
          }

          const g = lvl.goal, rows = [];
          if (g.score) rows.push(`<div class="insp-goal-row"><span class="insp-goal-left" style="color:var(--gold)">${ICO.star} Набрать очки</span><span>${g.score}</span></div>`);
          if (g.gems)  rows.push(`<div class="insp-goal-row"><span class="insp-goal-left" style="color:#7dd3fc">${ICO.gem} Собрать кристаллы</span><span>${g.gems}</span></div>`);
          if (g.ice)   rows.push(`<div class="insp-goal-row"><span class="insp-goal-left" style="color:#a5f3fc">${ICO.ice} Разбить лёд</span><span>${g.ice}</span></div>`);
          if (g.armor) rows.push(`<div class="insp-goal-row"><span class="insp-goal-left" style="color:#e2e8f0">${ICO.armor} Пробить броню</span><span>${g.armor}</span></div>`);
          if (g.bombs) rows.push(`<div class="insp-goal-row"><span class="insp-goal-left" style="color:#fda4af">${ICO.bomb} Обезвредить бомбы</span><span>${g.bombs}</span></div>`);
          if (g.lines) rows.push(`<div class="insp-goal-row"><span class="insp-goal-left" style="color:var(--accent)">${ICO.bolt} Убрать линии</span><span>${g.lines}</span></div>`);
          document.getElementById('insp-goals').innerHTML = rows.join('');
        }

        function renderAchievements() {
          const grid = document.getElementById('ach-grid'); grid.innerHTML = '';
          document.getElementById('ach-total-badge').innerHTML = `${ICO.trophy}<span>${Object.keys(save.unlockedAch).length} / ${ACHIEVEMENTS.length}</span>`;
          ACHIEVEMENTS.forEach(a => {
            const unlocked = Boolean(save.unlockedAch[a.id]), cur = Math.min(a.target, getStatValue(a.stat)), pct = Math.round((cur / a.target) * 100);
            const card = document.createElement('div'); card.className = `ach-card ${unlocked ? 'unlocked' : 'locked'}`;
            card.innerHTML = `<div class="ach-badge">${ICO[a.icon] || ICO.trophy}</div><div class="ach-info"><div class="ach-title">${a.title}</div><div class="ach-desc">${a.desc} (${cur}/${a.target})</div><div class="ach-bar"><div class="ach-bar-fill" style="width:${unlocked ? 100 : pct}%"></div></div></div>`;
            grid.appendChild(card);
          });
        }

        function startGame(mode, levelObj = null) {
          closeModal(); runToken++; drag = null; returningPiece = null;
          clearingCells.length = 0; shockwaves.length = 0; lineBeams.length = 0; floatingTexts.length = 0; flyingGems.length = 0;
          iceShards.length = 0; explosions.length = 0; bombFlash = 0;
          blitzTextCache = ''; lastBlitzSec = 99;
          for (let i = 0; i < MAX_P; i++) pPool[i].active = false;
          for (let r = 0; r < GRID; r++) { cellPop[r].fill(0); cellRipple[r].fill(0); cellShadow[r].fill(0); }

          state = {
            mode, levelObj, board: Array.from({ length: GRID }, () => Array(GRID).fill(null)),
            tray: [null, null, null], trayAnim: [0, 0, 0],
            score: 0, linesCleared: 0, gemsCollected: 0, iceBroken: 0, armorBroken: 0, bombsDefused: 0,
            combo: 0, movesSinceClear: 0, totalMoves: 0, eventsTriggered: 0,
            lastEventText: mode === 'endless' ? 'События активны (каждые 5 ходов)' : '',
            timeLeft: 90, paused: false, gameOver: false
          };

          if (mode === 'level' && levelObj && levelObj.preset) {
            levelObj.preset.forEach(([r, c, color, type = '']) => {
              const isBomb = type.startsWith('bomb');
              state.board[r][c] = {
                color, gem: type === 'gem', ice: type === 'ice',
                armor: type === 'armor' ? 2 : 0,
                bomb: isBomb ? (parseInt(type.split(':')[1], 10) || 9) : 0,
                phase: r * 0.9 + c * 0.7
              };
            });
          } else if (mode === 'bombs') {
            state.board[3][3] = { color: 2, gem: false, ice: false, armor: 0, bomb: 10, phase: 0 };
            state.board[3][4] = { color: 1, gem: false, ice: false, armor: 0, bomb: 0, phase: 1 };
            state.board[4][3] = { color: 4, gem: false, ice: false, armor: 0, bomb: 0, phase: 2 };
            state.board[4][4] = { color: 3, gem: false, ice: false, armor: 0, bomb: 0, phase: 3 };
          }
          spawnTray(false); updateHUD(false); setScreen('game');
        }

        function updateHUD(bumped) {
          const scoreEl = document.getElementById('hud-score');
          scoreEl.textContent = state.score.toLocaleString('ru-RU');
          if (bumped) { scoreEl.classList.remove('bump'); void scoreEl.offsetWidth; scoreEl.classList.add('bump'); setTimeout(() => scoreEl.classList.remove('bump'), 140); }
          const comboEl = document.getElementById('hud-combo');
          comboEl.textContent = `×${Math.max(1, state.combo)}`; comboEl.classList.toggle('hot', state.combo >= 2);
          const lit = state.combo > 0 ? Math.max(0, 3 - state.movesSinceClear) : 0;
          document.querySelectorAll('#combo-pips .combo-pip').forEach((p, i) => p.classList.toggle('lit', i < lit));

          const pill = document.getElementById('hud-mode-pill'), extra = document.getElementById('hud-extra'), div = document.getElementById('hud-div');
          const goalsEl = document.getElementById('hud-goals'), barWrap = document.getElementById('goals-bar-wrap'), barFill = document.getElementById('goals-bar-fill'), gTitle = document.getElementById('goals-title'), gPct = document.getElementById('goals-pct');
          const evTag = document.getElementById('hud-event-tag');
          extra.classList.remove('urgent');

          if (state.mode === 'level') {
            const lvl = state.levelObj; pill.innerHTML = `${ICO.campaign}<span>Уровень ${lvl.id}/50 • ${lvl.name}</span>`;
            div.style.display = 'none'; extra.style.display = 'none'; evTag.style.display = 'none'; gTitle.textContent = 'Цель уровня'; barWrap.style.display = 'block';
            const rows = [], ratios = [];
            if (lvl.goal.score) { const d = state.score >= lvl.goal.score; rows.push(`<div class="goal-item ${d ? 'done' : ''}"><span class="goal-left">${d ? ICO.check : ICO.star} Очки</span><span>${Math.min(state.score, lvl.goal.score)}/${lvl.goal.score}</span></div>`); ratios.push(Math.min(1, state.score / lvl.goal.score)); }
            if (lvl.goal.gems)  { const d = state.gemsCollected >= lvl.goal.gems; rows.push(`<div class="goal-item ${d ? 'done' : ''}" data-goal="gems"><span class="goal-left">${d ? ICO.check : ICO.gem} Кристаллы</span><span>${Math.min(state.gemsCollected, lvl.goal.gems)}/${lvl.goal.gems}</span></div>`); ratios.push(Math.min(1, state.gemsCollected / lvl.goal.gems)); }
            if (lvl.goal.ice)   { const d = state.iceBroken >= lvl.goal.ice; rows.push(`<div class="goal-item ${d ? 'done' : ''}"><span class="goal-left">${d ? ICO.check : ICO.ice} Лёд</span><span>${Math.min(state.iceBroken, lvl.goal.ice)}/${lvl.goal.ice}</span></div>`); ratios.push(Math.min(1, state.iceBroken / lvl.goal.ice)); }
            if (lvl.goal.armor) { const d = state.armorBroken >= lvl.goal.armor; rows.push(`<div class="goal-item ${d ? 'done' : ''}"><span class="goal-left">${d ? ICO.check : ICO.armor} Броня</span><span>${Math.min(state.armorBroken, lvl.goal.armor)}/${lvl.goal.armor}</span></div>`); ratios.push(Math.min(1, state.armorBroken / lvl.goal.armor)); }
            if (lvl.goal.bombs) { const d = state.bombsDefused >= lvl.goal.bombs; rows.push(`<div class="goal-item ${d ? 'done' : ''}"><span class="goal-left">${d ? ICO.check : ICO.bomb} Бомбы</span><span>${Math.min(state.bombsDefused, lvl.goal.bombs)}/${lvl.goal.bombs}</span></div>`); ratios.push(Math.min(1, state.bombsDefused / lvl.goal.bombs)); }
            if (lvl.goal.lines) { const d = state.linesCleared >= lvl.goal.lines; rows.push(`<div class="goal-item ${d ? 'done' : ''}"><span class="goal-left">${d ? ICO.check : ICO.bolt} Линии</span><span>${Math.min(state.linesCleared, lvl.goal.lines)}/${lvl.goal.lines}</span></div>`); ratios.push(Math.min(1, state.linesCleared / lvl.goal.lines)); }
            goalsEl.innerHTML = rows.join(''); const pct = Math.round((ratios.reduce((a, b) => a + b, 0) / (ratios.length || 1)) * 100); gPct.textContent = `${pct}%`; barFill.style.width = `${pct}%`;
          } else if (state.mode === 'blitz') {
            pill.innerHTML = `${ICO.blitz}<span>Блиц 90с</span>`; div.style.display = 'block'; extra.style.display = 'inline-flex'; evTag.style.display = 'none';
            const sec = Math.ceil(state.timeLeft); extra.innerHTML = `${ICO.blitz}<span>${Math.floor(sec / 60)}:${String(sec % 60).padStart(2, '0')}</span>`;
            gTitle.textContent = 'Матч'; gPct.textContent = ''; barWrap.style.display = 'none';
            goalsEl.innerHTML = `<div class="goal-item"><span class="goal-left" style="color:var(--gold)">${ICO.trophy} Рекорд</span><span>${save.bestBlitz.toLocaleString('ru-RU')}</span></div><div class="goal-item"><span class="goal-left" style="color:var(--accent)">${ICO.bolt} Линии</span><span>${state.linesCleared}</span></div>`;
          } else if (state.mode === 'bombs') {
            pill.innerHTML = `${ICO.bomb}<span>Бомбы</span>`; div.style.display = 'block'; extra.style.display = 'inline-flex'; evTag.style.display = 'none'; extra.innerHTML = `${ICO.trophy}<span>${save.bestBombs.toLocaleString('ru-RU')}</span>`;
            gTitle.textContent = 'Сапёр'; gPct.textContent = ''; barWrap.style.display = 'none';
            goalsEl.innerHTML = `<div class="goal-item"><span class="goal-left" style="color:#fda4af">${ICO.bomb} Обезврежено</span><span>${state.bombsDefused}</span></div><div class="goal-item"><span class="goal-left" style="color:var(--accent)">${ICO.bolt} Линии</span><span>${state.linesCleared}</span></div>`;
          } else {
            pill.innerHTML = `${ICO.endless}<span>Бесконечный</span>`; div.style.display = 'block'; extra.style.display = 'inline-flex'; extra.innerHTML = `${ICO.trophy}<span>${save.bestEndless.toLocaleString('ru-RU')}</span>`;
            gTitle.textContent = 'События и матч'; gPct.textContent = `${state.eventsTriggered}`; barWrap.style.display = 'none';
            evTag.style.display = 'block'; evTag.textContent = state.lastEventText;
            goalsEl.innerHTML = `<div class="goal-item"><span class="goal-left" style="color:var(--accent)">${ICO.bolt} Линии</span><span>${state.linesCleared}</span></div><div class="goal-item"><span class="goal-left" style="color:var(--gold)">${ICO.star} Макс. комбо</span><span>×${save.stats.maxCombo}</span></div>`;
          }
        }

        /* ================= МОДАЛЬНЫЕ ОКНА ================= */
        function openModal({ icon, badgeCls = '', title, desc, stats = null, actions = [] }) {
          state.paused = true;
          const b = document.getElementById('modal-badge'); b.className = `modal-badge ${badgeCls}`; b.innerHTML = icon;
          document.getElementById('modal-title').textContent = title; document.getElementById('modal-desc').textContent = desc;
          const st = document.getElementById('modal-stats');
          if (stats) { st.style.display = 'grid'; st.innerHTML = stats.map(s => `<div class="modal-stat"><small>${s.label}</small><strong>${s.val}</strong></div>`).join(''); } else st.style.display = 'none';
          const act = document.getElementById('modal-actions'); act.innerHTML = '';
          actions.forEach(a => { const btn = document.createElement('button'); btn.className = `btn ${a.cls}`; btn.textContent = a.label; btn.addEventListener('click', () => { sfx.click(); a.onClick(); }); act.appendChild(btn); });
          document.getElementById('modal-overlay').classList.add('open');
        }
        function closeModal() { document.getElementById('modal-overlay').classList.remove('open'); state.paused = false; }

        function handleVictory() {
          sfx.win();
          const lvl = state.levelObj, stars = state.combo >= 2 || state.score >= (lvl.goal.score || 450) * 1.25 ? 3 : 2;
          save.stars[lvl.id] = Math.max(save.stars[lvl.id] || 0, stars);
          if (lvl.id >= save.unlockedLevel && lvl.id < LEVELS.length) save.unlockedLevel = lvl.id + 1;
          selectedLevelId = save.unlockedLevel;
          selectedChapter = Math.min(5, Math.max(1, Math.ceil(selectedLevelId / 10)));
          persist(); checkAchievements();
          const next = LEVELS.find(l => l.id === lvl.id + 1), actions = [];
          if (next) actions.push({ label: `Уровень ${next.id}: ${next.name}`, cls: 'btn-emerald', onClick: () => startGame('level', next) });
          actions.push({ label: 'Пройти заново', cls: 'btn-primary', onClick: () => startGame('level', lvl) });
          actions.push({ label: 'На карту кампании', cls: 'btn-glass', onClick: () => { closeModal(); setScreen('levels'); } });
          openModal({ icon: ICO.trophy, badgeCls: 'gold', title: 'Уровень пройден!', desc: `«${lvl.name}» — ${stars} из 3 звёзд`, stats: [{ label: 'Счёт', val: state.score.toLocaleString('ru-RU') }, { label: 'Линий', val: state.linesCleared }], actions });
        }
        function handleBlitzFinish() {
          sfx.win(); checkAchievements();
          openModal({ icon: ICO.blitz, badgeCls: 'gold', title: 'Время вышло!', desc: 'Отличный темп в режиме Блиц.', stats: [{ label: 'Ваш счёт', val: state.score.toLocaleString('ru-RU') }, { label: 'Рекорд Блиц', val: save.bestBlitz.toLocaleString('ru-RU') }], actions: [{ label: 'Ещё раз', cls: 'btn-primary', onClick: () => startGame('blitz') }, { label: 'В меню', cls: 'btn-glass', onClick: () => { closeModal(); setScreen('menu'); } }] });
        }
        function handleGameOver(reason) {
          if (reason !== 'bomb') sfx.lose();
          const isLvl = state.mode === 'level', bestMap = { endless: save.bestEndless, blitz: save.bestBlitz, bombs: save.bestBombs };
          openModal({ icon: reason === 'bomb' ? ICO.bombBoom : ICO.bolt, badgeCls: 'rose', title: reason === 'bomb' ? 'Бомба взорвалась!' : 'Ходов больше нет', desc: isLvl ? 'Попробуйте ещё раз!' : 'Отличный матч!', stats: [{ label: 'Счёт', val: state.score.toLocaleString('ru-RU') }, { label: isLvl ? 'Линий' : 'Рекорд', val: isLvl ? state.linesCleared : (bestMap[state.mode] || 0).toLocaleString('ru-RU') }], actions: [{ label: 'Играть снова', cls: 'btn-primary', onClick: () => startGame(state.mode, state.levelObj) }, { label: isLvl ? 'Карта кампании' : 'Главное меню', cls: 'btn-glass', onClick: () => { closeModal(); setScreen(isLvl ? 'levels' : 'menu'); } }] });
        }
        function openPause() {
          openModal({ icon: ICO.pause, title: 'Пауза', desc: state.mode === 'level' ? `Уровень ${state.levelObj.id}/50 • ${state.levelObj.name}` : 'Матч на паузе', actions: [{ label: 'Продолжить', cls: 'btn-emerald', onClick: closeModal }, { label: 'Начать заново', cls: 'btn-rose', onClick: () => startGame(state.mode, state.levelObj) }, { label: 'Главное меню', cls: 'btn-glass', onClick: () => { closeModal(); setScreen('menu'); } }] });
        }

        /* ================= СОБЫТИЯ И ГОРЯЧИЕ КЛАВИШИ ================= */
        document.getElementById('btn-mode-campaign').addEventListener('click', () => { sfx.click(); setScreen('levels'); });
        document.getElementById('btn-mode-endless').addEventListener('click', () => { sfx.click(); startGame('endless'); });
        document.getElementById('btn-mode-blitz').addEventListener('click', () => { sfx.click(); startGame('blitz'); });
        document.getElementById('btn-mode-bombs').addEventListener('click', () => { sfx.click(); startGame('bombs'); });
        document.getElementById('btn-ch-prev').addEventListener('click', () => goToChapter(selectedChapter - 1));
        document.getElementById('btn-ch-next').addEventListener('click', () => goToChapter(selectedChapter + 1));
        document.getElementById('btn-map-next-gate').addEventListener('click', () => goToChapter(selectedChapter + 1));
        document.querySelectorAll('#chapter-tabs .ch-tab').forEach(tb => {
          tb.addEventListener('click', () => {
            sfx.click();
            selectedChapter = parseInt(tb.dataset.ch, 10);
            const firstId = (selectedChapter - 1) * 10 + 1;
            if (Math.ceil(selectedLevelId / 10) !== selectedChapter) selectedLevelId = firstId;
            renderCampaignMap();
          });
        });
        document.getElementById('btn-start-selected').addEventListener('click', () => {
          const lvl = LEVELS.find(l => l.id === selectedLevelId) || LEVELS[0];
          if (lvl.id > save.unlockedLevel) { sfx.locked(); return; }
          sfx.click(); startGame('level', lvl);
        });
        document.getElementById('btn-achievements').addEventListener('click', () => { sfx.click(); setScreen('achievements'); });
        document.getElementById('btn-levels-back').addEventListener('click', () => { sfx.click(); setScreen('menu'); });
        document.getElementById('btn-ach-back').addEventListener('click', () => { sfx.click(); setScreen('menu'); });
        document.getElementById('btn-pause').addEventListener('click', () => { sfx.click(); openPause(); });
        document.getElementById('btn-restart').addEventListener('click', () => { sfx.click(); startGame(state.mode, state.levelObj); });
        document.getElementById('btn-sound-menu').addEventListener('click', toggleSound);
        document.getElementById('btn-sound-game').addEventListener('click', toggleSound);
        document.getElementById('btn-music-menu').addEventListener('click', toggleMusic);
        document.getElementById('btn-music-game').addEventListener('click', toggleMusic);
        document.getElementById('btn-rules').addEventListener('click', () => { sfx.click(); state.paused = true; document.getElementById('rules-overlay').classList.add('open'); });
        document.getElementById('btn-close-rules').addEventListener('click', () => { sfx.click(); document.getElementById('rules-overlay').classList.remove('open'); state.paused = false; });

        window.addEventListener('keydown', (e) => {
          const k = e.key.toLowerCase();
          if (k === 'm' || k === 'ь') { toggleSound(); return; }
          if (k === 'b' || k === 'и') { toggleMusic(); return; }
          if (e.key === 'Escape') {
            const rules = document.getElementById('rules-overlay'), modal = document.getElementById('modal-overlay');
            if (rules.classList.contains('open')) { rules.classList.remove('open'); state.paused = false; return; }
            if (modal.classList.contains('open') && !state.gameOver) { closeModal(); return; }
            if (activeScreen === 'game' && !state.gameOver) { openPause(); return; }
            if (activeScreen === 'levels' || activeScreen === 'achievements') { setScreen('menu'); return; }
          }
          if ((k === 'r' || k === 'к') && activeScreen === 'game' && !document.getElementById('modal-overlay').classList.contains('open')) {
            sfx.click(); startGame(state.mode, state.levelObj);
          }
        });

        applyWorldTheme(save.worldIndex || 0, false);
        updateLayout();
        updateMenuUI();
        requestAnimationFrame(loop);
      })();
    </script>
  </body>
</html>
