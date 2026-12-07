<!doctype html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Giving Directions - Homework</title>
<style>
  :root {
    --bg: #f6f7fb; --card: #fff; --ink: #1f2937; --muted: #6b7280;
    --accent: #4f46e5; --accent-soft: #eef2ff;
    --green: #16a34a; --green-soft: #dcfce7;
    --red: #dc2626; --red-soft: #fee2e2;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: Inter, system-ui, sans-serif; background: var(--bg); color: var(--ink); line-height: 1.55; padding-bottom: 60px; }
  header { background: linear-gradient(135deg, #4f46e5, #7c3aed); color: #fff; padding: 28px 20px 22px; text-align: center; }
  header h1 { font-size: 1.6rem; margin-bottom: 4px; }
  header p { opacity: .9; font-size: .95rem; }
  .wrap { max-width: 820px; margin: 0 auto; padding: 0 16px; }
  .card { background: var(--card); border-radius: 14px; padding: 22px; margin: 18px 0; box-shadow: 0 1px 3px rgba(0,0,0,.07); }
  h2 { font-size: 1.2rem; margin-bottom: 4px; }
  .sub { color: var(--muted); font-size: .9rem; margin-bottom: 14px; }
  .badge { display: inline-block; font-size: .72rem; font-weight: 600; padding: 3px 10px; border-radius: 999px; margin-bottom: 10px; text-transform: uppercase; letter-spacing: .04em; background: var(--accent-soft); color: var(--accent); }
  table.ref { width: 100%; border-collapse: collapse; font-size: .92rem; }
  table.ref th, table.ref td { text-align: left; padding: 7px 10px; border-bottom: 1px solid #eef0f4; }
  table.ref th { font-size: .78rem; text-transform: uppercase; color: var(--muted); }
  .match-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
  .match-item { padding: 11px; border: 1.5px solid #d1d5db; border-radius: 10px; background: #fff; cursor: pointer; font-size: .9rem; text-align: center; font-family: inherit; }
  .match-item.sel { border-color: var(--accent); background: var(--accent-soft); }
  .match-item.ok { border-color: var(--green); background: var(--green-soft); cursor: default; }
  .match-item.err { border-color: var(--red); background: var(--red-soft); }
  .typo { margin-bottom: 16px; font-size: .97rem; }
  .typo input { font-family: inherit; font-size: .95rem; border: 1.5px solid #d1d5db; border-radius: 8px; padding: 5px 10px; width: 140px; }
  .typo.right input { border-color: var(--green); background: var(--green-soft); }
  .typo.wrong input { border-color: var(--red); background: var(--red-soft); }
  .fb { font-size: .82rem; margin-top: 3px; min-height: 16px; }
  .fb.ok { color: var(--green); } .fb.no { color: var(--red); }
  .order-line { min-height: 46px; border: 2px dashed #c7d2fe; border-radius: 10px; padding: 6px; display: flex; flex-wrap: wrap; gap: 8px; align-items: center; background: var(--accent-soft); margin-bottom: 8px; }
  .order-words { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 4px; }
  .word-chip { padding: 7px 13px; border: 1.5px solid var(--accent); color: var(--accent); border-radius: 999px; background: #fff; cursor: pointer; font-size: .9rem; font-family: inherit; }
  .order-line .word-chip { background: var(--accent); color: #fff; }
  .order-block { margin-bottom: 22px; }
  .order-check { font-size: .85rem; min-height: 20px; }
  textarea.answer { width: 100%; min-height: 90px; font-family: inherit; font-size: .95rem; border: 1.5px solid #d1d5db; border-radius: 10px; padding: 10px; resize: vertical; }
  .model-answer { display: none; margin-top: 8px; padding: 10px 12px; background: var(--green-soft); border-left: 3px solid var(--green); border-radius: 6px; font-size: .9rem; }
  .model-answer.show { display: block; }
  button.primary { background: var(--accent); color: #fff; border: none; border-radius: 10px; padding: 10px 18px; font-size: .92rem; font-weight: 600; cursor: pointer; font-family: inherit; }
  button.ghost { background: #fff; color: var(--accent); border: 1.5px solid var(--accent); border-radius: 10px; padding: 8px 16px; font-size: .88rem; cursor: pointer; font-family: inherit; }
  .score-line { font-weight: 600; margin-top: 10px; }
  .saved-note { font-size: .78rem; color: var(--muted); margin-top: 6px; }
  .celebrate { text-align: center; font-size: 1.05rem; padding: 20px 10px; }
  .task { font-weight: 600; font-size: .92rem; margin: 10px 0 6px; }
</style>
</head>
<body>

<header>
  <h1>🏠 Giving Directions · Homework</h1>
  <p>Compiti a casa · Do all the exercises before the next lesson · Livello A1/A2</p>
</header>

<div class="wrap">

  <div class="card">
    <h2>📖 Review before you start</h2>
    <p class="sub">Read this table first. Then close your eyes and try to remember the phrases!</p>
    <table class="ref">
      <tr><th>English</th><th>Italiano</th></tr>
      <tr><td>Turn left / right (at the traffic lights)</td><td>Gira a sinistra / destra (al semaforo)</td></tr>
      <tr><td>Go straight on</td><td>Vai sempre dritto</td></tr>
      <tr><td>Take the first / second street on the right</td><td>Prendi la prima / seconda strada a destra</td></tr>
      <tr><td>Cross the road</td><td>Attraversa la strada</td></tr>
      <tr><td>Go past the bank</td><td>Passa davanti alla banca</td></tr>
      <tr><td>It's on your left / right</td><td>È sulla tua sinistra / destra</td></tr>
      <tr><td>next to · opposite · between</td><td>accanto a · di fronte a · tra</td></tr>
      <tr><td>How do I get to...? · Is it far?</td><td>Come faccio ad arrivare a...? · È lontano?</td></tr>
    </table>
  </div>

  <!-- EX 1 -->
  <div class="card">
    <span class="badge">Exercise 1 · Match</span>
    <h2>Match English and Italian</h2>
    <p class="sub">Click one English phrase, then its Italian translation.</p>
    <div class="match-grid" id="match-grid" style="display:flex;gap:10px"></div>
    <p class="score-line" id="match-score"></p>
  </div>

  <!-- EX 2 -->
  <div class="card">
    <span class="badge">Exercise 2 · Write the word</span>
    <h2>Type the missing word</h2>
    <p class="sub">Write the word, then press Enter or click outside the box. No word bank this time!</p>
    <div id="typo-list"></div>
    <p class="score-line" id="typo-score"></p>
  </div>

  <!-- EX 3 -->
  <div class="card">
    <span class="badge">Exercise 3 · Word order</span>
    <h2>Put the words in order</h2>
    <p class="sub">Click the words to build the sentence. Click a word in the line to remove it.</p>
    <div id="order-area"></div>
  </div>

  <!-- EX 4 -->
  <div class="card">
    <span class="badge">Exercise 4 · Map writing</span>
    <h2>Write directions on the map</h2>
    <p class="sub">You are at the <strong>star 🌟</strong>. Write directions to each place. Then open the model answer and compare. Your answers are saved automatically.</p>
    <div style="text-align:center;margin-bottom:10px">
      <svg viewBox="0 0 300 280" width="280" height="262" xmlns="http://www.w3.org/2000/svg">
        <rect width="300" height="280" fill="#f0fdf4" rx="10"/>
        <rect x="138" y="0" width="24" height="280" fill="#e5e7eb"/>
        <rect x="0" y="150" width="300" height="24" fill="#e5e7eb"/>
        <rect x="20" y="25" width="90" height="55" rx="6" fill="#bfdbfe"/>
        <text x="65" y="58" text-anchor="middle" font-size="13" fill="#1e3a8a">🏦 Bank</text>
        <rect x="190" y="25" width="90" height="55" rx="6" fill="#fecaca"/>
        <text x="235" y="58" text-anchor="middle" font-size="13" fill="#7f1d1d">🏫 School</text>
        <rect x="20" y="195" width="90" height="50" rx="6" fill="#bbf7d0"/>
        <text x="65" y="225" text-anchor="middle" font-size="13" fill="#14532d">🛒 Supermarket</text>
        <rect x="190" y="195" width="90" height="50" rx="6" fill="#fde68a"/>
        <text x="235" y="225" text-anchor="middle" font-size="13" fill="#78350f">☕ Café</text>
        <circle cx="150" cy="100" r="14" fill="#4f46e5"/>
        <text x="150" y="105" text-anchor="middle" font-size="14">🌟</text>
        <text x="150" y="128" text-anchor="middle" font-size="10" fill="#4f46e5" font-weight="bold">You are here</text>
      </svg>
    </div>
    <div class="task">1. The school 🏫</div>
    <textarea class="answer hw-save" id="hw-1" placeholder="Write your directions here..."></textarea>
    <button class="ghost" onclick="toggleModel('m-1')">Show model answer</button>
    <div class="model-answer" id="m-1">Go straight on and turn right at the crossroads. The school is on your left, opposite the café.</div>
    <div class="task" style="margin-top:18px">2. The supermarket 🛒</div>
    <textarea class="answer hw-save" id="hw-2" placeholder="Write your directions here..."></textarea>
    <button class="ghost" onclick="toggleModel('m-2')">Show model answer</button>
    <div class="model-answer" id="m-2">Go straight on and turn left at the crossroads. Go past the bank and the supermarket is at the end of the street, on your left.</div>
    <div class="task" style="margin-top:18px">3. The café ☕</div>
    <textarea class="answer hw-save" id="hw-3" placeholder="Write your directions here..."></textarea>
    <button class="ghost" onclick="toggleModel('m-3')">Show model answer</button>
    <div class="model-answer" id="m-3">Go straight on, cross the road and turn right at the crossroads. Go past the school and the café is on your right.</div>
    <p class="saved-note">💾 Your written answers are saved in this browser automatically.</p>
  </div>

  <!-- EX 5 -->
  <div class="card">
    <span class="badge">Exercise 5 · Real writing</span>
    <h2>Your town 🇮🇹</h2>
    <p class="sub">Write directions from your house to a place you like in your town (a bar, a piazza, a friend's house). Write 5–8 sentences. Use the phrases from the review table. Bring your text to the next lesson and read it to your teacher!</p>
    <textarea class="answer hw-save" id="hw-4" placeholder="Example: Turn left out of my house. Go straight on for about 100 metres. ..." style="min-height:130px"></textarea>
    <p class="saved-note">💾 Saved automatically. Your teacher will read it in class.</p>
  </div>

  <div class="card">
    <div class="celebrate" id="final-banner">Keep going! Complete exercises 1–3 to see your score. 🧭</div>
  </div>

</div>

<script>
function toggleModel(id){ document.getElementById(id).classList.toggle("show"); }
function saveAll(){
  try {
    document.querySelectorAll(".hw-save").forEach(t => localStorage.setItem("hw_" + t.id, t.value));
  } catch(e) {}
}
function loadAll(){
  try {
    document.querySelectorAll(".hw-save").forEach(t => { const v = localStorage.getItem("hw_" + t.id); if (v) t.value = v; });
  } catch(e) {}
}
document.addEventListener("input", e => { if (e.target.classList && e.target.classList.contains("hw-save")) saveAll(); });
loadAll();

/* ---------- Ex 1: matching ---------- */
const pairs = [
  ["Go straight on", "Vai sempre dritto"],
  ["Turn right at the traffic lights", "Gira a destra al semaforo"],
  ["Cross the road", "Attraversa la strada"],
  ["Take the first street on the left", "Prendi la prima strada a sinistra"],
  ["Go past the church", "Passa davanti alla chiesa"],
  ["It's on your right", "È sulla tua destra"],
  ["next to the pharmacy", "accanto alla farmacia"],
  ["opposite the school", "di fronte alla scuola"],
  ["between the bank and the park", "tra la banca e il parco"]
];
let eng = pairs.map((p,i) => ({t:p[0], id:i}));
let ita = pairs.map((p,i) => ({t:p[1], id:i})).sort(() => Math.random() - 0.5);
let matchDone = 0;
const mg = document.getElementById("match-grid");
function buildMatch(){
  mg.innerHTML = "";
  const colE = document.createElement("div"), colI = document.createElement("div");
  colE.style.cssText = "display:flex;flex-direction:column;gap:8px;flex:1";
  colI.style.cssText = "display:flex;flex-direction:column;gap:8px;flex:1";
  eng.forEach(x => {
    const b = document.createElement("button");
    b.className = "match-item"; b.textContent = x.t; b.dataset.id = x.id; b.dataset.side = "e";
    b.onclick = () => pick(b); colE.appendChild(b);
  });
  ita.forEach(x => {
    const b = document.createElement("button");
    b.className = "match-item"; b.textContent = x.t; b.dataset.id = x.id; b.dataset.side = "i";
    b.onclick = () => pick(b); colI.appendChild(b);
  });
  mg.appendChild(colE); mg.appendChild(colI);
  checkFinal();
}
function pick(btn){
  if (btn.classList.contains("ok")) return;
  const side = btn.dataset.side;
  const grid = [...mg.querySelectorAll(".match-item")];
  const prev = grid.find(b => b.classList.contains("sel") && b.dataset.side === side);
  if (prev) prev.classList.remove("sel");
  btn.classList.add("sel");
  const other = grid.find(b => b.classList.contains("sel") && b.dataset.side !== side);
  if (other){
    if (other.dataset.id === btn.dataset.id){
      other.classList.remove("sel"); other.classList.add("ok");
      btn.classList.remove("sel"); btn.classList.add("ok");
      matchDone++;
      document.getElementById("match-score").textContent = "✅ Matched " + matchDone + " / " + pairs.length;
      if (matchDone === pairs.length) document.getElementById("match-score").textContent = "🎉 Perfect! 9 / 9.";
      checkFinal();
    } else {
      btn.classList.add("err"); other.classList.add("err");
      setTimeout(() => { btn.classList.remove("sel","err"); other.classList.remove("sel","err"); }, 600);
    }
  }
}
buildMatch();

/* ---------- Ex 2: type the word ---------- */
const typos = [
  { before: "____ left at the traffic lights.", ans: ["turn"] },
  { before: "Go ____ on for 200 metres.", ans: ["straight"] },
  { before: "____ the road at the zebra crossing.", ans: ["cross"] },
  { before: "Take the ____ street on the right. (seconda)", ans: ["second"] },
  { before: "The café is ____ the bank and the supermarket.", ans: ["between"] },
  { before: "The school is ____ the park. (di fronte a)", ans: ["opposite", "in front of"] },
  { before: "The pharmacy is ____ to the bank. (accanto)", ans: ["next"] },
  { before: "It's about five minutes on ____ (a piedi).", ans: ["foot"] }
];
let typoDone = 0;
const tl = document.getElementById("typo-list");
typos.forEach(g => {
  const div = document.createElement("div");
  div.className = "typo";
  const pre = document.createElement("span");
  pre.textContent = g.before.split("____")[0];
  const inp = document.createElement("input");
  const post = document.createElement("span");
  post.textContent = g.before.split("____")[1];
  const fb = document.createElement("div"); fb.className = "fb";
  const check = () => {
    const v = inp.value.trim().toLowerCase();
    if (!v) return;
    if (g.ans.includes(v)){
      div.className = "typo right"; fb.textContent = "✅ Correct!"; fb.className = "fb ok";
      inp.disabled = true; typoDone++;
      document.getElementById("typo-score").textContent = "✅ " + typoDone + " / " + typos.length + " correct";
      if (typoDone === typos.length) document.getElementById("typo-score").textContent = "🎉 All correct! Excellent.";
      checkFinal();
    } else {
      div.className = "typo wrong"; fb.textContent = "❌ Try again!"; fb.className = "fb no";
      setTimeout(() => { div.className = "typo"; fb.textContent = ""; }, 900);
    }
  };
  inp.addEventListener("change", check);
  inp.addEventListener("keydown", e => { if (e.key === "Enter") check(); });
  div.appendChild(pre); div.appendChild(inp); div.appendChild(post); div.appendChild(fb);
  tl.appendChild(div);
});

/* ---------- Ex 3: word order ---------- */
const orders = [
  { words: ["the", "roundabout", "at", "right", "Turn"], ans: "Turn right at the roundabout", it: "Gira a destra alla rotonda" },
  { words: ["the", "is", "opposite", "pharmacy", "The", "park"], ans: "The pharmacy is opposite the park", it: "La farmacia è di fronte al parco" },
  { words: ["church", "the", "and", "left", "Go", "past", "turn", "the"], ans: "Go past the church and turn left", it: "Passa davanti alla chiesa e gira a sinistra" },
  { words: ["to", "do", "the", "get", "How", "I", "station", "?"], ans: "How do I get to the station ?", it: "Come faccio ad arrivare alla stazione?" }
];
let orderIndex = 0, orderCorrect = 0;
const oa = document.getElementById("order-area");
function buildOrder(){
  oa.innerHTML = "";
  const o = orders[orderIndex];
  const shuffled = [...o.words].sort(() => Math.random() - 0.5);
  const block = document.createElement("div");
  block.className = "order-block";
  const prompt = document.createElement("p");
  prompt.innerHTML = "<strong>" + (orderIndex + 1) + ". </strong> " + o.it;
  const line = document.createElement("div"); line.className = "order-line";
  const pool = document.createElement("div"); pool.className = "order-words";
  shuffled.forEach(w => {
    const c = document.createElement("button");
    c.className = "word-chip"; c.textContent = w;
    c.onclick = () => {
      if (c.parentElement === pool) line.appendChild(c); else pool.appendChild(c);
      checkOrder();
    };
    pool.appendChild(c);
  });
  const chk = document.createElement("div"); chk.className = "order-check";
  block.appendChild(prompt); block.appendChild(line); block.appendChild(pool); block.appendChild(chk);
  oa.appendChild(block);
  block._line = line; block._chk = chk; block._o = o;
  block._check = () => checkOrder(block);
  block._check();
}
function checkOrder(block){
  const o = block._o, line = block._line, chk = block._chk;
  const built = [...line.querySelectorAll(".word-chip")].map(c => c.textContent).join(" ");
  if (built.length === 0 || line.children.length < o.words.length){ chk.textContent = ""; return; }
  if (built === o.ans){
    chk.innerHTML = "✅ Correct! <strong>" + o.ans.replace(" ?", "?") + "</strong>";
    chk.style.color = "var(--green)";
    orderCorrect++;
    [...line.querySelectorAll(".word-chip")].forEach(c => { c.style.pointerEvents = "none"; c.style.opacity = ".85"; });
    setTimeout(() => {
      orderIndex++;
      if (orderIndex < orders.length) buildOrder();
      else {
        oa.innerHTML = '<div class="celebrate">🎉 4 / 4 correct! Word order master.</div>';
        checkFinal();
      }
    }, 1200);
  } else {
    chk.textContent = "❌ Not yet. Read it aloud: does it sound right?";
    chk.style.color = "var(--red)";
  }
}
buildOrder();

/* ---------- Final banner ---------- */
function checkFinal(){
  const parts = [];
  if (matchDone === pairs.length) parts.push("Ex 1 ✓");
  if (typoDone === typos.length) parts.push("Ex 2 ✓");
  if (orderCorrect === orders.length) parts.push("Ex 3 ✓");
  const banner = document.getElementById("final-banner");
  if (parts.length === 3){
    banner.innerHTML = "🏆 <strong>Homework complete!</strong> " + parts.join(" · ") + " — now finish the writing tasks and see you next lesson!";
  } else {
    banner.textContent = "Keep going! Completed: " + (parts.length ? parts.join(" · ") : "none yet") + " 🧭";
  }
}
checkFinal();
</script>
</body>
</html>
