<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>PulseLab Verify</title>
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<script src="https://cdn.jsdelivr.net/npm/lucide@0.468.0/dist/umd/lucide.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;600;800&family=JetBrains+Mono&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--line:#ffffff17;--ok:#34d399;--no:#fb7185;--mono:'JetBrains Mono',monospace}
body{margin:0;min-height:100vh;background:#07090f;color:#e6e9f5;font-family:Manrope,system-ui,sans-serif;font-variant-numeric:tabular-nums;overflow-x:hidden}
.blob{position:fixed;width:45vw;height:45vw;border-radius:50%;filter:blur(110px);opacity:.2;pointer-events:none;z-index:-1;animation:drift 18s ease-in-out infinite alternate}
@keyframes drift{to{transform:translate(12vw,10vh) scale(1.2)}}
.glass{background:#ffffff09;border:1px solid var(--line);border-radius:20px;backdrop-filter:blur(18px);padding:14px;min-width:0}
.in{animation:in .45s both;animation-delay:calc(var(--i)*45ms)}
@keyframes in{from{opacity:0;transform:translateY(10px)}}
.btn{display:inline-flex;gap:6px;align-items:center;border:1px solid var(--line);border-radius:16px;background:#ffffff0a;color:inherit;padding:8px 12px;font:600 13px Manrope,sans-serif;cursor:pointer;transition:transform .15s,background .2s}
.btn:hover{background:#ffffff1c}.btn.main,.btn.on{background:#4f46e5}
.btn svg{width:15px;height:15px}
:focus-visible{outline:2px solid #22d3ee;outline-offset:2px}
select{background:#111527;color:inherit}
#work{display:grid;grid-template-columns:var(--l,50%) 10px minmax(0,1fr)}
#split{cursor:col-resize;touch-action:none;margin:30% 3px;border-radius:9px;background:var(--line)}
#split:hover{background:#22d3ee}
#editor{display:flex;height:380px;background:#05070cb0;border-radius:16px;overflow:hidden;font:13px/21px var(--mono)}
#gut{padding:10px 0;width:42px;text-align:right;color:#59607a;overflow:hidden}
#gut div{padding-right:9px}#gut .bad{background:#fb718533;color:var(--no)}
#code{flex:1;min-width:0;resize:none;border:0;background:none;color:#dbe4ff;font:inherit;padding:10px;white-space:pre;tab-size:2}
#pv{display:block;margin:auto;width:100%;height:380px;border:0;border-radius:16px;background:#fff;transition:width .35s}
.chip{position:relative;overflow:hidden}
.chip.pass{border-color:var(--ok);color:var(--ok)}
.chip.pass::after{content:"";position:absolute;inset:0;background:linear-gradient(100deg,transparent 30%,#34d39966,transparent 70%);transform:translateX(-110%);animation:sweep .9s}
.chip.pass b{display:inline-block;animation:pop .4s}
.chip.fail{border-color:var(--no);color:var(--no);animation:shake .4s,glow 1s 2}
@keyframes sweep{to{transform:translateX(110%)}}
@keyframes pop{0%{transform:scale(0)}70%{transform:scale(1.6)}}
@keyframes shake{25%{transform:translateX(-6px)}75%{transform:translateX(6px)}}
@keyframes glow{50%{box-shadow:0 0 18px var(--no)}}
#drawer{display:grid;grid-template-rows:0fr;opacity:0;transition:.4s}
#drawer.open{grid-template-rows:1fr;opacity:1}
#drawer>div{overflow:hidden;min-height:0}
.tabs{position:relative;display:grid;grid-template-columns:1fr 1fr;margin:12px 0}
.tabs button{background:none;border:0;color:inherit;font:600 13px Manrope,sans-serif;padding:8px;cursor:pointer}
#bar{position:absolute;bottom:0;left:0;width:50%;height:2px;background:#22d3ee;transition:transform .3s}
pre{font:12px/1.6 var(--mono);white-space:pre-wrap;overflow-wrap:anywhere;padding:10px;border-radius:16px;margin:6px 0}
#log{font:12px var(--mono);max-height:130px;overflow:auto}
#toast{position:fixed;right:16px;bottom:16px;background:#1b2038;transition:.25s;opacity:0;pointer-events:none}
#toast.show{opacity:1;transform:translateY(-6px)}
@media(max-width:800px){#work{grid-template-columns:minmax(0,1fr);gap:10px}#split{display:none}}
@media(prefers-reduced-motion:reduce){*,*::after{animation:none!important;transition:none!important}}
</style>
</head>
<body class="p-3">
<div class="blob" style="background:#4f46e5;top:-15vw;left:-8vw"></div>
<div class="blob" style="background:#06b6d4;top:25vh;right:-15vw;animation-delay:-6s"></div>
<div class="blob" style="background:#8b5cf6;bottom:-20vw;left:25vw;animation-delay:-11s"></div>

<header class="glass in flex flex-wrap items-center gap-2 mb-3" style="--i:0">
  <strong class="mr-auto text-lg flex items-center gap-2"><i data-lucide="activity" style="color:#22d3ee"></i>PulseLab Verify</strong>
  <select id="sel" class="btn" aria-label="Даалгавар сонгох">
    <option value="sem">Семантик товч &amp; ARIA</option><option value="flex">Flexbox төвлөрүүлэлт</option><option value="dom">DOM текст шинэчлэл</option><option value="free">Чөлөөт горим</option>
  </select>
  <span id="views" class="flex gap-1">
    <button class="btn on" data-w="100%" aria-label="Компьютер" title="Компьютер"><i data-lucide="monitor"></i></button>
    <button class="btn" data-w="768px" aria-label="Таблет" title="Таблет"><i data-lucide="tablet"></i></button>
    <button class="btn" data-w="390px" aria-label="Гар утас" title="Гар утас"><i data-lucide="smartphone"></i></button>
  </span>
  <button class="btn main" id="check"><i data-lucide="check-check"></i>Шалгах (Ctrl+Enter)</button>
  <button class="btn" id="run"><i data-lucide="play"></i>Ажиллуулах</button>
  <button class="btn" id="copy"><i data-lucide="copy"></i>Хуулах</button>
  <button class="btn" id="clear"><i data-lucide="trash-2"></i>Цэвэрлэх</button>
</header>

<main id="work">
  <section class="glass in" style="--i:1">
    <p id="task" class="text-sm mt-0"></p>
    <div id="editor"><div id="gut" aria-hidden="true"></div><textarea id="code" spellcheck="false" wrap="off" aria-label="HTML код (Esc дарж гарна)"></textarea></div>
    <div id="chips" class="in flex flex-wrap gap-2 mt-3" style="--i:3"></div>
    <div id="score" class="text-sm mt-2" role="status"></div>
  </section>
  <div id="split" role="separator" tabindex="0" aria-label="Хэсгийн өргөн өөрчлөх"></div>
  <section class="glass in" style="--i:2">
    <iframe id="pv" sandbox="allow-scripts" title="Шууд урьдчилан харах"></iframe>
    <details class="mt-3" open><summary class="cursor-pointer text-sm">Консол</summary><div id="log"></div></details>
  </section>
</main>

<div id="drawer"><div><div class="glass mt-3">
  <div id="verdict"></div>
  <div id="why">
    <div class="tabs"><button data-t="0">Яагаад алдаа гарав?</button><button data-t="1">Зөв хариулт яагаад ийм байх ёстой вэ?</button><span id="bar"></span></div>
    <div id="panel" class="text-sm"></div>
  </div>
</div></div></div>
<div id="toast" class="glass text-sm" role="status"></div>

<script>
const $=s=>document.querySelector(s), code=$('#code'), pv=$('#pv');
const esc=s=>String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const page=b=>`<main>\n  <section>\n${b}\n  </section>\n</main>`;
const css=x=>`<style>\n  .stage { ${x}height: 240px; background: #eef2ff; }\n  .box { padding: 24px; background: #4f46e5; color: white; }\n</style>\n`;
const flexBody=page('    <h1>Flexbox дасгал</h1>\n    <div class="stage">\n      <div class="box">Төв</div>\n    </div>');
const domPage=id=>page('    <h1>Төлөв шинэчлэх</h1>\n    <p id="status">Хүлээж байна</p>\n    <button type="button" id="btn">Шинэчлэх</button>')+`\n<script>\n  document.getElementById('${id}').addEventListener('click', () => {\n    document.getElementById('status').textContent = 'Амжилттай шинэчлэгдлээ';\n    console.log('Шинэчлэв');\n  });\n<\/script>`;
const C={
 sem:{task:'Бүтээгдэхүүний картыг семантик тэг, alt, холбоос, aria-label-тэй товчоор зас.',
  start:`<div>\n  <h1>Бүтээгдэхүүн</h1>\n  <img src="headphones.png">\n  <div onclick="console.log('Нэмэв')">Сагсанд нэмэх</div>\n</div>`,
  sol:page('    <h1>Бүтээгдэхүүн</h1>\n    <img src="headphones.png" alt="Чихэвч">\n    <a href="https://example.mn">Дэлгэрэнгүй</a>\n    <button type="button" aria-label="Чихэвчийг сагсанд нэмэх">Сагсанд нэмэх</button>'),
  g4:/<h1|<button/, exp:'h1 нь «Бүтээгдэхүүн», харагдах товч «Сагсанд нэмэх».',bad:'Гарчиг эсвэл товчны бичвэр зорилтоос зөрсөн, эсвэл харагдахгүй байна.',why:'Хэрэглэгчийн харж буй бичвэр бол даалгаврын бодит үр дүн.'},
 flex:{task:'.box хайрцгийг .stage савны яг голд Flexbox-оор байрлуул.',
  start:css('')+flexBody, sol:css('display: flex; justify-content: center; align-items: center; ')+flexBody,
  g4:/\.stage \{|class="stage"/, exp:'.stage доторх .box flex-ээр хоёр тэнхлэгт төвлөрч, h1 бичвэртэй байна.',bad:'Flex тохиргоо эсвэл савны өндөр дутуу тул хайрцаг голд очоогүй.',why:'justify-content үндсэн тэнхлэгт, align-items хөндлөн тэнхлэгт зэрэгцүүлнэ. Сав өндөргүй бол босоо төвлөрөлт харагдахгүй.'},
 dom:{task:'«Шинэчлэх» товч дарахад төлөв «Амжилттай шинэчлэгдлээ» болох ёстой.',
  start:domPage('button'), sol:domPage('btn'),
  g4:/status|btn/, exp:'#btn дарахад #status «Амжилттай шинэчлэгдлээ» болно.',bad:'Сонгогч буруу, сонсогч холбогдоогүй эсвэл бичвэр зөрсөн. Консолыг шалгана уу.',why:'Зөв id-г сонгож, click сонсогч дотор textContent-ийг солино. textContent нь HTML тайлбарладаггүй тул аюулгүй.'},
 free:{task:'Чөлөөт горим: өөрийн кодоо бичээд ерөнхий шалгуураар шалга.',
  start:page('    <h1>Миний хуудас</h1>'), sol:page('    <h1>Миний хуудас</h1>\n    <button type="button">Эхлэх</button>'),
  g4:/<h1/, exp:'Хоосон биш, харагдах h1 гарчигтай.',bad:'Хуудсанд харагдах гол гарчиг алга.',why:'h1 нь хуудасны гол сэдвийг хэлж өгдөг.'}
};
const R=[
 ['Семантик бүтэц','Нэг <main>, дотор нь <section>; үйлдэлд <button>, зөв давхарлалт.','<div> нь утгагүй хайрцаг тул хөтөч, дэлгэц уншигч бүтцийг танихгүй.','Семантик тэг зориулалтаа өөрөө хэлдэг. <button> нь фокус авч, Enter, Space товчоор ажилладаг.','Тэгийг харагдацаар нь биш, утгаар нь сонго.',/<\/?(main|section|button|h1)/],
 ['Атрибут & Accessibility','img: alt; button: type ба нэр; a: href; aria-label хоосон биш.','Шаардлагатай атрибут дутвал туслах технологи элементийг зөв зарлаж чадахгүй.','alt зургийг үгээр илэрхийлнэ, type="button" санамсаргүй form илгээхээс сэргийлнэ, href холбоосыг ажиллуулна. Зөвхөн чимэглэлийн зурагт alt="" тохирно.','Элемент бүрийн нэр, зорилго тодорхой байг.',/alt=|href=|type=|aria-label=/],
 ['Хаалтын тэг & Синтакс','Тэг бүр зөв дарааллаар хаагдаж, хашилт бүр дууссан байна.','Хөтөч ийм алдааг чимээгүй «засдаг» тул DOM таны бодсоноос өөр болдог.','Сүүлд нээсэн тэгээ эхэлж хаавал DOM мод таны кодтой яг таарна.','Сүүлд нээснээ эхэлж хаа.',/<\/?(main|section|h1|div)/],
 ['Агуулга & Зорилтот текст','','','','Тэг байгаа эсэхийг биш, үр дүнг нь шалга.']
];

function syntax(s){
 const re=/<\!--[\s\S]*?-->|<!doctype[^>]*>|<(script|style)\b(?:"[^"]*"|'[^']*'|[^'">])*>[\s\S]*?<\/\1\s*>|<(\/?)([a-z][\w-]*)((?:"[^"]*"|'[^']*'|[^'"<>])*)>|<(?=[a-z\/]|!--)/gi;
 const st=[], ln=i=>s.slice(0,i).split('\n').length; let m, nest=0;
 const bad=(i,msg)=>({nest,err:{line:ln(i),msg}});
 while(m=re.exec(s)){
  if(m[0]==='<') return bad(m.index,'Тэг, тайлбар эсвэл хашилт дуусаагүй');
  if(!m[3]) continue;
  const t=m[3].toLowerCase(), attr=m[4];
  if(m[2]){
   const o=st.pop();
   if(!o) return bad(m.index,`Илүү </${t}> тэг байна`);
   if(o.t!==t) return bad(m.index,`<${o.t}> (мөр ${ln(o.i)}) нээлттэй байхад </${t}> хаасан`);
   continue;
  }
  if(attr.replace(/\s+[^\s"'=\/<>]+(\s*=\s*("[^"<]*"|'[^'<]*'|[^\s"'=<>`]+))?/g,'').replace(/[\s\/]/g,'')) return bad(m.index,`<${t}> доторх атрибут эвдэрсэн`);
  if(/^(button|a)$/.test(t)&&st.some(o=>/^(button|a)$/.test(o.t))) nest=ln(m.index);
  const self=/\/\s*$/.test(attr)&&(t==='svg'||st.some(o=>o.t==='svg'));
  if(!self&&!/^(area|base|br|col|embed|hr|img|input|link|meta|source|track|wbr)$/.test(t)) st.push({t,i:m.index});
 }
 return st.length?bad(st.at(-1).i,`<${st.at(-1).t}> тэг хаагдаагүй`):{nest};
}

// Sandbox дотор ажиллах туслах функц
function probe(id,c,test,off){
 const P=(k,d)=>parent.postMessage({pl:id,k,d},'*');
 const L=new Set, A=EventTarget.prototype.addEventListener;
 EventTarget.prototype.addEventListener=function(t,...r){if(t==='click')L.add(this);return A.call(this,t,...r)};
 for(const m of ['log','info','warn','error']) console[m]=(...a)=>P('log',{m,t:a.map(String).join(' ')});
 A.call(window,'error',e=>P('log',{m:'error',t:e.message+' (мөр '+(e.lineno-off)+')'}));
 if(test) A.call(window,'load',()=>setTimeout(()=>{
  const q=x=>document.querySelector(x), T=x=>q(x)?.textContent.trim()||'', seen=e=>!!e&&e.getBoundingClientRect().width>0&&getComputedStyle(e).visibility!=='hidden';
  const js=[...L].find(e=>/^(DIV|SPAN)$/.test(e.tagName))||[...document.querySelectorAll('div,span')].find(e=>getComputedStyle(e).cursor==='pointer');
  let ok=false, actual='';
  if(c==='sem'){ok=T('h1')==='Бүтээгдэхүүн'&&T('button')==='Сагсанд нэмэх'&&seen(q('button'));actual=`h1="${T('h1')}", button="${T('button')}"`}
  else if(c==='flex'){
   const s=q('.stage'), b=q('.stage > .box');
   if(s&&b){const y=getComputedStyle(s), r=s.getBoundingClientRect(), k=b.getBoundingClientRect(), dx=Math.round(k.x+k.width/2-r.x-r.width/2), dy=Math.round(k.y+k.height/2-r.y-r.height/2);
    ok=y.display.endsWith('flex')&&Math.abs(dx)<2&&Math.abs(dy)<2&&r.height>k.height+10&&seen(b)&&!!T('h1');
    actual=`display:${y.display}; justify-content:${y.justifyContent}; align-items:${y.alignItems}; зөрүү x=${dx}px, y=${dy}px`}
   else actual='.stage > .box олдсонгүй';
  } else if(c==='dom'){const a=T('#status');q('#btn')?.click();const b=T('#status');ok=!!T('h1')&&a!==b&&b==='Амжилттай шинэчлэгдлээ';actual=`Дарахаас өмнө «${a}», дараа нь «${b}»`}
  else {ok=!!T('h1')&&seen(q('h1'));actual=`h1="${T('h1')}"`}
  P('res',{ok,actual,js:js?js.outerHTML.slice(0,90):''});
 },60));
}
function doc(id,c,test){
 const off=probe.toString().split('\n').length-1;
 return `<!DOCTYPE html><meta charset="utf-8"><body style="font-family:sans-serif;margin:16px;color:#111;background:#fff"><script>(${probe})(${JSON.stringify(id)},"${c}",${test},${off})<\/script>${code.value}`;
}
let pvId='', seq=0; const wait={};
function run(){$('#log').innerHTML='';pvId='p'+(++seq);pv.srcdoc=doc(pvId,sel.value,false)}
addEventListener('message',e=>{
 const d=e.data; if(!d||!d.pl) return;
 if(d.pl===pvId&&e.source===pv.contentWindow&&d.k==='log') $('#log').insertAdjacentHTML('beforeend',`<div style="color:${d.d.m==='error'?'var(--no)':'#a5f3fc'}">${esc(d.d.m)}: ${esc(d.d.t)}</div>`);
 const w=wait[d.pl]; if(w&&d.k==='res'&&e.source===w.f.contentWindow) w.done(d.d);
});
function facts(c){return new Promise(res=>{
 const id='t'+(++seq), f=document.createElement('iframe');
 f.sandbox='allow-scripts'; f.tabIndex=-1; f.style.cssText='position:fixed;left:-9999px;width:800px;height:600px';
 const done=d=>{clearTimeout(tm);f.remove();delete wait[id];res(d)};
 const tm=setTimeout(()=>done({ok:false,actual:'Код хугацаандаа ажиллаж дууссангүй',js:''}),2500);
 wait[id]={f,done}; f.srcdoc=doc(id,c,true); document.body.append(f);
})}

function analyze(c,f){
 const s=code.value, d=new DOMParser().parseFromString(s,'text/html'), sy=syntax(s), lines=s.split('\n');
 const q=x=>d.querySelector(x);
 const lineOf=el=>{if(!el)return 0;const k=[...d.getElementsByTagName(el.tagName)].indexOf(el), m=[...s.matchAll(new RegExp('<'+el.tagName+'(?![\\w-])','gi'))][k];return m?s.slice(0,m.index).split('\n').length:0};
 const P=(msg,el,line=lineOf(el))=>({msg,line,snip:line?lines[line-1].trim():''});
 let a=null, b=null;
 const fake=q('div[onclick],span[onclick],div[role=button],span[role=button]');
 if(fake) a=P('Дарж болдог <div>/<span> ашигласан',fake);
 else if(f.js) a={msg:'JavaScript-ээр <div>/<span>-ийг товч болгосон',line:0,snip:f.js};
 else if(d.querySelectorAll('main').length!==1) a=P('<main> яг нэг байх ёстой',d.body.firstElementChild);
 else if(c!=='free'&&!q('main section')) a=P('<main> дотор <section> алга',q('main'));
 else if((c==='sem'||c==='dom')&&!q('main section button')) a=P('<section> дотор <button> алга',q('section'));
 else if(sy.nest) a=P('Товч, холбоос бие биен дотроо давхарласан',null,sy.nest);
 const miss=c==='sem'&&['img','a','button'].find(t=>!q(t));
 if(miss) b=P(`<${miss}> элемент алга`);
 else for(const el of d.querySelectorAll('img,a,button,[aria-label]')){
  const g=n=>(el.getAttribute(n)||'').trim(), t=el.localName; let m='';
  if(el.hasAttribute('aria-label')&&!g('aria-label')) m='aria-label хоосон';
  else if(t==='img'&&!g('alt')) m='<img> alt алга эсвэл хоосон';
  else if(t==='a'&&(!g('href')||g('href')==='#')) m='<a> href алга эсвэл хоосон';
  else if(t==='button'&&!/^(button|submit|reset)$/.test(g('type'))) m='<button> type алга эсвэл буруу';
  else if(t==='button'&&!g('aria-label')&&(c==='sem'||!el.textContent.trim())) m='<button> aria-label алга';
  if(m){b=P(m,el);break}
 }
 const probs=[a,b,sy.err&&P(sy.err.msg,null,sy.err.line),f.ok?null:{msg:'Зорилтот үр дүн таарсангүй',line:0,snip:f.actual}];
 return R.map((r,i)=>{
  const p=probs[i], exp=i===3?C[c].exp:r[1];
  return {passed:!p,ruleName:r[0],actualSnippet:p?(p.snip||'(элемент олдсонгүй)'):'',expectedRule:exp,rootCauseMn:p?`${p.msg}. ${i===3?C[c].bad:r[2]}`:'',whyCorrectMn:i===3?C[c].why:r[3],line:p?p.line:0,tip:r[4],
   good:C[c].sol.split('\n').filter(l=>(i===3?C[c].g4:r[5]).test(l)).map(l=>l.trim()).join('\n')};
 });
}

let tab=0, cur=null;
function chips(){$('#chips').innerHTML=R.map((r,i)=>`<button class="btn chip" data-i="${i}" title="Энэ шалгалтыг ажиллуулах"><b>○</b> ${esc(r[0])}</button>`).join('');$('#score').textContent='Хүлээгдэж байна'}
function gutter(bad){$('#gut').innerHTML=code.value.split('\n').map((_,i)=>`<div class="${i+1===bad?'bad':''}">${i+1}</div>`).join('');$('#gut').scrollTop=code.scrollTop}
function reset(){seq++;cur=null;chips();gutter();$('#drawer').classList.remove('open');$('#drawer').inert=true}
function showTab(t){tab=t;$('#bar').style.transform=`translateX(${t*100}%)`;if(!cur)return;
 $('#panel').innerHTML=t===0?`<p>${esc(cur.rootCauseMn)}</p>`:`<p>${esc(cur.whyCorrectMn)}</p><div class="grid md:grid-cols-2 gap-2"><div>Таны код<pre style="background:#fb718518">- ${esc(cur.actualSnippet)}</pre></div><div>Зөв жишээ<pre style="background:#34d39918">${esc(cur.good.replace(/^/gm,'+ '))}</pre></div></div><button class="btn main" id="apply">Жишээг кодод оруулах</button>`;
}
async function check(one){
 reset(); run(); const my=seq, c=sel.value;
 $('#score').textContent='Шалгаж байна…';
 const f=await facts(c);
 if(c!==sel.value||cur!==null||my<seq-1) return;
 const all=analyze(c,f), list=one===undefined?all:[all[one]];
 for(const r of list){const el=$('#chips').children[all.indexOf(r)];el.className='btn chip '+(r.passed?'pass':'fail');el.querySelector('b').textContent=r.passed?'✓':'✕'}
 const n=list.filter(r=>r.passed).length, x=list.find(r=>!r.passed);
 $('#score').textContent=`${n}/${list.length} шалгалт давлаа`;
 cur=x||null; gutter(x?.line);
 $('#why').hidden=!x;
 $('#verdict').innerHTML=x?`<strong style="color:var(--no)">✕ ${esc(x.ruleName)}${x.line?' — мөр '+x.line:''}</strong><p class="text-sm">Хүлээсэн: ${esc(x.expectedRule)}</p><pre style="background:#0006">Бодит: ${esc(x.actualSnippet)}</pre>`
  :`<strong style="color:var(--ok)">✓ ${one===undefined?'Бүх шалгалт давлаа':esc(list[0].ruleName)+' давлаа'}</strong><p class="text-sm">${esc(one===undefined?'Бүтэц, хүртээмж, синтакс, үр дүнг хамтад нь шалгаж сур.':list[0].tip)}</p>`;
 if(x) showTab(0);
 $('#drawer').classList.add('open');$('#drawer').inert=false;
}
let tt;
function toast(m){const t=$('#toast');t.textContent=m;t.classList.add('show');clearTimeout(tt);tt=setTimeout(()=>t.classList.remove('show'),1800)}
function replace(v){code.focus();code.select();if(!document.execCommand(v?'insertText':'delete',false,v)){code.value=v;reset()}}

const sel=$('#sel');
function load(){code.value=C[sel.value].start;$('#task').textContent=C[sel.value].task;reset();run()}
sel.onchange=load;
code.oninput=reset;
code.onscroll=()=>$('#gut').scrollTop=code.scrollTop;
code.onkeydown=e=>{
 if(e.key==='Escape') code.blur();
 if(e.key!=='Tab') return; e.preventDefault();
 const p=code.selectionStart, end=code.selectionEnd, a=code.value.lastIndexOf('\n',p-1)+1;
 if(p===end&&!e.shiftKey) code.setRangeText('  ',p,p,'end');
 else {const old=code.value.slice(a,end), neu=e.shiftKey?old.replace(/^ {1,2}/gm,''):old.replace(/^/gm,'  ');code.setRangeText(neu,a,end,p===end?'end':'select')}
 reset();
};
addEventListener('keydown',e=>{if((e.ctrlKey||e.metaKey)&&e.key==='Enter'){e.preventDefault();check()}});
$('#check').onclick=()=>check();
$('#run').onclick=()=>{run();toast('Код ажиллаа')};
$('#clear').onclick=()=>{replace('');$('#log').innerHTML='';pv.srcdoc='';toast('Цэвэрлэлээ')};
$('#copy').onclick=async()=>{try{await navigator.clipboard.writeText(code.value)}catch{code.select();if(!document.execCommand('copy'))return toast('Хуулж чадсангүй. Ctrl+C дарна уу')}toast('Код хууллаа')};
$('#chips').onclick=e=>{const b=e.target.closest('.chip');if(b)check(+b.dataset.i)};
document.querySelectorAll('[data-t]').forEach(b=>b.onclick=()=>showTab(+b.dataset.t));
$('#panel').onclick=e=>{if(e.target.id==='apply'){replace(C[sel.value].sol);run();toast('Бүтэн зөв жишээг орууллаа')}};
$('#views').onclick=e=>{const b=e.target.closest('button');if(!b)return;pv.style.width=b.dataset.w;pv.style.maxWidth='100%';for(const x of $('#views').children)x.classList.toggle('on',x===b)};
let left=50;
const size=v=>{left=Math.min(70,Math.max(30,v));$('#work').style.setProperty('--l',left+'%')};
$('#split').onpointerdown=e=>e.target.setPointerCapture(e.pointerId);
$('#split').onpointermove=e=>{if(e.target.hasPointerCapture(e.pointerId)){const r=$('#work').getBoundingClientRect();size((e.clientX-r.left)/r.width*100)}};
$('#split').onkeydown=e=>{if(e.key==='ArrowLeft')size(left-3);if(e.key==='ArrowRight')size(left+3)};
if(!matchMedia('(prefers-reduced-motion:reduce)').matches) document.querySelectorAll('.btn:not(select)').forEach(b=>{
 b.onpointermove=e=>{const r=b.getBoundingClientRect();b.style.transform=`translate(${(e.clientX-r.x-r.width/2)*.12}px,${(e.clientY-r.y-r.height/2)*.2}px)`};
 b.onpointerleave=()=>b.style.transform='';
});
window.lucide?.createIcons();
load();
</script>
<section id="quiz" class="glass max-w-2xl mx-auto" hidden></section>
<script>
(()=>{
// [асуулт, зөв хариулт, буруу 1, буруу 2, буруу 3, тайлбар]
const Q=[
['HTML гэсэн товчлолын бүтэн нэр аль нь вэ?','HyperText Markup Language','High Tech Modern Language','Hyperlink Text Management Language','Home Tool Markup Language','HTML бол веб хуудасны бүтцийг тэмдэглэдэг хэл бөгөөд програмчлалын хэл биш.'],
['HTML5 баримтын хамгийн эхний мөрөнд юу бичдэг вэ?','<!DOCTYPE html>','<html version="5">','<head type="html5">','<meta html="5">','DOCTYPE нь хөтөчид хуудсыг орчин үеийн стандартаар харуулахыг мэдэгдэнэ.'],
['Хөтчийн таб дээр харагдах нэрийг аль тэгээр бичих вэ?','<title>','<h1>','<head>','<header>','<title> нь <head> дотор байрлана.'],
['Хуудсанд харагдах агуулгыг аль тэг дотор бичдэг вэ?','<body>','<head>','<meta>','<title>','<head> нь тохиргоо, <body> нь харагдах агуулгыг агуулна.'],
['Кирилл үсгийг зөв харуулахад аль мөр хэрэгтэй вэ?','<meta charset="UTF-8">','<meta lang="UTF-8">','<charset>UTF-8</charset>','<meta font="UTF-8">','UTF-8 кодчилол нь Ө, Ү зэрэг үсгийг зөв уншуулна.'],
['Хамгийн том түвшний гарчгийн тэг аль нь вэ?','<h1>','<h6>','<head>','<heading>','h1-ээс h6 хүртэл тоо өсөх тусам гарчгийн түвшин доошилно.'],
['Хаалтын тэг бичдэггүй элемент аль нь вэ?','<br>','<div>','<p>','<ul>','br, hr, img, input, meta нь дотроо агуулгагүй элементүүд.'],
['Дугаарласан жагсаалт үүсгэх тэг аль нь вэ?','<ol>','<ul>','<li>','<dl>','<ol> дугаартай, <ul> цэгтэй жагсаалт. Мөр бүрийг <li>-ээр бичнэ.'],
['Зөв бичсэн холбоос аль нь вэ?','<a href="page.html">Нүүр</a>','<a src="page.html">Нүүр</a>','<link href="page.html">Нүүр</link>','<a url="page.html">Нүүр</a>','Холбоосыг <a> тэгээр үүсгэж, хаягийг href-д бичнэ.'],
['Холбоосыг шинэ таб дээр нээх атрибут аль нь вэ?','target="_blank"','target="_self"','open="_blank"','rel="_blank"','_blank шинэ таб дээр, _self тухайн таб дээр нээнэ.'],
['Зураг оруулах зөв код аль нь вэ?','<img src="uul.jpg" alt="Уул">','<img href="uul.jpg" alt="Уул">','<image src="uul.jpg" alt="Уул">','<img link="uul.jpg" alt="Уул">','src нь файлын зам, alt нь зураг харагдахгүй үед орлох тайлбар.'],
['Хүснэгтийн мөрийг аль тэгээр үүсгэх вэ?','<tr>','<td>','<th>','<row>','<tr> мөр, <td> нүд, <th> гарчиг нүд.'],
['Хоёр баганын нүдийг нэгтгэх атрибут аль нь вэ?','colspan="2"','rowspan="2"','merge="2"','cols="2"','colspan багана, rowspan мөр нэгтгэнэ.'],
['Нууц үг оруулах талбар аль нь вэ?','<input type="password">','<input type="hidden">','<input type="secret">','<password type="input">','type="password" нь бичсэн тэмдэгтийг далдалж харуулна.'],
['Сонголтуудаас зөвхөн нэгийг сонгуулах бол юу хэрэглэх вэ?','Ижил name-тэй radio','Ижил name-тэй checkbox','Өөр name-тэй radio','Өөр name-тэй checkbox','Ижил name-тэй radio товчнууд нэг бүлэг болно. checkbox олныг сонгуулна.'],
['<label for="ner"> ямар элементтэй холбогдох вэ?','id="ner" элементтэй','name="ner" элементтэй','class="ner" элементтэй','type="ner" элементтэй','label-ийн for утга талбарын id-тэй таарах ёстой.'],
['CSS-ээр бичвэрийн өнгийг өөрчлөх шинж аль нь вэ?','color','text-color','font-color','background-color','color бичвэрийн, background-color дэвсгэрийн өнгө.'],
['class="menu" элементийг CSS-д яаж сонгох вэ?','.menu','#menu','menu','*menu','Цэг (.) class-ыг, # тэмдэг id-г сонгоно.'],
['Гадаад CSS файлыг холбох зөв код аль нь вэ?','<link rel="stylesheet" href="style.css">','<style rel="stylesheet" src="style.css">','<css rel="stylesheet" href="style.css">','<a rel="stylesheet" href="style.css">','Гадаад CSS-ийг <head> дотор <link> тэгээр холбоно.'],
['HTML дээр тайлбар (comment) яаж бичих вэ?','<!-- тайлбар -->','// тайлбар //','/* тайлбар */','<comment>тайлбар</comment>','/* */ нь CSS, // нь JavaScript-ийн тайлбар.']
];
const box=$('#quiz'), btn=document.createElement('button');
btn.className='btn'; btn.textContent='11-р ангийн тест';
$('header strong').after(btn);
let list,i,score,wrong;
const mix=a=>a.map(v=>[Math.random(),v]).sort((x,y)=>x[0]-y[0]).map(v=>v[1]);
function start(set){list=mix(set);i=score=0;wrong=[];show()}
function show(){
 if(i===list.length) return end();
 const q=list[i];
 box.innerHTML=`<p class="text-sm">Асуулт ${i+1}/${list.length}, оноо ${score}</p><h2 class="text-lg font-bold my-3">${esc(q[0])}</h2><div class="grid gap-2">${mix(q.slice(1,5)).map(o=>`<button class="btn chip" data-a="${esc(o)}"><b></b>${esc(o)}</button>`).join('')}</div><div id="fb" class="mt-3" role="status"></div>`;
}
function end(){
 box.innerHTML=`<h2 class="text-2xl font-extrabold">${score}/${list.length} зөв (${Math.round(score/list.length*100)}%)</h2>`
 +(wrong.length?'<p class="mt-3">Давтах асуултууд:</p>'+wrong.map(q=>`<p class="text-sm mt-2">${esc(q[0])}<br><span style="color:var(--ok)">${esc(q[1])}</span></p>`).join('')+'<button class="btn main mt-3" id="redo">Алдсанаа дахин хийх</button> ':'<p class="my-3">Бүгдийг зөв хариуллаа.</p>')
 +'<button class="btn mt-3" id="again">Бүгдийг дахин өгөх</button>';
}
box.onclick=e=>{
 const b=e.target.closest('button'); if(!b) return;
 if(b.id==='next'){i++;return show()}
 if(b.id==='again') return start(Q);
 if(b.id==='redo') return start(wrong);
 const q=list[i], fb=box.querySelector('#fb');
 if(fb.innerHTML) return;
 const ok=b.dataset.a===q[1]; if(ok) score++; else wrong.push(q);
 for(const x of box.querySelectorAll('[data-a]')){
  const right=x.dataset.a===q[1];
  if(right||x===b){x.classList.add(right?'pass':'fail');x.querySelector('b').textContent=right?'✓':'✕'}
 }
 fb.innerHTML=`<strong>${ok?'Зөв!':'Буруу. Зөв хариулт: '+esc(q[1])}</strong><p class="text-sm my-2">${esc(q[5])}</p><button class="btn main" id="next">${i+1<list.length?'Дараагийн асуулт':'Дүнгээ харах'}</button>`;
};
btn.onclick=()=>{
 const on=box.hidden;
 box.hidden=!on;
 for(const el of document.querySelectorAll('#work,#drawer,#sel,#views,#check,#run,#copy,#clear')) el.style.display=on?'none':'';
 btn.textContent=on?'Кодын талбар':'11-р ангийн тест';
 btn.classList.toggle('on',on);
 if(on&&!list) start(Q);
};
})();
</script>
</body>
</html>
