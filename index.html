<!doctype html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<meta name="theme-color" content="#F4F1EA">
<title>滿級人類</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@200;300&display=swap">
<style>
  *{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
  html,body{
    margin:0;height:100%;width:100%;overflow:hidden;overscroll-behavior:none;touch-action:none;
    background:#F4F1EA;color:#17150F;
    user-select:none;-webkit-user-select:none;-webkit-touch-callout:none;
    font-family:"Noto Sans TC","PingFang TC","PingFang SC","Microsoft JhengHei UI","Microsoft JhengHei","Heiti TC","Microsoft YaHei UI","Microsoft YaHei",sans-serif;
  }
  #stage{position:fixed;inset:0;width:100%;height:100%;display:block;touch-action:none}

  #hud{
    position:fixed;left:0;right:0;top:0;z-index:5;
    padding:calc(env(safe-area-inset-top, 0px) + 12px) 14px 0;
    display:flex;justify-content:space-between;align-items:flex-start;pointer-events:none;
  }
  .nums{display:flex;gap:18px}
  .num{display:flex;flex-direction:column;line-height:1}
  .num b{font-size:23px;font-weight:300;font-variant-numeric:tabular-nums;letter-spacing:.02em}
  .num i{font-style:normal;font-size:9px;letter-spacing:.26em;color:rgba(23,21,15,.42);margin-top:7px}
  .btns{display:flex;gap:6px;pointer-events:auto}
  .ghost{
    font-family:inherit;font-size:10px;font-weight:300;letter-spacing:.08em;line-height:1;
    color:rgba(23,21,15,.55);background:rgba(255,255,255,.4);
    border:1px solid rgba(23,21,15,.14);border-radius:999px;padding:7px 10px;cursor:pointer;
  }
  .ghost:active{background:rgba(23,21,15,.07)}

  .layer{
    position:fixed;inset:0;z-index:9;display:flex;align-items:center;justify-content:center;
    padding:18px;background:rgba(244,241,234,.84);
  }
  .layer.hidden{display:none}
  .card{
    width:100%;max-width:352px;max-height:calc(100% - 24px);overflow:auto;
    background:#FBF9F4;border:1px solid rgba(23,21,15,.13);border-radius:18px;
    padding:22px 20px calc(20px + env(safe-area-inset-bottom, 0px));
    box-shadow:0 22px 46px -28px rgba(23,21,15,.5);
    -webkit-overflow-scrolling:touch;
  }
  .card h1{margin:0;font-size:30px;font-weight:200;letter-spacing:.32em;text-indent:.32em}
  .card .sub{margin:8px 0 18px;font-size:12px;line-height:1.7;color:rgba(23,21,15,1);font-weight:300}
  .tips{list-style:none;margin:0 0 20px;padding:0;font-size:11.5px;line-height:1.9;color:rgba(23,21,15,1);font-weight:300}
  .tips li{position:relative;padding-left:12px}
  .tips li::before{content:"";position:absolute;left:0;top:.85em;width:4px;height:1px;background:rgba(23,21,15,.45)}
  .tips b{font-weight:400;color:rgba(23,21,15,1)}
  kbd{
    display:inline-block;min-width:15px;text-align:center;font-family:inherit;font-size:10px;
    padding:1px 4px;margin:0 1px;border:1px solid rgba(23,21,15,.2);border-radius:4px;
    background:rgba(255,255,255,.6);color:rgba(23,21,15,.7)
  }
  .primary{
    width:100%;font-family:inherit;font-size:13px;font-weight:300;letter-spacing:.2em;text-indent:.2em;
    color:#FBF9F4;background:#17150F;border:0;border-radius:999px;padding:14px 16px;cursor:pointer;
  }
  .primary:active{opacity:.85}
  .secondary{
    width:100%;font-family:inherit;font-size:13px;font-weight:300;letter-spacing:.2em;text-indent:.2em;
    color:#17150F;background:transparent;border:1px solid rgba(23,21,15,.22);
    border-radius:999px;padding:13px 16px;cursor:pointer;
  }
  .secondary:active{background:rgba(23,21,15,.06)}
  .secondary:disabled{opacity:.55}

  a.secondary{
    display:block;text-align:center;text-decoration:none;line-height:1.4;
    letter-spacing:.14em;text-indent:.14em;
  }
  a.secondary:link,a.secondary:visited{color:#17150F}
  a.secondary:active{background:rgba(23,21,15,.06)}

  .result-body{
    display:flex;
    align-items:center;
    gap:12px;
    margin-bottom:20px;
  }
  .thumb-wrap{
    flex:0 0 auto;
    max-width:46%;
    display:flex;
    justify-content:center;
  }
  .thumb-wrap.hidden{display:none}
  .thumb-wrap img{
    display:block;width:auto;height:auto;
    max-width:100%;max-height:196px;
    border-radius:11px;
    border:1px solid rgba(23,21,15,.10);
    background:#F4F1EA;
    box-shadow:0 10px 22px -16px rgba(23,21,15,.55);
  }

  #radar{width:100%;max-width:292px;margin:0 auto;overflow:visible}
  #radar svg{width:100%;height:auto;display:block;overflow:visible}
  .result-head{display:flex;flex-direction:column;align-items:center;gap:6px}
  .result-nums{display:flex;align-items:baseline;gap:10px;margin-top:2px}
  .result-nums .big{font-size:30px;font-weight:200;font-variant-numeric:tabular-nums}
  .result-nums .small{font-size:9px;letter-spacing:.24em;color:rgba(23,21,15,.42)}
  .result-nums .sep{width:1px;height:14px;background:rgba(23,21,15,.15)}
  .verdict{margin:16px 0 14px;padding:14px;border:1px dashed rgba(23,21,15,.16);border-radius:12px}
  .v-title{font-size:13px;font-weight:400;letter-spacing:.04em;margin-bottom:6px}
  .v-body{font-size:11.5px;line-height:1.85;color:rgba(23,21,15,.6);font-weight:300}
  .dim-list{flex:1 1 auto;min-width:0;display:flex;flex-direction:column;gap:9px;margin:0}
  .dim-row{display:flex;align-items:center;gap:8px;font-size:11px;font-weight:300;color:rgba(23,21,15,.62)}
  .dim-row .dot{width:7px;height:7px;border-radius:50%;flex:0 0 auto}
  .dim-row .dim-name{flex:1;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .dim-row .dim-score{font-variant-numeric:tabular-nums;color:rgba(23,21,15,.85);flex:0 0 auto}
  .actions{display:flex;flex-direction:column;gap:9px}

  #layer-ad{
    z-index:11;
    background:rgba(244,241,234,.92);
    animation:adIn .28s ease;
  }
  @keyframes adIn{from{opacity:0}to{opacity:1}}
  .ad-card{
    padding:16px 18px calc(18px + env(safe-area-inset-bottom, 0px));
    max-width:340px;
  }
  .ad-tag{
    display:block;text-align:center;
    font-size:8px;font-weight:300;letter-spacing:.26em;text-indent:.26em;
    color:rgba(23,21,15,.36);
    margin-bottom:12px;
    text-transform:uppercase;
  }
  .ad-link{
    display:block;
    border-radius:12px;overflow:hidden;
    border:1px solid rgba(23,21,15,.10);
    background:#F4F1EA;
    box-shadow:0 10px 24px -18px rgba(23,21,15,.55);
    margin-bottom:12px;
    cursor:pointer;
    text-decoration:none;
  }
  .ad-link img{
    display:block;width:100%;height:auto;
  }
  .ad-caption{
    margin:0 0 16px;
    text-align:center;
    font-size:11px;line-height:1.7;font-weight:300;
    color:rgba(23,21,15,.5);
  }

  #toast{
    position:fixed;left:50%;bottom:calc(env(safe-area-inset-bottom, 0px) + 26px);
    transform:translate(-50%,12px);
    z-index:20;pointer-events:none;
    font-size:11px;font-weight:300;letter-spacing:.12em;
    color:#FBF9F4;background:rgba(23,21,15,.86);
    padding:9px 16px;border-radius:999px;
    opacity:0;transition:opacity .26s ease, transform .26s ease;
  }
  #toast.show{opacity:1;transform:translate(-50%,0)}
</style>
</head>
<body>
<canvas id="stage"></canvas>

<div id="hud">
  <div class="nums">
    <div class="num"><b id="score">0</b><i>分數</i></div>
    <div class="num"><b id="best-score">0</b><i>最高分數</i></div>
  </div>
  <div class="btns">
    <button id="btn-mute" class="ghost">音效：開</button>
    <button id="btn-flip" class="ghost">旋轉：右</button>
    <button id="btn-pause" class="ghost">暫停</button>
  </div>
</div>

<div id="layer-start" class="layer">
  <div class="card">
    <h1>滿級人類</h1>
    <p class="sub">用中文字的凹凸與字縫，堆出你的滿級人生。</p>
    <ul class="tips">
      <li><b>底部控制帶</b>：左右拖動，移動正在下落的詞語</li>
      <li><b>旋轉控制帶</b>：上下拖動，旋轉詞語；可用右上角按鈕切換左右</li>
      <li>雙指可同時操作；鍵盤測試 <kbd>←</kbd><kbd>→</kbd> 移動、<kbd>↑</kbd><kbd>↓</kbd> 旋轉</li>
      <li>只有黑色筆畫有碰撞實體，透明處與字距空隙完全穿透</li>
      <li>每成功疊上一個詞得 1 分，詞語掉出平台即結束</li>
    </ul>
    <button id="btn-start" class="primary">開始堆疊</button>
  </div>
</div>

<div id="layer-over" class="layer hidden">
  <div class="card">
    <div class="result-head">
      <div id="radar"></div>
      <div class="result-nums">
        <span class="big" id="final-score">0</span>
        <span class="small">分數</span>
        <span class="sep"></span>
        <span class="small" id="final-best">最高 0 分</span>
      </div>
    </div>
    <div class="verdict">
      <div class="v-title" id="v-title">—</div>
      <div class="v-body" id="v-body">—</div>
    </div>
    <div class="result-body">
      <div class="thumb-wrap hidden" id="thumb-wrap">
        <img id="result-thumb" alt="你的字塔">
      </div>
      <div class="dim-list" id="dim-list"></div>
    </div>
    <div class="actions">
      <button id="btn-share" class="secondary">分享個人生</button>
      <button id="btn-again" class="primary">再堆一次</button>
      <a class="secondary ig-link" href="#" target="_blank" rel="noopener noreferrer">追蹤我們的 Instagram</a>
    </div>
  </div>
</div>

<div id="layer-ad" class="layer hidden">
  <div class="card ad-card">
    <span class="ad-tag">Sponsored · 廣告</span>
    <a class="ad-link ig-link" href="#" target="_blank" rel="noopener noreferrer">
      <img id="ad-img" src="ad.jpg" alt="廣告圖片">
    </a>
    <p class="ad-caption">點擊圖片，追蹤我們的 Instagram。</p>
    <div class="actions">
      <button id="btn-ad-close" class="primary">繼續堆疊</button>
    </div>
  </div>
</div>

<div id="toast"></div>

<script src="https://cdn.jsdelivr.net/npm/matter-js@0.19.0/build/matter.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js"></script>
<script>
(function () {
'use strict';

var M = window.Matter;
var Engine = M.Engine, Body = M.Body, Bodies = M.Bodies, Composite = M.Composite,
    Events = M.Events, Vector = M.Vector;

/* ★ 把這裡換成你的 Instagram 連結 */
var IG_URL = 'https://www.instagram.com/boardgame_mission?cnvx=dXhraHdjdmQ4M3pq';

/* ★ Instagram 帳號（分享文字會加上這一行） */
var IG_HANDLE = '@boardgame_mission';

/* =========================================================
   一、可調參數（集中設定）
   ========================================================= */
var CFG = {
  PLATFORM_HALF_FS: 1.55 * 1.8,
  PLATFORM_R_FS: 6.2 * 1.8,
  CTRL_LIM_FS: 2.1 * 1.8,
  FAIL_X_FS: 2.5 * 1.8,
  PLATFORM_FIT_RATIO: 0.86,

  GRAVITY: 1.25,
  DENSITY: 0.0022,
  POSITION_ITER: 20,
  VELOCITY_ITER: 16,
  MAX_FALL: 4.2,
  MAX_CTRL_FALL: 2.2,
  MAX_CTRL_VX: 9,
  CTRL_GAIN: 0.34,
  FRICTION: 0.95,
  FRICTION_STATIC: 2.2,
  RESTITUTION: 0,
  AIR: 0.02,

  FONT_WEIGHT: 200,
  SPACING_UNIT: 0.34,
  FONT_FAMILY: '"Noto Sans TC","PingFang TC","PingFang SC","Microsoft JhengHei UI","Microsoft JhengHei","Heiti TC","Microsoft YaHei UI","Microsoft YaHei",sans-serif',

  CELL_MIN: 3.6,
  CELL_STEP: 0.8,
  CELL_MAX: 9,
  MAX_PARTS: 120,
  ALPHA_CUT: 110,
  PART_INFLATE: 0.9,

  CONTACT_BUFFER: 0.08,
  SPAWN_DELAY: 0.12,
  INIT_ANGLE_MIN: 0.1,
  INIT_ANGLE_MAX: 0.48,
  ZOOM_MIN: 0.60,
  ZOOM_SPAN: 900,
  RADAR_CAP: 10,
  FAIL_Y: 85,

  END_ANIM: 1.35,
  END_FIT_W: 0.92,
  END_FIT_H: 0.74
};

var VIEW = {
  platformScreen: 0.82,
  bandTop: 0.86,
  rotWidth: 0.18,
  rotTop: 0.10
};

/* =========================================================
   二、五種維度與詞庫
   ========================================================= */
var CATEGORIES = [
  { key: 'fame', name: '地位名聲', color: '#D2A94A', tint: '#EBD79B', words: [
    { text: '名氣', spacing: 0 },
    { text: '尊嚴', spacing: 1 },
    { text: '影響力', spacing: 1 },
    { text: '權力', spacing: 0 }
  ]},
  { key: 'body', name: '健康體魄', color: '#C06C61', tint: '#E3ADA4', words: [
    { text: '體力', spacing: 0 },
    { text: '元氣', spacing: 1 },
    { text: '肌肉', spacing: 2 },
    { text: '免疫力', spacing: 0 }
  ]},
  { key: 'money', name: '金錢財富', color: '#6E9169', tint: '#B6CBAE', words: [
    { text: '錢', spacing: 0 },
    { text: '薪水', spacing: 1 },
    { text: '投資', spacing: 0 },
    { text: '被動收入', spacing: 0 }
  ]},
  { key: 'social', name: '人際相處', color: '#6D93B0', tint: '#B2C9DB', words: [
    { text: '朋友', spacing: 0 },
    { text: '親情', spacing: 1 },
    { text: '同伴', spacing: 0 },
    { text: '信任', spacing: 2 }
  ]},
  { key: 'self', name: '自由自我', color: '#8F7CAE', tint: '#C6B9DA', words: [
    { text: '自主', spacing: 0 },
    { text: '自我價值', spacing: 0 },
    { text: '目標', spacing: 1 },
    { text: '成長', spacing: 2 }
  ]}
];

/* =========================================================
   三、小工具與最高分儲存
   ========================================================= */
var BEST_KEY = 'word_tower_best_v1';
var AD_KEY = 'word_tower_ad_seen_v1';
var bestScore = 0;
try {
  bestScore = parseInt(localStorage.getItem(BEST_KEY) || '0', 10) || 0;
} catch (e) {}

function saveBest(val) {
  if (val > bestScore) {
    bestScore = val;
    try { localStorage.setItem(BEST_KEY, String(bestScore)); } catch (e) {}
  }
}

/* 修正：看過廣告後 localStorage 應為 '1' */
function hasSeenAd() {
  try { return localStorage.getItem(AD_KEY) === '1'; } catch (e) { return false; }
}
function markAdSeen() {
  try { localStorage.setItem(AD_KEY, '1'); } catch (e) {}
}

function clamp(v, a, b) { return v < a ? a : (v > b ? b : v); }
function pick(a) { return a[(Math.random() * a.length) | 0]; }
function rgba(hex, a) {
  var h = hex.replace('#', '');
  if (h.length === 3) h = h[0] + h[0] + h[1] + h[1] + h[2] + h[2];
  var n = parseInt(h, 16);
  return 'rgba(' + ((n >> 16) & 255) + ',' + ((n >> 8) & 255) + ',' + (n & 255) + ',' + a + ')';
}
function roundRect(c, x, y, w, h, r) {
  r = Math.min(r, w / 2, h / 2);
  c.beginPath();
  c.moveTo(x + r, y);
  c.arcTo(x + w, y, x + w, y + h, r);
  c.arcTo(x + w, y + h, x, y + h, r);
  c.arcTo(x, y + h, x, y, r);
  c.arcTo(x, y, x + w, y, r);
  c.closePath();
}

/* =========================================================
   四、畫布與畫面尺寸
   ========================================================= */
var stage = document.getElementById('stage');
var ctx = stage.getContext('2d');
var view = { w: 360, h: 640 };
var dpr = 1;
var FS = 88;
var measureCtx = document.createElement('canvas').getContext('2d');

function resize() {
  dpr = Math.min(window.devicePixelRatio || 1, 2.5);
  view.w = stage.clientWidth || window.innerWidth;
  view.h = stage.clientHeight || window.innerHeight;
  stage.width = Math.round(view.w * dpr);
  stage.height = Math.round(view.h * dpr);
  var baseDim = Math.min(view.w, view.h * 0.62);
  FS = clamp(Math.round(baseDim * 0.235), 56, 102);
  specCache.clear();
}

/* =========================================================
   五、字形 → 物理輪廓
   ========================================================= */
var specCache = new Map();

function getSpec(cat, def) {
  var key = cat.key + '|' + def.text + '|' + (def.spacing || 0) + '|' + FS;
  var s = specCache.get(key);
  if (!s) {
    s = buildSpec(cat, def);
    specCache.set(key, s);
  }
  return s;
}

function buildSpec(cat, def) {
  var fs = FS;
  var font = CFG.FONT_WEIGHT + ' ' + fs + 'px ' + CFG.FONT_FAMILY;
  measureCtx.font = font;

  var chars = def.text.split('');
  var gap = fs * CFG.SPACING_UNIT * (def.spacing || 0);
  var widths = chars.map(function (ch) { return measureCtx.measureText(ch).width; });

  var asc = 0, desc = 0;
  chars.forEach(function (ch) {
    var m = measureCtx.measureText(ch);
    asc = Math.max(asc, m.actualBoundingBoxAscent || fs * 0.86);
    desc = Math.max(desc, m.actualBoundingBoxDescent || fs * 0.14);
  });

  var pad = fs * 0.12;
  var textW = widths.reduce(function (a, b) { return a + b; }, 0) + gap * (chars.length - 1);
  var W = Math.ceil(textW + pad * 2);
  var H = Math.ceil(asc + desc + pad * 2);
  var baseline = pad + asc;

  function paint(c, outline) {
    c.font = font;
    c.textAlign = 'left';
    c.textBaseline = 'alphabetic';
    if (outline) {
      c.lineWidth = Math.max(0.6, fs * 0.012);
      c.strokeStyle = '#0E0C08';
      c.lineJoin = 'round';
    }
    var x = pad;
    for (var i = 0; i < chars.length; i++) {
      if (outline) c.strokeText(chars[i], x, baseline);
      c.fillText(chars[i], x, baseline);
      x += widths[i] + gap;
    }
  }

  var sprite = document.createElement('canvas');
  sprite.width = Math.ceil(W * dpr);
  sprite.height = Math.ceil(H * dpr);
  var sc = sprite.getContext('2d');
  sc.scale(dpr, dpr);

  var bx = pad * 0.34, by = pad * 0.34;
  roundRect(sc, bx, by, W - bx * 2, H - by * 2, Math.min(15, H * 0.2));
  sc.fillStyle = rgba(cat.tint, 0.55);
  sc.fill();
  sc.fillStyle = '#0E0C08';
  paint(sc, true);

  var mask = document.createElement('canvas');
  mask.width = W;
  mask.height = H;
  var mc = mask.getContext('2d', { willReadFrequently: true });
  mc.fillStyle = '#fff';
  paint(mc, true);
  var px = mc.getImageData(0, 0, W, H).data;

  var cell = Math.max(CFG.CELL_MIN, fs / 24);
  var rects = [];
  for (var guard = 0; guard < 12; guard++) {
    rects = decompose(toGrid(px, W, H, cell));
    if (rects.length <= CFG.MAX_PARTS || cell >= CFG.CELL_MAX) break;
    cell += CFG.CELL_STEP;
  }

  var local = rects.map(function (r) {
    return { x: r.x * cell - W / 2, y: r.y * cell - H / 2, w: r.w * cell, h: r.h * cell };
  });
  if (!local.length) {
    local = [{ x: -W / 2 + pad, y: -H / 2 + pad, w: W - pad * 2, h: H - pad * 2 }];
  }

  return { cat: cat, def: def, chars: chars, W: W, H: H, sprite: sprite, local: local };
}

function toGrid(data, W, H, cell) {
  var cols = Math.max(1, Math.ceil(W / cell));
  var rows = Math.max(1, Math.ceil(H / cell));
  var grid = new Uint8Array(cols * rows);
  for (var y = 0; y < H; y++) {
    var r = Math.min(rows - 1, (y / cell) | 0);
    var base = y * W;
    for (var x = 0; x < W; x++) {
      if (data[(base + x) * 4 + 3] >= CFG.ALPHA_CUT) {
        var c = Math.min(cols - 1, (x / cell) | 0);
        grid[r * cols + c] = 1;
      }
    }
  }
  return { cols: cols, rows: rows, grid: grid };
}

function decompose(g) {
  var cols = g.cols, rows = g.rows, grid = g.grid;
  var out = [];
  var heights = new Int32Array(cols);
  var stack = [];
  var guard = 0;

  while (guard++ < 500) {
    var best = null;
    heights.fill(0);
    for (var r = 0; r < rows; r++) {
      for (var c = 0; c < cols; c++) heights[c] = grid[r * cols + c] ? heights[c] + 1 : 0;
      stack.length = 0;
      for (var x = 0; x <= cols; x++) {
        var h = x < cols ? heights[x] : 0;
        var start = x;
        while (stack.length && stack[stack.length - 1].h > h) {
          var top = stack.pop();
          var area = top.h * (x - top.s);
          if (!best || area > best.area) {
            best = { area: area, x: top.s, y: r - top.h + 1, w: x - top.s, h: top.h };
          }
          start = top.s;
        }
        stack.push({ h: h, s: start });
      }
    }
    if (!best) break;
    out.push({ x: best.x, y: best.y, w: best.w, h: best.h });
    for (var ry = best.y; ry < best.y + best.h; ry++) {
      for (var cx = best.x; cx < best.x + best.w; cx++) grid[ry * cols + cx] = 0;
    }
  }
  return out;
}

function makeBody(spec) {
  var area = 0, cx = 0, cy = 0;
  spec.local.forEach(function (r) {
    var a = r.w * r.h;
    area += a;
    cx += a * (r.x + r.w / 2);
    cy += a * (r.y + r.h / 2);
  });
  cx /= area;
  cy /= area;

  var parts = spec.local.map(function (r) {
    return Bodies.rectangle(r.x + r.w / 2 - cx, r.y + r.h / 2 - cy,
      r.w + CFG.PART_INFLATE, r.h + CFG.PART_INFLATE, {
        density: CFG.DENSITY,
        friction: CFG.FRICTION,
        frictionStatic: CFG.FRICTION_STATIC,
        restitution: CFG.RESTITUTION,
        frictionAir: CFG.AIR,
        slop: 0.08
      });
  });

  var body = Bodies.rectangle(0, 0, 1, 1, {
    label: 'word',
    sleepThreshold: 40
  });
  Body.setParts(body, parts);
  Body.setPosition(body, { x: 0, y: 0 });
  Body.setVelocity(body, { x: 0, y: 0 });
  Body.setAngularVelocity(body, 0);

  body.plugin = { spec: spec, drawOff: { x: -cx, y: -cy } };
  return body;
}

/* =========================================================
   六、物理世界與平台
   ========================================================= */
var engine = null, world = null;
var platformBodies = [];

function arcGeom() {
  return {
    half: FS * CFG.PLATFORM_HALF_FS,
    R: FS * CFG.PLATFORM_R_FS
  };
}
function arcY(x, R) {
  var v = R * R - x * x;
  return v <= 0 ? R : R - Math.sqrt(v);
}

function buildPlatform() {
  for (var i = 0; i < platformBodies.length; i++) Composite.remove(world, platformBodies[i]);
  platformBodies = [];

  var g = arcGeom();
  var N = 28;
  var T = 30;

  for (var s = 0; s < N; s++) {
    var x0 = -g.half + (2 * g.half * s) / N;
    var x1 = -g.half + (2 * g.half * (s + 1)) / N;
    var y0 = arcY(x0, g.R), y1 = arcY(x1, g.R);
    var mx = (x0 + x1) / 2, my = (y0 + y1) / 2;
    var len = Math.sqrt((x1 - x0) * (x1 - x0) + (y1 - y0) * (y1 - y0));
    var ang = Math.atan2(y1 - y0, x1 - x0);
    var nx = -Math.sin(ang), ny = Math.cos(ang);

    var seg = Bodies.rectangle(mx + nx * T / 2, my + ny * T / 2, len + 2, T, {
      isStatic: true,
      angle: ang,
      friction: CFG.FRICTION,
      frictionStatic: CFG.FRICTION_STATIC,
      restitution: CFG.RESTITUTION,
      slop: 0.08,
      label: 'platform'
    });
    platformBodies.push(seg);
    Composite.add(world, seg);
  }
}

/* =========================================================
   七、音效
   ========================================================= */
var audio = {
  ac: null, muted: false, noise: null, lastKnock: 0, lastTick: 0,
  ensure: function () {
    if (!this.ac) {
      var AC = window.AudioContext || window.webkitAudioContext;
      if (!AC) return null;
      this.ac = new AC();
      var len = Math.floor(this.ac.sampleRate * 0.25);
      var buf = this.ac.createBuffer(1, len, this.ac.sampleRate);
      var d = buf.getChannelData(0);
      for (var i = 0; i < len; i++) {
        d[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / len, 2.2);
      }
      this.noise = buf;
    }
    if (this.ac.state === 'suspended') this.ac.resume();
    return this.ac;
  },
  knock: function (strength) {
    if (this.muted) return;
    var ac = this.ensure();
    if (!ac) return;
    var now = performance.now();
    if (now - this.lastKnock < 38) return;
    this.lastKnock = now;

    var t = ac.currentTime;
    var s = clamp(strength, 0.16, 1);

    var src = ac.createBufferSource();
    src.buffer = this.noise;
    src.playbackRate.value = 1.5 - s * 0.45;
    var bp = ac.createBiquadFilter();
    bp.type = 'bandpass';
    bp.frequency.value = 680 + s * 950;
    bp.Q.value = 1.15;
    var g = ac.createGain();
    g.gain.setValueAtTime(0.0008, t);
    g.gain.linearRampToValueAtTime(0.17 * s, t + 0.004);
    g.gain.exponentialRampToValueAtTime(0.0006, t + 0.15);
    src.connect(bp); bp.connect(g); g.connect(ac.destination);
    src.start(t); src.stop(t + 0.2);

    var o = ac.createOscillator();
    o.type = 'sine';
    o.frequency.setValueAtTime(250 + s * 130, t);
    o.frequency.exponentialRampToValueAtTime(92, t + 0.13);
    var og = ac.createGain();
    og.gain.setValueAtTime(0.1 * s, t);
    og.gain.exponentialRampToValueAtTime(0.0006, t + 0.17);
    o.connect(og); og.connect(ac.destination);
    o.start(t); o.stop(t + 0.19);
  },
  tick: function () {
    if (this.muted) return;
    var ac = this.ensure();
    if (!ac) return;
    var now = performance.now();
    if (now - this.lastTick < 55) return;
    this.lastTick = now;

    var t = ac.currentTime;
    var o = ac.createOscillator();
    o.type = 'triangle';
    o.frequency.value = 1750 + Math.random() * 260;
    var g = ac.createGain();
    g.gain.setValueAtTime(0.014, t);
    g.gain.exponentialRampToValueAtTime(0.0005, t + 0.05);
    o.connect(g); g.connect(ac.destination);
    o.start(t); o.stop(t + 0.06);
  },
  place: function () {
    if (this.muted) return;
    var ac = this.ensure();
    if (!ac) return;
    var t = ac.currentTime;
    [523.25, 783.99].forEach(function (f, i) {
      var o = ac.createOscillator();
      o.type = 'triangle';
      o.frequency.value = f;
      var g = ac.createGain();
      var st = t + i * 0.055;
      g.gain.setValueAtTime(0.0008, st);
      g.gain.linearRampToValueAtTime(0.05, st + 0.012);
      g.gain.exponentialRampToValueAtTime(0.0006, st + 0.32);
      o.connect(g); g.connect(ac.destination);
      o.start(st); o.stop(st + 0.34);
    });
  },
  over: function () {
    if (this.muted) return;
    var ac = this.ensure();
    if (!ac) return;
    var t = ac.currentTime;
    [392.0, 311.13, 233.08].forEach(function (f, i) {
      var o = ac.createOscillator();
      o.type = 'sine';
      o.frequency.value = f;
      var g = ac.createGain();
      var st = t + i * 0.16;
      g.gain.setValueAtTime(0.0008, st);
      g.gain.linearRampToValueAtTime(0.075, st + 0.02);
      g.gain.exponentialRampToValueAtTime(0.0006, st + 0.5);
      o.connect(g); g.connect(ac.destination);
      o.start(st); o.stop(st + 0.52);
    });
  }
};

/* =========================================================
   八、遊戲狀態與鏡頭
   ========================================================= */
var state = null;
var paused = false;
var camY = 0, camTarget = 0;
var camX = 0, camXTarget = 0;
var camZoom = 1, camZoomTarget = 1;
var lastTime = 0, acc = 0;
var STEP = 1000 / 60;

/* 旋轉控制帶位置：'right' 或 'left' */
var rotSide = 'right';

var elScore = document.getElementById('score');
var elBestScore = document.getElementById('best-score');

function ctrlLimitX() {
  return FS * CFG.CTRL_LIM_FS;
}

function towerTopY() {
  var top = 0;
  if (state) {
    for (var i = 0; i < state.placed.length; i++) top = Math.min(top, state.placed[i].bounds.min.y);
  }
  return top;
}

function towerBounds() {
  var g = arcGeom();
  var minX = -g.half, maxX = g.half;
  var minY = 0, maxY = 0;
  if (state) {
    for (var i = 0; i < state.placed.length; i++) {
      var bb = state.placed[i].bounds;
      if (bb.min.x < minX) minX = bb.min.x;
      if (bb.max.x > maxX) maxX = bb.max.x;
      if (bb.min.y < minY) minY = bb.min.y;
      if (bb.max.y > maxY) maxY = bb.max.y;
    }
  }
  if (maxY < FS * 0.2) maxY = FS * 0.2;
  return { minX: minX, maxX: maxX, minY: minY, maxY: maxY };
}

function calcBaseZoom() {
  var platformWidth = arcGeom().half * 2;
  if (platformWidth <= 0) return 1;
  return Math.min(1, (view.w * CFG.PLATFORM_FIT_RATIO) / platformWidth);
}

function calcTargetZoom() {
  var baseZoom = calcBaseZoom();
  var minZoom = Math.min(CFG.ZOOM_MIN, baseZoom * 0.68);
  var height = Math.max(0, -towerTopY());
  var t = clamp(height / CFG.ZOOM_SPAN, 0, 1);
  var eased = t * t * (3 - 2 * t);
  return baseZoom - (baseZoom - minZoom) * eased;
}

function calcTowerFit() {
  var b = towerBounds();
  var worldW = Math.max(b.maxX - b.minX, FS * 4);
  var worldH = Math.max(b.maxY - b.minY, FS * 4);
  var availW = view.w * CFG.END_FIT_W;
  var availH = view.h * CFG.END_FIT_H;
  var zoom = Math.min(availW / worldW, availH / worldH);
  zoom = clamp(zoom, 0.08, 1.35);

  var cxw = (b.minX + b.maxX) / 2;
  var cyw = (b.minY + b.maxY) / 2;

  return {
    zoom: zoom,
    camX: cxw,
    camY: cyw - (view.h * 0.5) / zoom
  };
}

function camTargetY() {
  var top = towerTopY();
  var visH = view.h / camZoomTarget;
  return Math.min(-visH * VIEW.platformScreen, top - visH * 0.62);
}

function spawnY() {
  var visH = view.h / camZoom;
  return camTargetY() + visH * 0.12;
}

function resetGame() {
  engine = Engine.create({
    positionIterations: CFG.POSITION_ITER,
    velocityIterations: CFG.VELOCITY_ITER,
    constraintIterations: 4,
    enableSleeping: true
  });
  engine.gravity.y = CFG.GRAVITY;
  engine.timing.timeScale = 1;
  world = engine.world;

  state = {
    phase: 'playing',
    placed: [],
    current: null,
    total: 0,
    spawnTimer: 0.18,
    time: 0,
    endTimer: 0,
    thumbDataURL: null,
    dims: CATEGORIES.map(function (c) {
      return { key: c.key, name: c.name, color: c.color, score: 0 };
    })
  };

  paused = false;
  var pBtn = document.getElementById('btn-pause');
  if (pBtn) pBtn.textContent = '暫停';

  platformBodies = [];
  buildPlatform();
  camZoom = camZoomTarget = calcBaseZoom();
  camX = camXTarget = 0;
  camY = camTarget = camTargetY();
  acc = 0; lastTime = 0;

  Events.on(engine, 'collisionStart', onCollisionStart);
  updateHUD();
}

function onCollisionStart(ev) {
  var cur = state && state.current;
  if (!cur || cur.released) return;
  var pairs = ev.pairs;
  for (var i = 0; i < pairs.length; i++) {
    var a = pairs[i].bodyA.parent || pairs[i].bodyA;
    var b = pairs[i].bodyB.parent || pairs[i].bodyB;
    if (a === cur.body || b === cur.body) {
      if (cur.buffer === null) cur.buffer = CFG.CONTACT_BUFFER;
      var other = a === cur.body ? b : a;
      var v = Math.abs(cur.body.velocity.y) + (other.velocity ? Math.abs(other.velocity.y) : 0);
      audio.knock(clamp(v / 4, 0.18, 1));
      break;
    }
  }
}

function spawnWord() {
  if (!state || state.phase !== 'playing' || state.current) return;

  var cat = pick(CATEGORIES);
  var def = pick(cat.words);
  var spec = getSpec(cat, def);
  var body = makeBody(spec);

  var lim = ctrlLimitX();
  var x = clamp((Math.random() - 0.5) * arcGeom().half, -lim, lim);
  var y = spawnY();

  var sign = Math.random() < 0.5 ? -1 : 1;
  var initAngle = sign * (CFG.INIT_ANGLE_MIN + Math.random() * (CFG.INIT_ANGLE_MAX - CFG.INIT_ANGLE_MIN));

  Body.setPosition(body, { x: x, y: y });
  Body.setAngle(body, initAngle);
  Body.setVelocity(body, { x: 0, y: 0 });
  Body.setAngularVelocity(body, 0);
  Composite.add(world, body);

  state.current = {
    body: body, spec: spec, cat: cat,
    angle: initAngle, targetX: x, buffer: null, released: false
  };
}

function releaseCurrent() {
  var cur = state.current;
  if (!cur) return;
  cur.released = true;
  Body.setAngularVelocity(cur.body, cur.body.angularVelocity * 0.65);
  state.current = null;
  state.placed.push(cur.body);
  addScore(cur);
  audio.place();
  state.spawnTimer = CFG.SPAWN_DELAY;
}

function addScore(cur) {
  var pts = 1;
  state.total += pts;
  for (var i = 0; i < state.dims.length; i++) {
    if (state.dims[i].key === cur.cat.key) { state.dims[i].score += pts; break; }
  }
  saveBest(state.total);
  updateHUD();
}

function updateHUD() {
  elScore.textContent = state ? state.total : 0;
  elBestScore.textContent = bestScore;
}

function gameOver() {
  if (!state || state.phase !== 'playing') return;
  state.phase = 'ending';
  state.endTimer = 0;
  saveBest(state.total);
  updateHUD();
  audio.over();

  if (state.current) {
    Composite.remove(world, state.current.body);
    state.current = null;
  }

  var failX = FS * CFG.FAIL_X_FS;
  var kept = [];
  for (var i = 0; i < state.placed.length; i++) {
    var b = state.placed[i];
    if (b.position.y > CFG.FAIL_Y + FS || Math.abs(b.position.x) > failX + FS) {
      Composite.remove(world, b);
    } else {
      kept.push(b);
    }
  }
  state.placed = kept;

  var fit = calcTowerFit();
  camZoomTarget = fit.zoom;
  camXTarget = fit.camX;
  camTarget = fit.camY;
}

/* =========================================================
   九、輸入
   ========================================================= */
var pointers = new Map();
var keys = new Set();

function onPointerDown(e) {
  if (paused) return;
  var W = view.w, H = view.h;
  var x = e.clientX, y = e.clientY;
  var mode = null;

  if (y > H * VIEW.bandTop) {
    mode = 'move';
  } else {
    var inRot;
    if (rotSide === 'right') {
      inRot = (x > W * (1 - VIEW.rotWidth) && y > H * VIEW.rotTop && y < H * VIEW.bandTop);
    } else {
      inRot = (x < W * VIEW.rotWidth && y > H * VIEW.rotTop && y < H * VIEW.bandTop);
    }
    if (inRot) mode = 'rotate';
  }
  if (!mode) return;

  e.preventDefault();
  pointers.forEach(function (p, id) { if (p.mode === mode) pointers.delete(id); });
  pointers.set(e.pointerId, { mode: mode, x: x, y: y });
  try { stage.setPointerCapture(e.pointerId); } catch (err) {}

  audio.ensure();
}

function onPointerMove(e) {
  var p = pointers.get(e.pointerId);
  if (!p) return;
  e.preventDefault();

  var x = e.clientX, y = e.clientY;
  var dx = x - p.x, dy = y - p.y;
  p.x = x; p.y = y;

  if (paused) return;

  var cur = state && state.current;
  if (!cur || cur.released) return;

  if (p.mode === 'move') {
    var moveScale = (cur.buffer !== null ? 0.35 : 1.15) / camZoom;
    cur.targetX += dx * moveScale;
    var lim = ctrlLimitX();
    cur.targetX = clamp(cur.targetX, -lim, lim);
  } else {
    var rotScale = cur.buffer !== null ? 0.002 : 0.0085;
    cur.angle += dy * rotScale;
    if (Math.abs(dy) > 0.6) audio.tick();
  }
}

function onPointerUp(e) {
  pointers.delete(e.pointerId);
}

window.addEventListener('pointerdown', function (e) {
  if (e.target === stage) onPointerDown(e);
}, { passive: false });
window.addEventListener('pointermove', onPointerMove, { passive: false });
window.addEventListener('pointerup', onPointerUp);
window.addEventListener('pointercancel', onPointerUp);

window.addEventListener('keydown', function (e) {
  var k = e.key;
  if (k === 'ArrowLeft' || k === 'ArrowRight' || k === 'ArrowUp' || k === 'ArrowDown' || k === ' ') e.preventDefault();
  keys.add(k);
  if (!paused && state && state.current && (k === 'ArrowUp' || k === 'ArrowDown')) audio.tick();
  audio.ensure();
});
window.addEventListener('keyup', function (e) { keys.delete(e.key); });
window.addEventListener('blur', function () { keys.clear(); pointers.clear(); });

function updateInput(dt) {
  var cur = state && state.current;
  if (!cur || cur.released) return;

  var kx = 0, kr = 0;
  if (keys.has('ArrowLeft') || keys.has('a') || keys.has('A')) kx -= 1;
  if (keys.has('ArrowRight') || keys.has('d') || keys.has('D')) kx += 1;
  if (keys.has('ArrowUp') || keys.has('w') || keys.has('W')) kr -= 1;
  if (keys.has('ArrowDown') || keys.has('s') || keys.has('S')) kr += 1;

  var damp = (cur.buffer !== null ? 0.3 : 1.0) / camZoom;
  var lim = ctrlLimitX();
  var moveSpeed = FS * 3.8;
  if (kx) cur.targetX = clamp(cur.targetX + kx * moveSpeed * damp * dt, -lim, lim);
  if (kr) cur.angle += kr * 2.4 * (cur.buffer !== null ? 0.3 : 1.0) * dt;
}

/* =========================================================
   十、物理步進與規則判定
   ========================================================= */
function stepPhysics(stepMs) {
  var cur = state.current;
  if (cur && !cur.released) {
    var b = cur.body;
    if (cur.buffer === null) {
      var vx = clamp((cur.targetX - b.position.x) * CFG.CTRL_GAIN, -CFG.MAX_CTRL_VX, CFG.MAX_CTRL_VX);
      var vy = Math.min(b.velocity.y, CFG.MAX_CTRL_FALL);
      Body.setVelocity(b, { x: vx, y: vy });
      Body.setAngle(b, cur.angle);
      Body.setAngularVelocity(b, 0);
    }
  }

  for (var j = 0; j < state.placed.length; j++) {
    var pb = state.placed[j];
    if (pb.isSleeping) continue;
    var speedSq = pb.velocity.x * pb.velocity.x + pb.velocity.y * pb.velocity.y;
    if (speedSq < 0.015 && Math.abs(pb.angularVelocity) < 0.004) {
      Body.setVelocity(pb, { x: pb.velocity.x * 0.94, y: pb.velocity.y * 0.94 });
      Body.setAngularVelocity(pb, pb.angularVelocity * 0.92);
    }
  }

  var bodies = Composite.allBodies(world);
  for (var i = 0; i < bodies.length; i++) {
    var bb = bodies[i];
    if (bb.isStatic || bb.isSleeping) continue;
    if (bb.velocity.y > CFG.MAX_FALL) bb.positionPrev.y = bb.position.y - CFG.MAX_FALL;
    if (bb.velocity.y < -CFG.MAX_FALL * 1.4) bb.positionPrev.y = bb.position.y + CFG.MAX_FALL * 1.4;
  }

  Engine.update(engine, stepMs);
}

function afterPhysics(dt) {
  var cur = state.current;

  if (cur) {
    if (cur.buffer !== null) {
      cur.buffer -= dt;
      if (cur.buffer <= 0) releaseCurrent();
    }
  } else {
    state.spawnTimer -= dt;
    if (state.spawnTimer <= 0) spawnWord();
  }

  var failX = FS * CFG.FAIL_X_FS;
  for (var i = 0; i < state.placed.length; i++) {
    var b = state.placed[i];
    if (b.position.y > CFG.FAIL_Y || Math.abs(b.position.x) > failX) {
      gameOver();
      return;
    }
  }

  if (state.current && state.current.body.position.y > CFG.FAIL_Y) gameOver();
}

function afterEnding(dt) {
  state.endTimer += dt;
  if (state.endTimer >= CFG.END_ANIM) {
    state.phase = 'over';
    showResult();
  }
}

function updateCamera(dt) {
  var locked = state && (state.phase === 'ending' || state.phase === 'over');
  if (!locked) {
    camZoomTarget = calcTargetZoom();
    camTarget = camTargetY();
    camXTarget = 0;
  }
  var k = 1 - Math.exp(-3.8 * Math.min(dt, 0.05));
  camZoom += (camZoomTarget - camZoom) * k;
  camY += (camTarget - camY) * k;
  camX += (camXTarget - camX) * k;
}

/* =========================================================
   十一、主迴圈
   ========================================================= */
function tick(now) {
  requestAnimationFrame(tick);

  if (!lastTime) lastTime = now;
  var dtMs = Math.min(now - lastTime, 60);
  lastTime = now;
  var dt = dtMs / 1000;

  if (state && state.phase === 'playing' && !paused) {
    state.time += dt;
    updateInput(dt);

    acc += dtMs;
    var n = 0;
    while (acc >= STEP && n < 4) {
      stepPhysics(STEP);
      acc -= STEP;
      n++;
    }
    if (n === 4) acc = 0;

    afterPhysics(dt);
  } else if (state && state.phase === 'ending') {
    state.time += dt;

    acc += dtMs;
    var n2 = 0;
    while (acc >= STEP && n2 < 4) {
      stepPhysics(STEP);
      acc -= STEP;
      n2++;
    }
    if (n2 === 4) acc = 0;

    afterEnding(dt);
  }

  if (!paused) updateCamera(dt);
  render();
}

/* =========================================================
   十二、繪製
   ========================================================= */
function drawPaper(W, H) {
  ctx.fillStyle = '#F4F1EA';
  ctx.fillRect(0, 0, W, H);

  var g = 26 * camZoom;
  var off = ((camY * camZoom * 0.22) % g + g) % g;
  ctx.strokeStyle = 'rgba(23,21,15,0.045)';
  ctx.lineWidth = 1;
  ctx.beginPath();
  for (var x = -g; x < W + g; x += g) {
    var px = Math.round(x) + 0.5;
    ctx.moveTo(px, 0); ctx.lineTo(px, H);
  }
  for (var y = -g; y < H + g; y += g) {
    var py = Math.round(y + off) + 0.5;
    ctx.moveTo(0, py); ctx.lineTo(W, py);
  }
  ctx.stroke();

  var vg = ctx.createRadialGradient(W / 2, H * 0.4, H * 0.22, W / 2, H * 0.5, H * 0.9);
  vg.addColorStop(0, 'rgba(255,255,255,0)');
  vg.addColorStop(1, 'rgba(120,104,76,0.10)');
  ctx.fillStyle = vg;
  ctx.fillRect(0, 0, W, H);
}

function paintPlatform(c, bottomY, z) {
  var g = arcGeom();
  var N = 64;
  var i, x;

  c.beginPath();
  c.moveTo(-g.half, arcY(-g.half, g.R));
  for (i = 1; i <= N; i++) {
    x = -g.half + (2 * g.half * i) / N;
    c.lineTo(x, arcY(x, g.R));
  }
  c.lineTo(g.half, bottomY);
  c.lineTo(-g.half, bottomY);
  c.closePath();

  var grad = c.createLinearGradient(0, 0, 0, Math.min(240, Math.max(60, bottomY)));
  grad.addColorStop(0, '#E9E3D6');
  grad.addColorStop(0.45, '#DED7C6');
  grad.addColorStop(1, '#CDC5B1');
  c.fillStyle = grad;
  c.fill();

  c.beginPath();
  c.moveTo(-g.half, arcY(-g.half, g.R));
  for (i = 1; i <= N; i++) {
    x = -g.half + (2 * g.half * i) / N;
    c.lineTo(x, arcY(x, g.R));
  }
  c.strokeStyle = 'rgba(255,255,255,0.85)';
  c.lineWidth = 1.6 / z;
  c.stroke();
}

function drawPlatformSurface() {
  var visH = view.h / camZoom;
  var bottom = Math.max(180, camY + visH + 600);
  paintPlatform(ctx, bottom, camZoom);
}

function drawWordSprite(b) {
  var plugin = b.plugin;
  if (!plugin || !plugin.spec) return;
  var spec = plugin.spec;
  var off = Vector.rotate(plugin.drawOff, b.angle);

  ctx.save();
  ctx.translate(b.position.x + off.x, b.position.y + off.y);
  ctx.rotate(b.angle);
  ctx.drawImage(spec.sprite, -spec.W / 2, -spec.H / 2, spec.W, spec.H);
  ctx.restore();
}

function drawControlled(cur) {
  var b = cur.body;
  var spec = cur.spec;
  var off = Vector.rotate(b.plugin.drawOff, b.angle);
  var g = arcGeom();
  var surfaceY = Math.abs(b.position.x) <= g.half ? arcY(b.position.x, g.R) : CFG.FAIL_Y;

  ctx.save();
  ctx.setLineDash([4 / camZoom, 7 / camZoom]);
  ctx.lineWidth = 1 / camZoom;
  ctx.strokeStyle = rgba(cur.cat.color, 0.55);
  ctx.beginPath();
  ctx.moveTo(b.position.x, b.position.y + 24);
  ctx.lineTo(b.position.x, surfaceY);
  ctx.stroke();
  ctx.restore();

  ctx.save();
  ctx.shadowColor = rgba(cur.cat.color, 0.9);
  ctx.shadowBlur = 22;
  ctx.translate(b.position.x + off.x, b.position.y + off.y);
  ctx.rotate(b.angle);
  ctx.drawImage(spec.sprite, -spec.W / 2, -spec.H / 2, spec.W, spec.H);
  ctx.restore();
}

function drawRuler(W, H) {
  ctx.save();
  ctx.font = '300 9px ' + CFG.FONT_FAMILY;
  ctx.textAlign = 'left';
  ctx.textBaseline = 'middle';

  var step = 50;
  while (step * camZoom < 26 && step < 3200) step *= 2;

  var worldTop = camY;
  var worldBottom = camY + H / camZoom;
  var start = Math.floor(worldTop / step) * step;
  for (var wy = start; wy < worldBottom; wy += step) {
    var sy = (wy - camY) * camZoom;
    if (sy < 50 || sy > H - 30) continue;
    var major = Math.abs(wy % (step * 4)) < 0.001;
    ctx.strokeStyle = major ? 'rgba(23,21,15,0.22)' : 'rgba(23,21,15,0.12)';
    ctx.beginPath();
    ctx.moveTo(0, Math.round(sy) + 0.5);
    ctx.lineTo(major ? 12 : 7, Math.round(sy) + 0.5);
    ctx.stroke();
    if (major && wy < -10) {
      ctx.fillStyle = 'rgba(23,21,15,0.32)';
      ctx.fillText(((-wy) / 100).toFixed(1) + 'm', 15, sy);
    }
  }
  ctx.restore();
}

function drawZones(W, H) {
  var bandTop = H * VIEW.bandTop;
  ctx.save();

  ctx.fillStyle = 'rgba(23,21,15,0.026)';
  ctx.fillRect(0, bandTop, W, H - bandTop);
  ctx.setLineDash([6, 7]);
  ctx.strokeStyle = 'rgba(23,21,15,0.16)';
  ctx.lineWidth = 1;
  ctx.beginPath();
  ctx.moveTo(0, bandTop + 0.5);
  ctx.lineTo(W, bandTop + 0.5);
  ctx.stroke();
  ctx.setLineDash([]);

  ctx.fillStyle = 'rgba(23,21,15,1)';
  ctx.font = '500 ' + Math.round(H * 0.023) + 'px ' + CFG.FONT_FAMILY;
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillText('←  左右滑動：移動詞語  →', W * 0.4, bandTop + (H - bandTop) * 0.56);
  
  var ry0 = H * VIEW.rotTop;
  var ry1 = bandTop;
  var rw = W * VIEW.rotWidth;
  var rx = rotSide === 'right' ? W - rw : 0;

  ctx.fillStyle = 'rgba(23,21,15,0.018)';
  ctx.fillRect(rx, ry0, rw, ry1 - ry0);

  var lineX = rotSide === 'right' ? rx + 0.5 : rx + rw - 0.5;
  ctx.setLineDash([6, 7]);
  ctx.strokeStyle = 'rgba(23,21,15,0.14)';
  ctx.beginPath();
  ctx.moveTo(lineX, ry0);
  ctx.lineTo(lineX, ry1);
  ctx.stroke();
  ctx.setLineDash([]);

  ctx.save();
  ctx.translate(rx + rw / 2, (ry0 + ry1) / 2);
  ctx.rotate(-Math.PI / 2);
  ctx.fillStyle = 'rgba(23,21,15,1)';
  ctx.font = '500 ' + Math.round(H * 0.023) + 'px ' + CFG.FONT_FAMILY;
  ctx.fillText('▲  上下旋轉  ▼', 0, 0);
  ctx.restore();

  ctx.restore();
}

function drawPauseOverlay(W, H) {
  ctx.save();
  ctx.fillStyle = 'rgba(244,241,234,0.55)';
  ctx.fillRect(0, 0, W, H);
  ctx.fillStyle = 'rgba(23,21,15,0.55)';
  ctx.font = '200 ' + Math.round(H * 0.028) + 'px ' + CFG.FONT_FAMILY;
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillText('已暫停', W / 2, H * 0.48);
  ctx.font = '300 ' + Math.round(H * 0.012) + 'px ' + CFG.FONT_FAMILY;
  ctx.fillStyle = 'rgba(23,21,15,0.38)';
  ctx.fillText('點右上角「繼續」回到遊戲', W / 2, H * 0.48 + Math.round(H * 0.038));
  ctx.restore();
}

function render() {
  var W = view.w, H = view.h;
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  drawPaper(W, H);

  ctx.save();
  ctx.translate(W / 2, 0);
  ctx.scale(camZoom, camZoom);
  ctx.translate(-camX, -camY);
  drawPlatformSurface();
  if (state) {
    for (var i = 0; i < state.placed.length; i++) drawWordSprite(state.placed[i]);
    if (state.current) drawControlled(state.current);
  }
  ctx.restore();

  drawRuler(W, H);
  if (!state || state.phase === 'playing') drawZones(W, H);

  if (paused) drawPauseOverlay(W, H);
}

/* =========================================================
   十二之二、塔身縮圖
   ========================================================= */
function renderTowerImage() {
  if (!state) return null;

  var b = towerBounds();
  var bw = Math.max(b.maxX - b.minX, FS * 3);
  var bh = Math.max(b.maxY - b.minY, FS * 3);

  var aspect = clamp(bw / bh, 0.72, 1.9);
  var TH = 300;
  var TW = Math.round(TH * aspect);

  var ts = Math.min(2, window.devicePixelRatio || 1);
  var cv = document.createElement('canvas');
  cv.width = Math.round(TW * ts);
  cv.height = Math.round(TH * ts);
  var c = cv.getContext('2d');
  c.scale(ts, ts);

  c.fillStyle = '#F4F1EA';
  c.fillRect(0, 0, TW, TH);

  var gs = 26;
  c.strokeStyle = 'rgba(23,21,15,0.045)';
  c.lineWidth = 1;
  c.beginPath();
  for (var gx = 0; gx < TW; gx += gs) {
    c.moveTo(Math.round(gx) + 0.5, 0);
    c.lineTo(Math.round(gx) + 0.5, TH);
  }
  for (var gy = 0; gy < TH; gy += gs) {
    c.moveTo(0, Math.round(gy) + 0.5);
    c.lineTo(TW, Math.round(gy) + 0.5);
  }
  c.stroke();

  var z = Math.min((TW * 0.88) / bw, (TH * 0.84) / bh);
  var cxw = (b.minX + b.maxX) / 2;
  var cyw = (b.minY + b.maxY) / 2;

  c.save();
  c.translate(TW / 2, TH / 2);
  c.scale(z, z);
  c.translate(-cxw, -cyw);

  paintPlatform(c, cyw + TH / z, z);

  for (var i = 0; i < state.placed.length; i++) {
    var body = state.placed[i];
    var sp = body.plugin && body.plugin.spec;
    if (!sp) continue;
    var off = Vector.rotate(body.plugin.drawOff, body.angle);
    c.save();
    c.translate(body.position.x + off.x, body.position.y + off.y);
    c.rotate(body.angle);
    c.drawImage(sp.sprite, -sp.W / 2, -sp.H / 2, sp.W, sp.H);
    c.restore();
  }
  c.restore();

  var vg = c.createRadialGradient(TW / 2, TH * 0.42, Math.min(TW, TH) * 0.24,
                                  TW / 2, TH * 0.5, Math.max(TW, TH) * 0.82);
  vg.addColorStop(0, 'rgba(255,255,255,0)');
  vg.addColorStop(1, 'rgba(120,104,76,0.12)');
  c.fillStyle = vg;
  c.fillRect(0, 0, TW, TH);

  try {
    return cv.toDataURL('image/png');
  } catch (e) {
    return null;
  }
}

/* =========================================================
   十三、結算
   ========================================================= */
function radarSVG(dims, size) {
  var cx = size / 2, cy = size / 2 + 4, r = size * 0.275;
  var n = dims.length;
  var cap = CFG.RADAR_CAP;

  function pt(i, rad) {
    var a = -Math.PI / 2 + (i * 2 * Math.PI) / n;
    return [cx + Math.cos(a) * rad, cy + Math.sin(a) * rad];
  }

  var s = '<svg viewBox="0 0 ' + size + ' ' + size + '" xmlns="http://www.w3.org/2000/svg">';

  [0.2, 0.4, 0.6, 0.8, 1.0].forEach(function (f) {
    var pts = dims.map(function (_, i) { var p = pt(i, r * f); return p[0].toFixed(1) + ',' + p[1].toFixed(1); }).join(' ');
    var stroke = f === 1.0 ? 'rgba(23,21,15,0.24)' : 'rgba(23,21,15,0.09)';
    var sw = f === 1.0 ? '1.2' : '1';
    s += '<polygon points="' + pts + '" fill="none" stroke="' + stroke + '" stroke-width="' + sw + '"/>';
  });

  dims.forEach(function (_, i) {
    var p = pt(i, r);
    s += '<line x1="' + cx + '" y1="' + cy + '" x2="' + p[0].toFixed(1) + '" y2="' + p[1].toFixed(1) +
         '" stroke="rgba(23,21,15,0.12)" stroke-width="1"/>';
  });

  var dpts = dims.map(function (d, i) {
    var ratio = d.score > 0 ? Math.max(d.score / cap, 0.05) : 0.03;
    var p = pt(i, r * ratio);
    return p[0].toFixed(1) + ',' + p[1].toFixed(1);
  }).join(' ');
  s += '<polygon points="' + dpts + '" fill="rgba(23,21,15,0.10)" stroke="#17150F" stroke-width="1.5" stroke-linejoin="round"/>';

  dims.forEach(function (d, i) {
    var ratio = d.score > 0 ? Math.max(d.score / cap, 0.05) : 0.03;
    var p = pt(i, r * ratio);
    s += '<circle cx="' + p[0].toFixed(1) + '" cy="' + p[1].toFixed(1) + '" r="3.2" fill="' + d.color +
         '" stroke="#FBF9F4" stroke-width="1"/>';

    var labelRadius = r * Math.max(1.0, ratio) + size * 0.088;
    var lp = pt(i, labelRadius);
    var lx = lp[0].toFixed(1);
    var fsName = (size * 0.041).toFixed(1);
    var fsScore = (size * 0.043).toFixed(1);

    s += '<text x="' + lx + '" y="' + (lp[1] - 6).toFixed(1) + '" text-anchor="middle" ' +
         'dominant-baseline="middle" font-size="' + fsName + '" font-weight="300" ' +
         'font-family="Noto Sans TC,PingFang TC,Microsoft JhengHei,sans-serif" ' +
         'fill="rgba(23,21,15,0.72)">' + d.name + '</text>';

    s += '<text x="' + lx + '" y="' + (lp[1] + 8).toFixed(1) + '" text-anchor="middle" ' +
         'dominant-baseline="middle" font-size="' + fsScore + '" font-weight="400" ' +
         'font-family="Noto Sans TC,PingFang TC,Microsoft JhengHei,sans-serif" ' +
         'fill="' + d.color + '">' + d.score + ' 分</text>';
  });

  s += '</svg>';
  return s;
}

/* ─── 評語系統 ─── */
var DIM_NAMES = ['地位名聲', '健康體魄', '金錢財富', '人際相處', '自由自我'];

function V(title, body) { return { title: title, body: body }; }

var HIGH_EXTREME = [
  V('名聲教教主', '名聲跟權力對你來說是氧氣，其他方面？那些是給凡人準備的。你大概連做夢都在練自我介紹。'),
  V('肌肉至上主義者', '你把身體練成了武器，其他方面不過是順便活著的證明。你的墓誌銘大概會刻上你的體脂率。'),
  V('守財奴本尊', '錢在你手裡會發光，其他方面黯淡到讓人擔心。你的人生座右銘大概是「存到就是賺到」。'),
  V('社交變色龍', '你的三千個好友裡有兩千九百九十九個叫不出你的名字，但你覺得這叫成功。人情是你的貨幣。'),
  V('孤狼中的孤狼', '自我和成長被你點到滿，其他方面像是被流放。你不需要世界，你只需要自己一個人的宇宙。')
];

var HIGH_MILD = [
  V('名片收集狂', '名聲和權力是你最在意的東西，其他方面像是陪襯。你要的不是被喜歡，是被仰頭看。這很累，但你說值得。'),
  V('健身房釘子戶', '你把身體當成最重要的資產在經營，其他方面不是不在乎，是排後頭。你的人生清單上，第一項是「活著」。'),
  V('守財奴進階版', '財富是你最穩固的一條線，你的人生是一份精算過的資產表。別人談理想，你談複利。'),
  V('社交永動機', '朋友和關係是你最大的支柱，其他方面你都能靠人情補上。你的人生靠的不是能力，是IG裡那三千個好友。'),
  V('自我中心藝術家', '自主和成長是你最看重的東西，你不需要別人懂，你只需要自己認。別人說你孤僻，你說這是風格。')
];

var LOW_EXTREME = [
  V('無名之輩', '名聲這塊你直接歸零，好像從來沒想過要讓別人記住你。這不是謙虛，這是隱身術。'),
  V('行走的待機模式', '身體這塊你交了白卷。你不是不努力，你把所有體力都花在「不想動」這件大事上了。'),
  V('存款 -1 的男子', '金錢這塊你是零。不是你不努力，是錢在你眼裡跟紙沒兩樣——可惜紙也是要付帳的。'),
  V('社交絕緣體', '人際這塊你是真空的。不是別人不想靠近你，是你的門牌上寫著「營業時間：永不」。'),
  V('沒有自己這個人', '自我這塊你是零。你的人生像是一本由別人代筆的傳記，只是筆跡換了又換。')
];

var LOW_MILD = [
  V('邊緣人', '其他方面都不錯，就是名聲那一格空著。你好像不太在乎別人怎麼看你。這叫灑脫，也叫放棄治療。'),
  V('一日球迷', '其他方面做得再好，身體這一塊是空的。你不是不努力，是忘了照顧自己。你的身體大概已經在寫辭職信了。'),
  V('月光族', '人生過得豐富，錢包卻是扁的。你把錢看得很輕，銀行帳戶也把你看得很輕。'),
  V('社恐患者', '別人靠朋友，你靠自己。你的世界很安靜，也很完整。你大概覺得社交是一種消耗品。'),
  V('隨波逐流', '其他方面都穩，唯獨「自己」那一塊是空的。你的人生看起來是別人幫你選的，而且你好像也沒什麼意見。')
];

var HIGH_LOW = {
  '0-1': V('空殼名人', '名聲響亮，身體卻早就發出了抗議。你把自己當成品牌在經營，只是這個品牌快要過保了。'),
  '0-2': V('清高的名人', '名聲很大，錢包很小。你大概覺得談錢俗氣，但房租不這麼認為。'),
  '0-3': V('孤高的明星', '很多人認識你，但沒人真的認識你。你站在聚光燈下，台下卻沒有朋友。'),
  '0-4': V('被名聲綁架的人', '你活成了別人眼中的樣子，卻忘了自己原本長什麼樣。你的名聲比你自己還真實。'),
  '1-0': V('無名的健身狂', '身體好得能跑馬拉松，但沒幾個人記得你的名字。你大概覺得肌肉比名片更有說服力。'),
  '1-2': V('健康的窮人', '身體好、精神好，就是錢包不好。你大概覺得健康就是財富，但銀行不這麼認為。'),
  '1-3': V('孤獨的鐵人', '體魄強健，朋友很少。你把時間都花在鍛鍊自己，忘了鍛鍊關係。'),
  '1-4': V('被訓練出來的肉體', '身體很強，但那個「自己」好像被留在了健身房外面。你練出了一副好身材，卻不知道為誰而練。'),
  '2-0': V('悶聲發財的隱形富豪', '有錢，但沒人知道。你大概覺得名聲是負資產，低調才是最高級的炫富。'),
  '2-1': V('用命換錢的富翁', '錢包很鼓，身體很扁。你把命換成了錢，現在考慮要不要把錢換回命。'),
  '2-3': V('富有的孤島', '什麼都買得起，就是買不到朋友。你的人生像一座私人島嶼，風景很好，訪客很少。'),
  '2-4': V('被錢買走的人', '錢賺到了，但那個「自己」好像被當成交易的一部分賣掉了。'),
  '3-0': V('無名的萬人迷', '認識你的人不多，但認識你的人都很喜歡你。你的名氣不大，但人氣很旺。'),
  '3-1': V('被朋友照顧的病人', '朋友很多，身體很差。你的朋友大概比你還擔心你的身體。'),
  '3-2': V('靠人情過活的窮光蛋', '朋友滿天下，錢包卻空空。你的人生靠人情運轉，只是人情也有額度。'),
  '3-4': V('為別人而活的人', '朋友很多，但那些朋友認識的那個你，好像不是真正的你。'),
  '4-0': V('不在乎別人眼光的隱士', '你很清楚自己是誰，也完全不在乎別人怎麼看。你的世界只有你自己，而你覺得這樣剛好。'),
  '4-1': V('精神強大但肉體脆弱', '你的靈魂很硬，身體很軟。你大概覺得肉體只是靈魂的載體，但載體也需要保養。'),
  '4-2': V('清貧的藝術家', '有想法、有自我、有原則，就是沒錢。你的人生很貴，但你的錢包很便宜。'),
  '4-3': V('自給自足的孤狼', '你不需要別人懂你，你只需要自己懂自己。你的人生很完整，只是很安靜。')
};

var BASE_HIGH = {
  '0-1': ['名利雙修者', '名聲和身體都在高處，其他方面像是臨時湊的。你既想要面子，也不肯虧待自己。貪心，但有效。'],
  '0-2': ['上流社會預備役', '名聲和財富彼此加持，其他方面不必多言。你的人生是給別人看的，而你剛好也很享受被看。'],
  '0-3': ['社交圈領袖', '有名聲也有人緣，你不需要自己撐，光靠旁人的目光就能站得穩。你的人生是一場永不散場的派對。'],
  '0-4': ['桀驁不馴者', '你既要別人認識你，也要自己認得自己。你很難被歸類，也很難被靠近。你大概覺得這是讚美。'],
  '1-2': ['養生富翁', '身體和財富雙雙到位，其他方面像是點綴。這是最讓人嫉妒的一種偏科，因為兩樣都很難。'],
  '1-3': ['體貼硬漢', '健康和好人緣互相加持，你的強大不是為了贏，是為了陪。你大概是那種在健身房幫別人扶槓的人。'],
  '1-4': ['自律行者', '體魄和自我被同時打磨，其他方面在旁看著你把自己練成一把刀。你的人生沒有捷徑，只有重訓。'],
  '2-3': ['人脈變現家', '朋友和錢互相加持，你走到哪裡都能把關係變成資源。你的人生是一本行走的商業計畫書。'],
  '2-4': ['財務自由的靈魂', '有錢又有自我，其他方面少一點也無妨，這是你親手設計的生活。別人上班，你上線。'],
  '3-4': ['獨立社交家', '人緣和自我同時在線，你既能一個人待著，也能熱熱鬧鬧地活。你大概是那種可以一個人吃火鍋，也可以帶一桌人吃燒烤的人。']
};

var MISS_TAIL = {
  0: '名聲這塊你是空的，名字大概只出現在身分證上。',
  1: '體魄這塊你是空的，身體大概已經在寫辭職信了。',
  2: '財富這塊你是空的，錢包扁到可以當書籤。',
  3: '人緣這塊你是空的，手機通訊錄大概只有快遞員。',
  4: '自我這塊你是空的，你大概也不太確定「自己」應該長什麼樣。'
};

var THREE_HIGH = {
  '0-1-2': V('世俗三冠王', '名聲、身體、財富，一個都沒落下，其他方面還在路上。你的人生是別人羨慕的標準答案，只是答案背面還有空白。'),
  '0-1-3': V('陽光貴族', '有名有身體還有人緣，你走到哪都是焦點，只是焦點之外還有兩個位置沒坐滿。'),
  '0-1-4': V('孤傲貴族', '名聲和身體都在，自我也很清晰。你像一位有原則的貴族，只是不太需要別人。'),
  '0-2-3': V('上流社交家', '名、錢、人脈三線通吃。你的人生是一張精心設計的名片，只是名片背後還有兩行空白。'),
  '0-2-4': V('自決富豪', '有名有錢還有自己。你活得像自己寫的劇本，其他人只是來看戲的。'),
  '0-3-4': V('光芒四射的獨行者', '有人認識你，有人陪你，你自己也認得自己。剩下兩個位置，你大概覺得不需要。'),
  '1-2-3': V('健康富豪社交圈', '身體好、有錢、有人緣，你的人生是別人的勵志故事，只是故事裡少了兩個角色。'),
  '1-2-4': V('自給自足達人', '身體、財富、自我三線齊發。你不需要名聲，也不需要太多朋友，一個人就能活成一個宇宙。'),
  '1-3-4': V('溫暖的自律者', '健康、朋友、自我，你的人生像一個小太陽。名利對你來說，大概只是背景音樂。'),
  '2-3-4': V('自由的富人', '錢、朋友、自我三項俱全。你不需要名聲，也不需要證明體力，你只需要享受。')
};

var LOW_LOW = {
  '0-1': V('半隱身的人', '不在乎名聲，也不顧身體。你把力氣花在別的地方了，雖然那個「別的地方」可能也還沒找到。'),
  '0-2': V('清白的窮人', '不在乎名也不在乎錢，靠健康、朋友和自我活著。這是一種很輕的活法，輕到連房租都付不起。'),
  '0-3': V('沉默的實幹家', '不爭名不社交，靠身體、財富和自我過日子。你的世界只有你自己，而你覺得這樣剛好。'),
  '0-4': V('隨大流的人', '沒有名聲也沒有自己，但身體、財富和朋友都在。你活得挺好，只是不太像自己。你大概也不太確定「自己」應該長什麼樣。'),
  '1-2': V('清高的苦行僧', '名聲、朋友和自我都在，唯獨身體和錢包同時見底。你很精神，也很虛弱。你的墓誌銘大概是「他很快樂，但沒錢看病」。'),
  '1-3': V('孤獨的成功者', '有名、有錢、有自己，就是沒身體沒朋友。你撐得漂亮，但很孤單。你的人生像一棟裝潢精美的樣品屋。'),
  '1-4': V('體面人偶', '有名聲、有財富、有人緣，代價是身體和自我。你活成了別人喜歡的樣子，只是你自己不太喜歡。'),
  '2-3': V('有骨氣的窮人', '沒錢沒朋友，但名聲、體魄和自我都在。你不靠別人，也不靠錢。你靠的是一種很貴的尊嚴。'),
  '2-4': V('被責任綁住的人', '有地位、有健康、有人緣，卻沒錢也沒自由。你是那種把時間都給了別人的人。你的日曆上大概沒有「自己」這兩個字。'),
  '3-4': V('成功但孤獨', '財富、健康、名聲都在，就是沒朋友沒自己。你站得很高，也很安靜。你的成功像一座沒有訪客的豪宅。')
};

var THREE_LOW = {
  '0-1-2': V('清心寡慾修行者', '名、身、錢三空，剩下朋友和自我撐著。你的人生過得很省，連慾望都很省。'),
  '0-1-3': V('三無隱士', '無名、無力、無友，但你還在。這不是堅強，這是硬撐。'),
  '0-1-4': V('被世界和身體同時遺忘的人', '名聲、身體、自我三個位置都空著，你活得像是被刪掉的三行記錄。'),
  '0-2-3': V('無名無財無友的普通人', '名、錢、朋友都缺席，只剩身體和自我陪你。你的人生過得孤獨但乾淨。'),
  '0-2-4': V('被忽視的窮忙族', '名、錢、自我，你通通沒空處理。你忙著活著，忘了活得有意義。'),
  '0-3-4': V('透明的孤島', '名聲、朋友、自我都不見了。你像一座從地圖上消失的島。'),
  '1-2-3': V('體弱的邊緣窮人', '身體、財富、朋友三空。這不是倒楣，這是三重打擊。'),
  '1-2-4': V('脆弱的窮忙族', '身體、財富、自我都缺席。你的人生像一場沒排練的即興演出，而且台下沒人。'),
  '1-3-4': V('虛弱的獨居者', '身體、朋友、自我三空。你的世界只剩下一個方向還在亮。'),
  '2-3-4': V('兩袖清風的邊緣人', '錢、朋友、自我都沒到位。你的人生過得像一首沒有人聽過的歌。')
};

function buildVerdict(dims, total) {
  var s = dims.map(function (d) { return d.score; });
  var max = Math.max.apply(null, s);
  var min = Math.min.apply(null, s);
  var range = max - min;
  var avg = total / 5;

  var highIdx = [], superIdx = [], extremeIdx = [], lowIdx = [], zeroIdx = [];
  s.forEach(function (v, i) {
    if (v >= 5) highIdx.push(i);
    if (v >= 5 && total > 0 && v / total >= 0.3) superIdx.push(i);
    if (v >= 8 && total > 0 && v / total >= 0.4) extremeIdx.push(i);
    if (v <= 1) lowIdx.push(i);
    if (v === 0) zeroIdx.push(i);
  });
  var fulls = s.filter(function (v) { return v === 10; }).length;
  var lowCount = lowIdx.length;

  if (total === 0) return V('人生離線中', '五個數字全是零。你不是偏科，你是根本沒來上課。這張紙乾淨到讓人懷疑你是不是走錯遊戲了。');
  if (total === 1) return V('單點開竅', '五件事裡只有一件讓你動了一下，其他四件大概連候補都不是。你的人生像一台只跑得動一個程式的電腦，而且那個程式還是計算機。');
  if (total === 2) return V('剛睜眼', '勉強醒了，但只醒了一隻眼。你有想做的事，只是「想」的次數遠多於「做」。這不叫探索，這叫賴床。');
  if (total <= 4) return V('熱身完畢', '總算熱身完畢，但正賽還沒開始。你摸到方向了，只是方向盤還沒握穩。');
  if (total <= 6) return V('半吊子', '一半在狀態內，一半在狀態外。你的人生像打了半場好球，但忘了還有下半場。');
  if (total <= 8) return V('還在找方向盤', '有一兩件事做得還可以，其他角落一片模糊。你不是在找節奏，你是在等節奏自己來找你。可惜它通常不會，而且它也沒有你的電話。');

  if (fulls === 5) return V('五邊形完全體', '五個方面全部拉滿，沒有任何死角。這種人通常只出現在勵志書的封面，而你居然在遊戲裡遇到了。快去買彩票。');
  if (fulls === 4) return V('四角神獸', '四根柱子戳到頂，剩下一根在旁邊喘氣。你離完美只差一個「再努力一下」，而那個「一下」你大概已經知道在哪裡了。');
  if (fulls === 3) return V('三面神人', '三面神明同時降臨，另外兩面還在地上。你的高光時刻很明顯，只是有點集中。');

  if (max >= 4 && lowCount >= 4) return V('單點突破', '只有一個方面真正在運轉，其他四個都是空的。你把全部的自己押在一件事上，這叫專注，也叫走鋼索。');

  if (min >= 8 && total >= 35) return V('準神', '全員高分，只差最後幾下的精準。這不叫玩遊戲，這叫在遊戲裡修仙。');
  if (min >= 7 && total >= 30) return V('準大師', '全員站在高處，沒有掉隊的。你的人生已經可以拿出去炫耀了，只是還差一個滿分證書。');
  if (total >= 35 && min >= 5) return V('五維平衡大師', '五個方面都站在高位，沒有明顯短板。你的人生像一張精準的雷達圖，連強迫症看了都會點頭。');
  if (total >= 30 && range >= 4) return V('高分多面手', '分數很高，但結構歪歪斜斜。你不是靠均衡，是靠反應快。你的人生像一場即興演出，沒有彩排，但效果還不錯。');
  if (fulls === 2 && min >= 3 && total >= 25) return V('雙滿分異類', '兩個滿分同時出現，其他三個卻沒跟上。你的人生有兩處煙火特別燦爛，其他地方的觀眾都還沒進場。');

  if (extremeIdx.length === 1 && lowCount === 0) return HIGH_EXTREME[extremeIdx[0]];

  if (superIdx.length === 1 && lowIdx.length === 1) {
    return HIGH_LOW[superIdx[0] + '-' + lowIdx[0]];
  }

  if (superIdx.length === 1 && lowIdx.length === 0) return HIGH_MILD[superIdx[0]];

  if (zeroIdx.length === 1 && superIdx.length === 0 && max >= 4) return LOW_EXTREME[zeroIdx[0]];

  if (lowIdx.length === 1 && superIdx.length === 0 && max >= 4) return LOW_MILD[lowIdx[0]];

  if (highIdx.length >= 3) {
    var top3 = highIdx.slice().sort(function (a, b) { return s[b] - s[a]; }).slice(0, 3).sort(function (a, b) { return a - b; });
    var sum3 = s[top3[0]] + s[top3[1]] + s[top3[2]];
    if (sum3 / total >= 0.65 && lowCount === 0) {
      return THREE_HIGH[top3.join('-')];
    }
  }

  if (highIdx.length >= 2) {
    var top2 = highIdx.slice().sort(function (a, b) { return s[b] - s[a]; }).slice(0, 2).sort(function (a, b) { return a - b; });
    var sum2 = s[top2[0]] + s[top2[1]];
    if (sum2 / total >= 0.45) {
      var k2 = top2[0] + '-' + top2[1];
      var base = BASE_HIGH[k2];
      if (lowCount === 0) return V(base[0], base[1]);
      if (lowCount === 1) {
        var m1 = lowIdx[0];
        return V('缺' + DIM_NAMES[m1] + '的' + base[0], base[1] + MISS_TAIL[m1]);
      }
      var a1 = Math.min(lowIdx[0], lowIdx[1]);
      var a2 = Math.max(lowIdx[0], lowIdx[1]);
      return V('缺' + DIM_NAMES[a1] + '與' + DIM_NAMES[a2] + '的' + base[0],
               base[1] + MISS_TAIL[a1] + MISS_TAIL[a2]);
    }
  }

  if (lowIdx.length >= 3 && superIdx.length === 0 && max >= 4) {
    if (lowIdx.length === 3) {
      return THREE_LOW[lowIdx.slice().sort(function (a, b) { return a - b; }).join('-')];
    }
    return V('空心人', '大部分方面都是空的，只有一兩個角落還亮著。你的人生還在等一個開關，而那個人大概是你自己。');
  }

  if (lowIdx.length === 2 && superIdx.length === 0 && max >= 4) {
    return LOW_LOW[Math.min(lowIdx[0], lowIdx[1]) + '-' + Math.max(lowIdx[0], lowIdx[1])];
  }

  if (s.every(function (v) { return v === 5; })) {
    return V('中庸之道', '五個方面全是 5 分。這不是運氣，這是處世哲學。你的人生沒有高峰，也沒有低谷，只有一條平穩的直線。');
  }

  if (range <= 2 && total >= 9) {
    if (avg < 2.5) return V('均貧美學家', '五個方面都是矮的，但矮得很整齊。你不是偏科，你是全面還沒開始。至少你很整齊。');
    if (avg < 5.5) return V('五邊形練習生', '五個方面穩穩拿到了分數，沒有特別突出，也沒有明顯短板。你的人生正在施工中，請耐心等候。');
    return V('五邊形大師', '五個方面都到了高位，每個角都撐得住。你的人生，是一張精準的雷達圖，連數學老師看了都會鼓掌。');
  }

  if (s.every(function (v) { return v % 2 === 0; })) {
    return V('強迫症美學家', '五個分數全是偶數。這不是巧合，這是你的內心在偷偷排隊。你的人生需要對稱，連數字都要成雙。');
  }
  if (s.every(function (v) { return v % 2 === 1; })) {
    return V('不對稱美學家', '五個分數全是奇數。你的人生拒絕中庸，連數字都要站得有點偏。');
  }

  if (total >= 25) return V('多面手', '分數很高，但結構歪歪斜斜。你不是靠均衡，是靠反應快。你的人生像一場即興演出，沒有彩排，但效果還不錯。');
  if (total >= 15) return V('走鋼索的人', '在五股力量之間來回調整，每一步都走得驚心動魄。你的人生是一場持續的走鋼索，而且你還沒掉下來。');
  return V('隨緣型人生拼貼者', '有高有低，有歪有正。你的人生不好看，但很真實。不是設計出來的，是活出來的，而且活得還算自在。');
}

function showResult() {
  var dims = state.dims;

  var wrap = document.getElementById('thumb-wrap');
  var img = document.getElementById('result-thumb');
  var url = null;
  try { url = renderTowerImage(); } catch (e) { url = null; }
  if (url) {
    state.thumbDataURL = url;
    img.src = url;
    wrap.classList.remove('hidden');
  } else {
    state.thumbDataURL = null;
    wrap.classList.add('hidden');
  }

  document.getElementById('radar').innerHTML = radarSVG(dims, 288);
  document.getElementById('final-score').textContent = state.total;
  document.getElementById('final-best').textContent = '最高 ' + bestScore + ' 分';

  var v = buildVerdict(dims, state.total);
  document.getElementById('v-title').textContent = '【' + v.title + '】';
  document.getElementById('v-body').textContent = v.body;

  document.getElementById('dim-list').innerHTML = dims.map(function (d) {
    return '<div class="dim-row"><span class="dot" style="background:' + d.color + '"></span>' +
           '<span class="dim-name">' + d.name + '</span>' +
           '<span class="dim-score">' + d.score + ' 分</span></div>';
  }).join('');

  var shareBtn = document.getElementById('btn-share');
  shareBtn.textContent = '分享個人生';
  shareBtn.disabled = false;

  document.getElementById('layer-over').classList.remove('hidden');
}

/* =========================================================
   十三之二、分享（結果頁截圖 + 網站連結 + IG 帳號）
   ========================================================= */

/* 取得當前網站網址（去掉查詢參數與 hash，保持乾淨） */
function getSiteURL() {
  try {
    return location.origin + location.pathname;
  } catch (e) {
    return '';
  }
}

/* 預載 html2canvas（若 CDN 已在 head 載入，直接回傳） */
function ensureHtml2Canvas() {
  return new Promise(function (resolve, reject) {
    if (window.html2canvas) { resolve(window.html2canvas); return; }
    var s = document.createElement('script');
    s.src = 'https://cdn.jsdelivr.net/npm/html2canvas@1.4.1/dist/html2canvas.min.js';
    s.onload = function () { resolve(window.html2canvas); };
    s.onerror = function () { reject(new Error('html2canvas load failed')); };
    document.head.appendChild(s);
  });
}

/* 截取結果卡片（隱藏按鈕區、暫時移除卡片高度限制，保持完整內容） */
function captureResultCard() {
  return ensureHtml2Canvas().then(function (h2c) {
    var card = document.querySelector('#layer-over .card');
    if (!card) return null;

    var actions = card.querySelector('.actions');
    var oldActionsDisplay = actions ? actions.style.display : null;
    if (actions) actions.style.display = 'none';

    var oldMaxH = card.style.maxHeight;
    var oldOverflow = card.style.overflow;
    var oldShadow = card.style.boxShadow;
    card.style.maxHeight = 'none';
    card.style.overflow = 'visible';
    card.style.boxShadow = 'none';

    return h2c(card, {
      backgroundColor: '#FBF9F4',
      scale: 2,
      useCORS: true,
      logging: false
    }).then(function (canvas) {
      if (actions) actions.style.display = oldActionsDisplay || '';
      card.style.maxHeight = oldMaxH;
      card.style.overflow = oldOverflow;
      card.style.boxShadow = oldShadow;
      return canvas.toDataURL('image/png');
    }).catch(function () {
      if (actions) actions.style.display = oldActionsDisplay || '';
      card.style.maxHeight = oldMaxH;
      card.style.overflow = oldOverflow;
      card.style.boxShadow = oldShadow;
      return null;
    });
  }).catch(function () { return null; });
}

function dataURLtoBlob(dataURL) {
  var parts = dataURL.split(',');
  var mime = parts[0].match(/:(.*?);/)[1];
  var bin = atob(parts[1]);
  var arr = new Uint8Array(bin.length);
  for (var i = 0; i < bin.length; i++) arr[i] = bin.charCodeAt(i);
  return new Blob([arr], { type: mime });
}

/* 分享文字：成績 → 網站連結 → IG 帳號（各自獨立一行） */
function buildShareText() {
  if (!state) return '滿級人類';
  var v = buildVerdict(state.dims, state.total);
  var parts = [];
  parts.push('我在「滿級人類」堆了 ' + state.total + ' 分，獲得了【' + v.title + '】的稱號。最高紀錄 ' + bestScore + ' 分，來挑戰看看吧！');
  var url = getSiteURL();
  if (url) parts.push(url);
  parts.push(IG_HANDLE);
  return parts.join('\n\n');
}

function downloadImage(dataURL) {
  try {
    var a = document.createElement('a');
    a.href = dataURL;
    a.download = '滿級人類-' + (state ? state.total : 0) + '分.png';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    showToast('已儲存結果圖片');
  } catch (e) {
    showToast('儲存失敗，請手動截圖');
  }
}

function shareResult() {
  var shareBtn = document.getElementById('btn-share');
  var originalText = shareBtn.textContent;
  shareBtn.disabled = true;
  shareBtn.textContent = '準備分享⋯⋯';

  captureResultCard().then(function (dataURL) {
    shareBtn.disabled = false;
    shareBtn.textContent = originalText;

    var text = buildShareText();
    var blob = null;
    try { if (dataURL) blob = dataURLtoBlob(dataURL); } catch (e) { blob = null; }

    var file = null;
    if (blob && typeof File === 'function') {
      try { file = new File([blob], 'manji-renlei.png', { type: 'image/png' }); } catch (e) { file = null; }
    }

    if (navigator.share) {
      var payload;
      if (file && navigator.canShare && navigator.canShare({ files: [file] })) {
        payload = { files: [file], text: text, title: '滿級人類' };
      } else {
        payload = { text: text, title: '滿級人類' };
      }
      navigator.share(payload).catch(function (err) {
        if (!err || err.name !== 'AbortError') fallbackShare(text, dataURL);
      });
      return;
    }
    fallbackShare(text, dataURL);
  });
}

function fallbackShare(text, dataURL) {
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(text).then(function () {
      if (dataURL) downloadImage(dataURL);
      else showToast('已複製分享文字');
    }).catch(function () {
      if (dataURL) downloadImage(dataURL);
      else showToast('複製失敗，請手動截圖');
    });
    return;
  }
  if (dataURL) downloadImage(dataURL);
  else showToast('此瀏覽器不支援快速分享');
}

/* =========================================================
   十三之三、廣告視窗
   ========================================================= */
function showAd() {
  var layerAd = document.getElementById('layer-ad');
  if (!layerAd) return;
  markAdSeen();
  layerAd.classList.remove('hidden');
}

function closeAdAndRestart() {
  document.getElementById('layer-ad').classList.add('hidden');
  document.getElementById('layer-over').classList.add('hidden');
  resetGame();
}

/* =========================================================
   十四、UI 綁定與啟動
   ========================================================= */
function bindUI() {
  var btnMute = document.getElementById('btn-mute');
  var btnFlip = document.getElementById('btn-flip');
  var btnPause = document.getElementById('btn-pause');

  var igLinks = document.querySelectorAll('a.ig-link');
  for (var i = 0; i < igLinks.length; i++) {
    igLinks[i].href = IG_URL;
  }

  /* 音效開關 */
  btnMute.addEventListener('click', function () {
    audio.muted = !audio.muted;
    btnMute.textContent = '音效：' + (audio.muted ? '關' : '開');
    if (!audio.muted) audio.ensure();
  });

  /* 旋轉控制帶左右切換 */
  btnFlip.addEventListener('click', function () {
    rotSide = rotSide === 'right' ? 'left' : 'right';
    btnFlip.textContent = '旋轉：' + (rotSide === 'right' ? '右' : '左');
  });

  /* 暫停 / 繼續 */
  btnPause.addEventListener('click', function () {
    if (!state || state.phase !== 'playing') return;
    paused = !paused;
    btnPause.textContent = paused ? '繼續' : '暫停';
    if (!paused) lastTime = 0;
  });

  document.getElementById('btn-start').addEventListener('click', function () {
    document.getElementById('layer-start').classList.add('hidden');
    audio.ensure();
    resetGame();
  });

  document.getElementById('btn-again').addEventListener('click', function () {
    if (!hasSeenAd()) {
      showAd();
    } else {
      document.getElementById('layer-over').classList.add('hidden');
      resetGame();
    }
  });

  document.getElementById('btn-ad-close').addEventListener('click', function () {
    closeAdAndRestart();
  });

  document.getElementById('btn-share').addEventListener('click', function () {
    shareResult();
  });

  window.addEventListener('resize', function () {
    resize();
    if (engine && world) buildPlatform();
    if (!(state && (state.phase === 'ending' || state.phase === 'over'))) {
      camZoomTarget = calcTargetZoom();
      camY = camTargetY();
    }
  });

  document.addEventListener('visibilitychange', function () {
    if (!document.hidden) lastTime = 0;
  });
}

function warmupSpecs() {
  for (var i = 0; i < CATEGORIES.length; i++) {
    var cat = CATEGORIES[i];
    for (var j = 0; j < cat.words.length; j++) getSpec(cat, cat.words[j]);
  }
}

function boot() {
  resize();
  bindUI();
  updateHUD();
  camZoom = camZoomTarget = calcTargetZoom();
  camY = camTarget = camTargetY();
  camX = camXTarget = 0;

  var ready = document.fonts && document.fonts.ready ? document.fonts.ready : Promise.resolve();
  var timeout = new Promise(function (r) { setTimeout(r, 1400); });
  Promise.race([ready, timeout]).then(function () {
    resize();
    camZoom = camZoomTarget = calcTargetZoom();
    camY = camTarget = camTargetY();
    warmupSpecs();

    /* 背景預載 html2canvas，避免第一次分享時卡頓 */
    setTimeout(function () { ensureHtml2Canvas(); }, 1800);

    requestAnimationFrame(tick);
  });
}

boot();

})();
</script>
</body>
</html>
