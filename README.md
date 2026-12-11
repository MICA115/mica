[Uploading 東大門代購計算機 (葡萄紫).html…]()
<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>東大門代購計算機</title>
<meta name="claude:search" content="韓幣購物計算機，專為東大門代購使用。輸入商品韓幣單價、數量與重量，依東大門匯率、3% 代付服務費、空運運費、包裝箱與通關稅，算出台幣總成本、每件成本與建議售價。也可稱代購報價計算器、韓國代購成本試算。">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700&family=Nunito:wght@700;800&display=swap">
<style>
/* Layout: inputs on the left (items, then rates), a sticky cost ledger on the right; on phones the ledger follows and a bottom bar keeps the total in view. */
:root {
  --bg: #F1EEF4;
  --surface: #FFFFFF;
  --field: #F7F5F9;
  --ink: #3B3347;
  --muted: #766C84;
  --line: #DDD6E5;
  --accent: #7B5C9E;
  --accent-ink: #FFFFFF;
  --accent-soft: #E9E2F1;
  --good: #3A8472;
  --font-text: "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", system-ui, sans-serif;
  --font-num: "Nunito", "Noto Sans TC", system-ui, sans-serif;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #1E1A26; --surface: #282231; --field: #322B3C; --ink: #EEE9F4; --muted: #B5ABC3;
    --line: #433A52; --accent: #B79AD6; --accent-ink: #1E1428; --accent-soft: #3A3048; --good: #7FCDB8;
    color-scheme: dark;
  }
}
:root[data-theme="dark"] {
  --bg: #1E1A26; --surface: #282231; --field: #322B3C; --ink: #EEE9F4; --muted: #B5ABC3;
  --line: #433A52; --accent: #B79AD6; --accent-ink: #1E1428; --accent-soft: #3A3048; --good: #7FCDB8;
  color-scheme: dark;
}
* { box-sizing: border-box; }
body {
  background: var(--bg); color: var(--ink); font-family: var(--font-text); font-size: 15px; line-height: 1.6;
  padding-block: 28px 96px;
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
}
.wrap { max-width: 1080px; margin: 0 auto; }
header { display: flex; flex-direction: column; gap: 6px; margin-bottom: 22px; }
.eyebrow { align-self: flex-start; font-family: var(--font-num); font-size: 12.5px; letter-spacing: .08em; color: var(--accent); background: var(--accent-soft); border-radius: 999px; padding: 3px 12px; font-weight: 800; }
h1 { margin: 0; font-size: clamp(26px, 5vw, 36px); line-height: 1.2; text-wrap: balance; letter-spacing: .01em; }
.sub { margin: 0; color: var(--muted); max-width: 60ch; }
.grid { display: grid; grid-template-columns: minmax(0, 1fr); gap: 20px; align-items: start; }
@media (min-width: 900px) { .grid { grid-template-columns: minmax(0, 1fr) 380px; } .aside { position: sticky; top: 20px; } .bar { display: none !important; } body { padding-bottom: 40px; } }
.main { display: flex; flex-direction: column; gap: 20px; min-width: 0; }
.panel { background: var(--surface); border: 2px solid var(--line); border-radius: 24px; padding: 20px; min-width: 0; box-shadow: 0 5px 0 var(--line); }
h2 { margin: 0 0 4px; font-size: 17px; }
.hint { margin: 0 0 14px; color: var(--muted); font-size: 13px; }
label { display: block; font-size: 12.5px; color: var(--muted); margin-bottom: 4px; }
input[type=number], input[type=text], input[type=date] {
  width: 100%; min-width: 0; font: inherit; font-family: var(--font-num); color: var(--ink); background: var(--field);
  border: 2px solid var(--line); border-radius: 14px; padding: 8px 12px;
}
input[type=text] { font-family: var(--font-text); }
input:focus-visible, button:focus-visible, summary:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
input[type=range] { width: 100%; accent-color: var(--accent); }
.items { display: flex; flex-direction: column; gap: 12px; }
.item { border: 2px dashed var(--line); border-radius: 18px; padding: 12px; display: grid; gap: 10px; background: var(--field); }
.item input[type=number], .item input[type=text] { background: var(--surface); }
.item .r1 { display: grid; grid-template-columns: minmax(0, 1fr) auto; gap: 10px; align-items: end; }
.item .r2 { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 10px; }
.item .r3 { display: flex; flex-wrap: wrap; gap: 4px 18px; font-size: 13px; color: var(--muted); }
.item .r3 b { font-family: var(--font-num); color: var(--ink); font-weight: 700; font-variant-numeric: tabular-nums; }
.item .r3 b.sell { color: var(--good); }
.del { border: 2px solid var(--line); background: var(--surface); color: var(--muted); border-radius: 999px; padding: 7px 14px; font: inherit; cursor: pointer; }
.del:hover { color: var(--accent); border-color: var(--accent); }
.add { margin-top: 12px; width: 100%; border: 2px dashed var(--accent); background: var(--accent-soft); color: var(--accent); border-radius: 999px; padding: 10px; font: inherit; font-weight: 700; cursor: pointer; }
.add:hover { border-color: var(--accent); color: var(--accent); }
.sample { font-size: 12px; color: var(--muted); margin: 10px 0 0; }
.cols { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 16px; }
.field .big { font-family: var(--font-num); font-weight: 700; font-size: 18px; font-variant-numeric: tabular-nums; }
.field small { color: var(--muted); display: block; font-size: 12px; margin-top: 2px; }
.field .row { display: flex; justify-content: space-between; align-items: baseline; gap: 8px; }
details { margin-top: 16px; border-top: 1px solid var(--line); padding-top: 12px; }
summary { cursor: pointer; font-weight: 500; }
details .cols { margin-top: 12px; }
/* ledger */
.total { margin: 0; font-family: var(--font-num); font-size: clamp(34px, 8vw, 44px); line-height: 1.1; font-weight: 700; font-variant-numeric: tabular-nums; color: var(--accent); }
.range { margin: 4px 0 0; color: var(--muted); font-size: 13px; font-variant-numeric: tabular-nums; }
.ledger { width: 100%; border-collapse: collapse; margin-top: 14px; font-size: 14px; }
.ledger td { padding: 7px 0; border-top: 2px dotted var(--line); vertical-align: top; }
.ledger td:last-child { text-align: right; font-family: var(--font-num); font-variant-numeric: tabular-nums; font-weight: 500; white-space: nowrap; }
.ledger .d { display: block; color: var(--muted); font-size: 12px; }
.ledger tr.sum td { font-weight: 700; border-top: 2px solid var(--ink); }
.eta { margin: 14px 0 0; padding: 10px 14px; border-radius: 16px; background: var(--accent-soft); font-size: 13.5px; }
.eta b { font-family: var(--font-num); }
.err { margin: 12px 0 0; color: var(--accent); font-size: 13px; }
.copy { margin-top: 14px; width: 100%; border: 0; border-radius: 999px; background: var(--accent); color: var(--accent-ink); padding: 11px; font: inherit; font-weight: 700; cursor: pointer; }
.copy:hover { filter: brightness(1.06); }
#quote { display: none; width: 100%; margin-top: 10px; min-height: 130px; font: inherit; font-size: 13px; background: var(--field); color: var(--ink); border: 1px solid var(--line); border-radius: 6px; padding: 8px; }
.bar {
  position: fixed; left: 0; right: 0; bottom: 0; z-index: 20; background: var(--surface); border-top: 2px solid var(--line); border-radius: 22px 22px 0 0;
  display: flex; align-items: center; justify-content: space-between; gap: 12px;
  padding-top: 10px; padding-bottom: calc(10px + env(safe-area-inset-bottom, 0px));
  padding-left: max(16px, env(safe-area-inset-left, 0px)); padding-right: max(16px, env(safe-area-inset-right, 0px));
}
.bar span { font-size: 12.5px; color: var(--muted); }
.bar strong { font-family: var(--font-num); font-size: 22px; color: var(--accent); font-variant-numeric: tabular-nums; }
.bar a { color: var(--ink); font-weight: 500; font-size: 14px; }
@media (prefers-reduced-motion: no-preference) { .copy, .del, .add { transition: filter .15s, color .15s, border-color .15s; } }
</style>

<div class="wrap">
  <header>
    <div class="eyebrow">東大門代購 · Dongdaemun</div>
    <h1>韓幣購物計算機 🛍️</h1>
    <p class="sub">填入商品韓幣價格與重量，自動加上代付服務費、空運運費、包裝箱與通關稅，換算成台幣總成本與每件建議售價。</p>
  </header>

  <div class="grid">
    <div class="main">
      <section class="panel" aria-labelledby="h-items">
        <h2 id="h-items">🛒 商品清單</h2>
        <p class="hint">單價填韓幣；單件重量用來分攤運費與通關稅，沒填重量的商品不分攤。</p>
        <div class="items" id="items"></div>
        <button class="add" id="add" type="button">＋ 新增商品</button>
        <p class="sample" id="sample">目前是範例商品，直接改掉即可。</p>
      </section>

      <section class="panel" aria-labelledby="h-rate">
        <h2 id="h-rate">💱 匯率與費用</h2>
        <p class="hint">匯率寫法：1 台幣可換多少韓幣。東大門匯率會比明洞低 1～1.5。</p>
        <div class="cols">
          <div class="field">
            <label for="myeong">明洞匯率（₩ / NT$1）</label>
            <input id="myeong" type="number" inputmode="decimal" step="0.1" min="1" value="40">
          </div>
          <div class="field">
            <div class="row"><label for="disc">東大門折讓</label><span class="big" id="discOut">1.25</span></div>
            <input id="disc" type="range" min="1" max="1.5" step="0.05" value="1.25">
            <small>東大門匯率 <b id="dRate" style="font-family:var(--font-num)">38.75</b>（落在 <span id="dRange">38.5～39</span>）</small>
          </div>
          <div class="field">
            <div class="row"><label for="customs">通關稅（NT$ / kg）</label><span class="big" id="customsOut">50</span></div>
            <input id="customs" type="range" min="35" max="60" step="1" value="50">
            <small>實際約 35～60，拉高一點當作零頭預留</small>
          </div>
          <div class="field">
            <label for="boxes">包裝箱數量（個）</label>
            <input id="boxes" type="number" inputmode="numeric" step="1" min="0" value="1">
          </div>
          <div class="field">
            <label for="markup">代購加成（%）</label>
            <input id="markup" type="number" inputmode="decimal" step="1" min="0" value="10">
            <small>用來算每件建議售價，不想加就填 0</small>
          </div>
          <div class="field">
            <label for="shipDate">寄出日期</label>
            <input id="shipDate" type="date">
            <small>空運約 3～5 天抵達台灣</small>
          </div>
        </div>
        <details>
          <summary>進階：服務費與運費設定</summary>
          <div class="cols">
            <div class="field"><label for="fee">代付服務費（%）</label><input id="fee" type="number" inputmode="decimal" step="0.5" min="0" value="3"></div>
            <div class="field"><label for="freight">空運未包稅（₩ / kg）</label><input id="freight" type="number" inputmode="numeric" step="100" min="0" value="6200"></div>
            <div class="field"><label for="boxPrice">包裝箱（₩ / 個）</label><input id="boxPrice" type="number" inputmode="numeric" step="100" min="0" value="3500"></div>
          </div>
        </details>
      </section>
    </div>

    <aside class="aside panel" id="result" aria-live="polite">
      <h2>🧾 預估總成本</h2>
      <p class="total" id="total">NT$0</p>
      <p class="range" id="range"></p>
      <table class="ledger" id="ledger"></table>
      <p class="err" id="err" hidden></p>
      <p class="eta" id="eta"></p>
      <button class="copy" id="copy" type="button">複製報價內容</button>
      <textarea id="quote" readonly aria-label="報價內容"></textarea>
    </aside>
  </div>
</div>

<div class="bar">
  <div><span>預估總成本</span><br><strong id="barTotal">NT$0</strong></div>
  <a href="#result">看明細</a>
</div>

<script>
const $ = id => document.getElementById(id);
const TWD = n => 'NT$' + Math.round(n).toLocaleString('en-US');
const KRW = n => '₩' + Math.round(n).toLocaleString('en-US');
const KG = n => (Math.round(n * 100) / 100).toString();

let nextId = 2;
let items = [
  { id: 1, name: '針織外套', price: 35000, qty: 2, w: 0.6 }
];
let sampleOn = true;

// CALC-START
function calc(items, s, disc, customsRate) {
  const goods = items.reduce((a, i) => a + i.price * i.qty, 0);
  const wt = items.reduce((a, i) => a + i.w * i.qty, 0);
  const fee = goods * s.fee / 100;
  const billable = goods > 0 ? wt : 0;
  const ship = billable * s.freight;
  const box = goods > 0 ? s.boxes * s.boxPrice : 0;
  const rate = s.myeong - disc;
  const t = k => k / rate;
  const o = { goods, wt, fee, billable, ship, box, rate };
  o.tGoods = t(goods); o.tFee = t(fee); o.tShip = t(ship); o.tBox = t(box);
  o.customs = wt * customsRate;
  o.krwTotal = goods + fee + ship + box;
  o.total = o.tGoods + o.tFee + o.tShip + o.tBox + o.customs;
  return o;
}
function unitCost(i, r, s) {
  const shared = r.tShip + r.tBox + r.customs;
  let share = 0;
  if (r.wt > 0) share = shared * i.w / r.wt;
  else if (r.goods > 0) share = shared * i.price / r.goods;
  return i.price * (1 + s.fee / 100) / r.rate + share;
}
// CALC-END

function num(id) { const v = parseFloat($(id).value); return isFinite(v) && v >= 0 ? v : 0; }
function settings() {
  return { myeong: num('myeong'), fee: num('fee'), freight: num('freight'), boxes: num('boxes'), boxPrice: num('boxPrice') };
}

function rowHTML(it) {
  return '<div class="r1"><div><label for="n' + it.id + '">商品名稱</label><input id="n' + it.id + '" type="text" data-k="name" placeholder="例如：針織外套"></div>' +
    '<button class="del" type="button" data-del="' + it.id + '" aria-label="刪除此商品">刪除</button></div>' +
    '<div class="r2"><div><label for="p' + it.id + '">單價（₩）</label><input id="p' + it.id + '" type="number" inputmode="numeric" min="0" step="100" data-k="price"></div>' +
    '<div><label for="q' + it.id + '">數量</label><input id="q' + it.id + '" type="number" inputmode="numeric" min="0" step="1" data-k="qty"></div>' +
    '<div><label for="w' + it.id + '">單件重（kg）</label><input id="w' + it.id + '" type="number" inputmode="decimal" min="0" step="0.05" data-k="w"></div></div>' +
    '<div class="r3"><span>單件成本 <b data-out="cost">NT$0</b></span><span>建議售價 <b class="sell" data-out="sell">NT$0</b></span></div>';
}
function renderItems() {
  const box = $('items');
  box.innerHTML = '';
  items.forEach(it => {
    const el = document.createElement('div');
    el.className = 'item';
    el.dataset.id = it.id;
    el.innerHTML = rowHTML(it);
    el.querySelector('[data-k=name]').value = it.name;
    el.querySelector('[data-k=price]').value = it.price;
    el.querySelector('[data-k=qty]').value = it.qty;
    el.querySelector('[data-k=w]').value = it.w;
    box.appendChild(el);
  });
}

function recalc() {
  const s = settings();
  const disc = parseFloat($('disc').value);
  const cust = parseFloat($('customs').value);
  const markup = num('markup');
  $('discOut').textContent = disc.toFixed(2);
  $('customsOut').textContent = cust;
  $('dRate').textContent = (s.myeong - disc).toFixed(2);
  $('dRange').textContent = (s.myeong - 1.5) + '～' + (s.myeong - 1);

  const err = $('err');
  if (s.myeong - 1.5 <= 0) {
    err.hidden = false; err.textContent = '明洞匯率需大於 1.5，請重新輸入。';
    $('total').textContent = '—'; $('barTotal').textContent = '—'; return;
  }
  err.hidden = true;

  const r = calc(items, s, disc, cust);
  const best = calc(items, s, 1, 35);
  const worst = calc(items, s, 1.5, 60);
  const total = Math.ceil(r.total);
  $('total').textContent = TWD(total);
  $('barTotal').textContent = TWD(total);
  $('range').textContent = r.goods > 0 ? '預估區間 ' + TWD(Math.ceil(best.total)) + ' ～ ' + TWD(Math.ceil(worst.total)) : '';

  const lines = [
    ['商品費用', KRW(r.goods) + ' ÷ ' + r.rate.toFixed(2), TWD(r.tGoods)],
    ['代付服務費 ' + s.fee + '%', KRW(r.fee), TWD(r.tFee)],
    ['國際運費（空運）', KG(r.wt) + 'kg × ' + KRW(s.freight) + '｜備註：5kg 起寄，未滿以 5kg 計', TWD(r.tShip)],
    ['包裝箱', s.boxes + ' 個 × ' + KRW(s.boxPrice), TWD(r.tBox)],
    ['通關稅預估', KG(r.wt) + 'kg × NT$' + cust, TWD(r.customs)]
  ];
  $('ledger').innerHTML = lines.map(l => '<tr><td>' + l[0] + '<span class="d">' + l[1] + '</span></td><td>' + l[2] + '</td></tr>').join('') +
    '<tr class="sum"><td>總成本<span class="d">韓幣合計 ' + KRW(r.krwTotal) + '（不含通關稅）</span></td><td>' + TWD(total) + '</td></tr>';

  document.querySelectorAll('.item').forEach(el => {
    const it = items.find(x => x.id === +el.dataset.id);
    if (!it) return;
    const c = r.goods > 0 || r.wt > 0 ? unitCost(it, r, s) : 0;
    el.querySelector('[data-out=cost]').textContent = TWD(Math.ceil(c));
    el.querySelector('[data-out=sell]').textContent = TWD(Math.ceil(c * (1 + markup / 100)));
  });

  const sd = $('shipDate').value;
  if (sd) {
    const base = new Date(sd + 'T00:00:00');
    const f = d => (d.getMonth() + 1) + '/' + d.getDate();
    const a = new Date(base); a.setDate(a.getDate() + 3);
    const b = new Date(base); b.setDate(b.getDate() + 5);
    $('eta').innerHTML = '空運約 3～5 天抵達，預計 <b>' + f(a) + ' ～ ' + f(b) + '</b> 到台灣。';
  } else {
    $('eta').textContent = '空運寄出約 3～5 天抵達台灣。';
  }
  window.__r = { r, s, cust, markup, total };
}

function quoteText() {
  const { r, s, markup, total } = window.__r;
  const out = ['【東大門代購報價】'];
  items.forEach(it => {
    if (!it.price) return;
    const c = unitCost(it, r, s);
    out.push((it.name || '商品') + ' ' + KRW(it.price) + ' × ' + it.qty + '：每件 ' + TWD(Math.ceil(c * (1 + markup / 100))));
  });
  out.push('總成本預估：' + TWD(total));
  out.push('東大門匯率 ' + r.rate.toFixed(2) + '，空運約 3～5 天抵達台灣');
  return out.join('\n');
}

document.addEventListener('input', e => {
  const t = e.target;
  if (t.closest && t.closest('.item') && t.dataset.k) {
    const it = items.find(x => x.id === +t.closest('.item').dataset.id);
    if (it) {
      it[t.dataset.k] = t.dataset.k === 'name' ? t.value : Math.max(0, parseFloat(t.value) || 0);
      if (sampleOn) { sampleOn = false; $('sample').hidden = true; }
    }
  }
  recalc();
});
document.addEventListener('click', e => {
  const d = e.target.closest('[data-del]');
  if (d) {
    items = items.filter(x => x.id !== +d.dataset.del);
    renderItems(); recalc();
  }
});
$('add').addEventListener('click', () => {
  items.push({ id: nextId++, name: '', price: 0, qty: 1, w: 0.5 });
  renderItems(); recalc();
  const last = $('items').lastElementChild;
  if (last) last.querySelector('[data-k=name]').focus();
});
$('copy').addEventListener('click', async () => {
  const text = quoteText();
  const ta = $('quote');
  ta.value = text;
  try {
    await navigator.clipboard.writeText(text);
    $('copy').textContent = '已複製';
    setTimeout(() => { $('copy').textContent = '複製報價內容'; }, 1600);
  } catch (e) {
    ta.style.display = 'block'; ta.focus(); ta.select();
    $('copy').textContent = '請長按或 Ctrl+C 複製下方文字';
  }
});

(function init() {
  const d = new Date();
  const p = n => String(n).padStart(2, '0');
  $('shipDate').value = d.getFullYear() + '-' + p(d.getMonth() + 1) + '-' + p(d.getDate());
  renderItems();
  recalc();
})();
</script>

</body></html>
