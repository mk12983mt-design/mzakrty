<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>مذاكرتي – تطبيق المذاكرة للطلاب</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+Arabic:wght@400;500;700&display=swap">
<style>
:root{--bg:#F4F7FB;--sf:#fff;--ink:#14213D;--mu:#5B6783;--ln:#DCE3EF;--br:#1F3A8A;--ob:#fff;--hl:#FFD93D;--oh:#14213D;--ok:#1E8E5A;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0D1324;--sf:#161E36;--ink:#EEF1FA;--mu:#A3AECB;--ln:#2A3558;--br:#8FA8FF;--ob:#0D1324;--ok:#4cc58a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0D1324;--sf:#161E36;--ink:#EEF1FA;--mu:#A3AECB;--ln:#2A3558;--br:#8FA8FF;--ob:#0D1324;--ok:#4cc58a;color-scheme:dark}
*{box-sizing:border-box}html,body{height:100%}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.75 "IBM Plex Sans Arabic",Tahoma,system-ui,sans-serif}
.app{max-width:720px;margin:0 auto;padding:16px 16px calc(84px + env(safe-area-inset-bottom,0px))}
h1{font-size:1.6rem;margin:0 0 6px}h2{font-size:1.2rem;margin:0 0 10px}p{margin:0}
.mu{color:var(--mu)}
.card{background:var(--sf);border:1px solid var(--ln);border-radius:14px;padding:16px;margin-bottom:14px}
.btn{background:var(--br);color:var(--ob);border:0;border-radius:10px;padding:11px 18px;font:inherit;font-weight:700;cursor:pointer}
.btn.alt{background:transparent;color:var(--br);border:2px solid var(--br)}
.btn.hl{background:var(--hl);color:var(--oh)}
.btn:disabled{opacity:.5;cursor:default}
button:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible{outline:3px solid var(--hl);outline-offset:2px}
label{display:block;font-weight:500;margin:12px 0 4px}
input[type=text],input[type=tel],select,textarea{width:100%;border:1px solid var(--ln);background:var(--bg);color:var(--ink);border-radius:10px;padding:10px 12px;font:inherit}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
nav{position:fixed;inset:auto 0 0 0;background:var(--sf);border-top:1px solid var(--ln);display:flex;justify-content:space-around;padding:6px 4px calc(6px + env(safe-area-inset-bottom,0px));z-index:5}
nav button{flex:1;background:none;border:0;color:var(--mu);font:inherit;font-size:.72rem;padding:4px 0;cursor:pointer;line-height:1.3}
nav button b{display:block;font-size:1.3rem;font-weight:400}
nav button[aria-current=true]{color:var(--br);font-weight:700}
.flip{width:100%;min-height:160px;border:2px solid var(--ink);background:var(--sf);color:var(--ink);font:inherit;font-size:1.15rem;border-radius:14px;padding:18px;cursor:pointer;text-align:center;display:flex;flex-direction:column;justify-content:center;gap:6px}
.flip.back{background:var(--hl);color:var(--oh);border-color:var(--hl)}
.flip small{opacity:.7;font-size:.8rem}
.cl div{display:flex;gap:8px;align-items:center;padding:8px 0;border-top:1px solid var(--ln)}
.cl span{flex:1}.cl button{background:none;border:0;color:var(--mu);cursor:pointer;font:inherit}
summary{cursor:pointer;font-weight:700}
input[type=date]{border:1px solid var(--ln);background:var(--bg);color:var(--ink);border-radius:10px;padding:10px 12px;font:inherit}
.sh{padding:10px 4px}.sh b{display:block;font-size:.78rem;line-height:1.4}.sh small{font-size:.68rem}
.sb{width:60px;height:60px;margin:0 auto 6px;display:flex;align-items:center;justify-content:center;font-size:1.7rem;filter:grayscale(1)}
.sh.on .sb{filter:none}
.tab{display:none}.tab.on{display:block}
#gate,#act{position:fixed;inset:0;background:var(--bg);z-index:10;overflow:auto;padding:calc(24px + env(safe-area-inset-top,0px)) 16px 24px}
#gate .card,#act .card{max-width:440px;margin:0 auto}
.err{color:#C62828;font-size:.9rem;min-height:1.4em}
@media (prefers-color-scheme:dark){.err{color:#ff8a80}}
.lvl{display:flex;align-items:center;gap:14px}
.lvl .e{font-size:2.6rem}
.bar{height:10px;background:var(--ln);border-radius:9px;overflow:hidden;margin-top:8px}
.bar i{display:block;height:100%;background:var(--hl)}
.shields{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.sh{border:1px dashed var(--ln);border-radius:12px;padding:12px;text-align:center;opacity:.5}
.sh.on{opacity:1;border:2px solid var(--hl);background:var(--sf)}
.sh .e{font-size:2rem}.sh small{display:block;color:var(--mu)}
.time{font-size:4.4rem;font-weight:700;text-align:center;direction:ltr;font-variant-numeric:tabular-nums}
.plan div{padding:8px 0;border-top:1px solid var(--ln)}
.plan b{display:inline-block;min-width:74px}
.chip{display:inline-flex;gap:6px;align-items:center;background:var(--bg);border:1px solid var(--ln);border-radius:999px;padding:2px 12px;margin:3px}
.chip button{background:none;border:0;color:var(--mu);cursor:pointer;font:inherit}
.toast{position:fixed;top:calc(12px + env(safe-area-inset-top,0px));left:50%;transform:translateX(-50%);background:var(--hl);color:var(--oh);padding:10px 18px;border-radius:12px;font-weight:700;z-index:20;display:none}
@media (prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}
</style>
</head>
<body>
<div class="toast" id="toast" role="status"></div>
<div id="gate">
<div class="card">
<h1>أهلًا بيك في مذاكرتي</h1>
<p class="mu">سجّل بياناتك عشان تبدأ. كل الخانات مطلوبة.</p>
<label for="ph">رقم الهاتف</label>
<input type="tel" id="ph" inputmode="tel" placeholder="+20 100 000 0000" autocomplete="tel">
<label for="gr">السنة الدراسية</label>
<select id="gr"><option value="">اختر السنة</option>
<option>الصف الأول الابتدائي</option><option>الصف الثاني الابتدائي</option><option>الصف الثالث الابتدائي</option><option>الصف الرابع الابتدائي</option><option>الصف الخامس الابتدائي</option><option>الصف السادس الابتدائي</option>
<option>الصف الأول الإعدادي</option><option>الصف الثاني الإعدادي</option><option>الصف الثالث الإعدادي</option>
<option>الصف الأول الثانوي</option><option>الصف الثاني الثانوي</option><option>الصف الثالث الثانوي</option>
<option>جامعة</option></select>
<label for="co">الدولة</label>
<select id="co"><option value="">اختر الدولة</option>
<option>مصر</option><option>السعودية</option><option>الإمارات</option><option>الكويت</option><option>قطر</option><option>البحرين</option><option>عُمان</option><option>الأردن</option><option>فلسطين</option><option>لبنان</option><option>سوريا</option><option>العراق</option><option>اليمن</option><option>السودان</option><option>ليبيا</option><option>تونس</option><option>الجزائر</option><option>المغرب</option><option>موريتانيا</option><option>دولة أخرى</option></select>
<p class="err" id="ge" role="alert"></p>
<button class="btn" id="gs" style="width:100%" type="button">ابدأ المذاكرة</button>
</div>
</div>
<div id="act" style="display:none">
<div class="card">
<h1>فعّل التطبيق</h1>
<p class="mu">اكتب كود التفعيل اللي استلمته بعد الدفع.</p>
<label for="ac">كود التفعيل</label>
<input type="text" id="ac" placeholder="MZ-XXXX-XXXX" autocomplete="off" autocapitalize="characters" style="direction:ltr;text-align:center;letter-spacing:2px">
<p class="err" id="ae" role="alert"></p>
<button class="btn" id="ab2" style="width:100%" type="button">تفعيل</button>
<p class="mu" style="margin-top:14px;text-align:center">لسه معندكش كود؟</p>
<a class="btn alt" style="display:block;text-align:center;text-decoration:none;margin-top:8px" href="https://wa.me/201112447886?text=%D8%B9%D8%A7%D9%8A%D8%B2%20%D9%83%D9%88%D8%AF%20%D8%AA%D9%81%D8%B9%D9%8A%D9%84%20%D9%85%D8%B0%D8%A7%D9%83%D8%B1%D8%AA%D9%8A" rel="noopener">اطلب الكود على واتساب</a>
</div>
</div>
<div class="app">
<section class="tab on" id="t-home">
<h1>مذاكرتي</h1>
<div class="card">
<div class="lvl"><div class="e" id="le">🌱</div><div style="flex:1">
<div class="mu" style="font-size:.9rem">مستواك</div><h2 id="ln" style="margin:0">مبتدئ</h2>
<div class="bar"><i id="lb" style="width:0"></i></div>
<div class="mu" style="font-size:.85rem;margin-top:4px" id="lt"></div></div></div>
</div>
<div class="card"><div class="row" style="justify-content:space-around;text-align:center">
<div><h2 id="s-today">0</h2><span class="mu">مذاكرة اليوم</span></div>
<div><h2 id="s-total">0</h2><span class="mu">إجمالي الساعات</span></div>
<div><h2 id="s-streak">0</h2><span class="mu">أيام متتالية</span></div></div></div>
<p class="mu" id="nx" style="margin:-4px 0 12px"></p>
<div class="card"><h2>هدف اليوم</h2>
<div class="row"><span class="mu">هدفي بالساعات</span><select id="gl" style="width:auto"><option>1</option><option>2</option><option>3</option><option>4</option><option>5</option><option>6</option></select></div>
<div class="bar"><i id="gb" style="width:0"></i></div><p class="mu" id="gt" style="margin-top:6px"></p></div>
<div class="card"><h2>تحدي اليوم</h2><p id="chp" style="margin-bottom:10px"></p><button class="btn hl" id="chb" type="button">خلصت التحدي</button></div>
<div class="card"><h2>دروعك</h2><p class="mu" id="shc"></p><div class="bar"><i id="shb2" style="width:0"></i></div><button class="btn alt" id="shgo" type="button" style="margin-top:12px">شوف كل الدروع</button></div>
</section>
<section class="tab" id="t-timer">
<h1>مؤقت المذاكرة</h1>
<div class="card"><div class="time" id="tm">60:00</div>
<div class="row" style="justify-content:center;margin-top:10px">
<button class="btn" id="tg" type="button">ابدأ ساعة</button>
<button class="btn alt" id="tr" type="button">إعادة</button></div>
<p class="mu" style="text-align:center;margin-top:10px">الوقت بيتحسب في مستواك ودروعك وانت شغّال.</p></div>
<div class="card"><h2>أصوات تركيز</h2><div class="row">
<button class="btn alt" data-s="rain" type="button">🌧️ مطر</button>
<button class="btn alt" data-s="waves" type="button">🌊 موجات</button>
<button class="btn alt" data-s="off" type="button">إيقاف</button></div></div>
</section>
<section class="tab" id="t-plan">
<h1>خطة المذاكرة</h1>
<div class="card">
<label for="sb">أضف المواد اللي بتذاكرها</label>
<div class="row"><input type="text" id="sb" placeholder="مثال: فيزياء" style="flex:1;width:auto"><button class="btn" id="sa" type="button">أضف</button></div>
<div id="sl" style="margin-top:8px"></div>
<label for="hd">ساعات المذاكرة في اليوم</label>
<select id="hd"><option>1</option><option>2</option><option selected>3</option><option>4</option><option>5</option><option>6</option></select>
<label for="dd">أيام المذاكرة في الأسبوع</label>
<select id="dd"><option>3</option><option>4</option><option>5</option><option selected>6</option><option>7</option></select>
<button class="btn hl" id="pg" type="button" style="margin-top:14px;width:100%">اعمل الخطة</button>
</div>
<div class="card plan" id="po" hidden></div>
<div class="card"><h2>أيام الامتحانات</h2>
<div class="row"><input type="text" id="en" placeholder="المادة" aria-label="المادة" style="flex:1;min-width:110px;width:auto"><input type="date" id="ed" aria-label="تاريخ الامتحان" style="width:auto"><button class="btn" id="ea" type="button">أضف</button></div>
<div class="cl" id="el" style="margin-top:8px"></div></div>
</section>
<section class="tab" id="t-cards">
<h1>بطاقات المراجعة</h1>
<div class="card">
<p class="mu" id="cs" style="margin-bottom:10px"></p>
<button class="flip" id="cf" type="button"><small id="cle">سؤال</small><span id="ct">أضف أول بطاقة من تحت.</span></button>
<div class="row" id="cb" style="margin-top:10px;display:none">
<button class="btn" id="ck" type="button" style="flex:1">عرفتها ✅</button>
<button class="btn alt" id="cn" type="button" style="flex:1">لسه ❌</button></div>
</div>
<div class="card">
<h2>أضف بطاقة</h2>
<label for="cq">السؤال</label><textarea id="cq" rows="2" placeholder="مثال: ما هو قانون نيوتن الثاني؟"></textarea>
<label for="ca">الإجابة</label><textarea id="ca" rows="2" placeholder="القوة = الكتلة × العجلة"></textarea>
<button class="btn hl" id="cadd" type="button" style="margin-top:12px;width:100%">حفظ البطاقة</button>
</div>
<div class="card"><details><summary>كل البطاقات (<span id="cc">0</span>)</summary><div class="cl" id="cls"></div></details></div>
</section>
<section class="tab" id="t-shields">
<h1>دروعك</h1>
<div class="card"><p id="shc2"></p><div class="bar"><i id="shb" style="width:0"></i></div></div>
<div class="shields" id="shields"></div>
</section>
</div>
<nav aria-label="التنقل">
<button data-t="home" aria-current="true"><b>🏠</b>الرئيسية</button>
<button data-t="timer"><b>⏱️</b>المؤقت</button>
<button data-t="plan"><b>📅</b>الخطة</button>
<button data-t="cards"><b>🃏</b>البطاقات</button>
<button data-t="shields"><b>🛡️</b>الدروع</button>
</nav>
<script>
(function(){
var $=function(i){return document.getElementById(i)};
var S={u:null,act:false,cards:[],exams:[],goal:2,gd:'',ch:'',cdone:0,days:{},subj:[],plan:null,b:[]};
try{var r=JSON.parse(localStorage.getItem('sp1')||'null');if(r)S=Object.assign(S,r)}catch(e){}
function save(){try{localStorage.setItem('sp1',JSON.stringify(S))}catch(e){}}
function key(d){d=d||new Date();return d.getFullYear()+'-'+(d.getMonth()+1)+'-'+d.getDate()}
function toast(t){var e=$('toast');e.textContent=t;e.style.display='block';setTimeout(function(){e.style.display='none'},3500)}
function hrs(s){return (s/3600).toFixed(1).replace('.0','')}
var HS=["0acbc362233aa18b","e3e5a08eecd90dce","c5db5db09c78c59b","369b59dc904f1e46","b99ce993394338b7","54d0d90dc42a39b3","db3dd63f59f083dd","4a6b153d97afda95","c8ae167f6cd1d497","14b65d5f17c4cb76","2cfad91042bfc475","2196e8188c4ce29d","753df9bcd1ec64b7","d6d3e7f53aed026e","39e192c0829cc4d3","634e18bf2b5da409","ccfce01abfb89152","927e9ed1bd3ec0ed","beeedaaccdf07719","6fa79f1b5f1574d8","c6ba921a89ac62b8","6c63a85cd158b1a8","ea280124df096732","15b7b1f122be1bf8","2a3243dde2547e17","d6ba8a12ef5734a1","d856f1851a3629f9","2572658abfb05b0e","dd66ebe6d6f5a933","43c9c3e6bbb5cb47","52187974214c920a","6093881be02843dd","b42c0aef50baafd6","5a2f7647aee6d5e7","975abcf535371e64","9fc9bc34d6d7c352","a56f21f53cbb0a4d","c915604cb01bbfb8","fa197c34913a0120","ae9e3fd2b21e494e","b3f5cb7c321eecd9","216cd3bf57a5117f","1c3b298c24f46d26","eb209e4f4b1a215b","f78110f0c3ce5b80","91717d337348aa7b","4b70e1c3e1953695","760aa94c8ef7aef5","fb4fc97c6408490c","8d1d579620e7f41e","218f180fae28dde3","8970c4ea2a3e3a41","5c4c203d27c5245f","3e355a079f66cad5","4b35f2cd3ebe4a2d","489f973e3a5fdb4d","7ffdbe035e9c9437","387e37810650d8a7","e16d2b8e7e83e772","3c6fc17ba9f25783","12c79c7d66728261","f5cd8c5fd776f9ef","57d0497e3807f9b4","78561b5b20eab5ff","4f17a188b60caca8","74dc87f01557bc55","1050d4673a9e0d03","ac9c7857f652f6db","2e226c95936ccfd7","545035e71c34a332","69447a37a1d1469e","4241c20dfdf43371","e6dd1ebd187f5983","83e40be199636731","1c13ebbb51bf29ee","bf17567a58dedf09","6b31d30cf00ec13b","520cad08fd8d1dd8","1ab84866a1ac9c94","b6a720bc07d478e3","e21056fbfcc37ce4","9744009655598845","d573f3a825f9d624","7efdbac1acdab8ea","562f23ad1ccb6139","3f0563b6fc67a2e4","b86f768c335fdb57","e3223b5476d5827b","f8bfeec380dc8e52","4d75428e4cadc9fc","d645dcde03b944ab","5bbf21b768225243","e419990204fd73c6","34aec9783ced5948","9233c2edc3463827","2c198e91e28b9a77","a0bef735c6e3e44f","121eacbd686960d0","82e9314bd8e54e2b","daf1598d1f372c49"];
function gate(){$('gate').style.display=S.u?'none':'block';$('act').style.display=(S.u&&!S.act)?'block':'none'}
function sha(t){var b=new TextEncoder().encode(t);return crypto.subtle.digest('SHA-256',b).then(function(d){
return Array.from(new Uint8Array(d)).map(function(x){return ('0'+x.toString(16)).slice(-2)}).join('')})}
$('ab2').onclick=function(){
var c=$('ac').value.toUpperCase().replace(/[^A-Z0-9]/g,''),e=$('ae');
if(c.length<10){e.textContent='اكتب الكود كامل.';return}
if(!window.crypto||!crypto.subtle){e.textContent='افتح التطبيق من رابط آمن (https) عشان التفعيل يشتغل.';return}
sha('mz26|'+c).then(function(h){
if(HS.indexOf(h.slice(0,16))<0){e.textContent='الكود غير صحيح. راجع الكود وجرب تاني.';return}
e.textContent='';S.act=true;save();gate();render();toast('تم التفعيل. ذاكر بنجاح!')})};
$('gs').onclick=function(){
var p=$('ph').value.trim(),g=$('gr').value,c=$('co').value,e=$('ge');
if(!/^\+?[0-9\s\-]{8,16}$/.test(p)){e.textContent='اكتب رقم هاتف صحيح (8 أرقام على الأقل).';return}
if(!g){e.textContent='اختر السنة الدراسية.';return}
if(!c){e.textContent='اختر الدولة.';return}
S.u={phone:p,grade:g,country:c};save();gate();render();
};
document.querySelectorAll('nav button').forEach(function(b){b.onclick=function(){
document.querySelectorAll('nav button').forEach(function(x){x.removeAttribute('aria-current')});
b.setAttribute('aria-current','true');
document.querySelectorAll('.tab').forEach(function(t){t.classList.remove('on')});
$('t-'+b.dataset.t).classList.add('on');window.scrollTo(0,0)}});
var LV=[[0,'مبتدئ','🌱'],[5,'متوسط','📘'],[15,'متقدم','🚀'],[30,'محترف','👑']];
function total(){var t=0;for(var k in S.days)t+=S.days[k];return t}
function streak(){var n=0,d=new Date();if(!(S.days[key(d)]>=1800))d.setDate(d.getDate()-1);
while(S.days[key(d)]>=1800){n++;d.setDate(d.getDate()-1)}return n}
function render(){
var h=total()/3600,i=0;for(var k=0;k<LV.length;k++)if(h>=LV[k][0])i=k;
$('le').textContent=LV[i][2];$('ln').textContent=LV[i][1];
var nx=LV[i+1];
if(nx){$('lb').style.width=Math.min(100,(h-LV[i][0])/(nx[0]-LV[i][0])*100)+'%';
$('lt').textContent='باقي '+hrs((nx[0]-h)*3600)+' ساعة للمستوى: '+nx[1]}
else{$('lb').style.width='100%';$('lt').textContent='وصلت لأعلى مستوى'}
$('s-today').textContent=hrs(S.days[key()]||0)+' س';
$('s-total').textContent=hrs(total())+' س';
$('s-streak').textContent=streak();
rsh();
rs();rh();
}
var DUR=3600,left=DUR,tid=null,last=0,sv=0;
function fm(s){var m=Math.floor(s/60),r=s%60;return (m<10?'0':'')+m+':'+(r<10?'0':'')+r}
function tshow(){$('tm').textContent=fm(left);document.title=(tid?fm(left)+' – ':'')+'مذاكرتي'}
function tstop(){clearInterval(tid);tid=null;$('tg').textContent='ابدأ ساعة';save();render()}
function tick(){
var n=Date.now(),d=Math.min(5,Math.round((n-last)/1000));if(d<1)return;last=n;
d=Math.min(d,left);left-=d;var k=key();S.days[k]=(S.days[k]||0)+d;sv+=d;
if(sv>=10){sv=0;save();render()}
if(left<=0){tstop();left=DUR;toast('خلصت ساعة مذاكرة. خد راحة!')}
tshow();
}
$('tg').onclick=function(){
if(tid){tstop();return}
last=Date.now();$('tg').textContent='إيقاف مؤقت';tid=setInterval(tick,1000);
};
$('tr').onclick=function(){if(tid)tstop();left=DUR;tshow()};
var DN=['السبت','الأحد','الإثنين','الثلاثاء','الأربعاء','الخميس','الجمعة'];
function rs(){var b=$('sl');b.innerHTML='';
S.subj.forEach(function(s,i){var c=document.createElement('span');c.className='chip';
var t=document.createElement('span');t.textContent=s;
var x=document.createElement('button');x.type='button';x.textContent='×';x.setAttribute('aria-label','حذف '+s);
x.onclick=function(){S.subj.splice(i,1);save();rs()};
c.appendChild(t);c.appendChild(x);b.appendChild(c)});
var po=$('po');
if(S.plan){po.hidden=false;po.innerHTML='';var h=document.createElement('h2');h.textContent='خطتك الأسبوعية';po.appendChild(h);
S.plan.forEach(function(d){var r=document.createElement('div'),a=document.createElement('b');
a.textContent=d.d;r.appendChild(a);r.appendChild(document.createTextNode(d.s.join(' ، ')));po.appendChild(r)})}
}
$('sa').onclick=function(){var v=$('sb').value.trim();if(!v)return;
if(S.subj.indexOf(v)<0)S.subj.push(v);$('sb').value='';save();rs()};
$('sb').onkeydown=function(e){if(e.key==='Enter'){e.preventDefault();$('sa').click()}};
$('pg').onclick=function(){
if(!S.subj.length){toast('أضف مادة واحدة على الأقل');return}
var h=+$('hd').value,n=+$('dd').value,p=[],c=0;
for(var i=0;i<n;i++){var a=[];for(var j=0;j<h;j++){a.push(S.subj[c%S.subj.length]+' (ساعة)');c++}
p.push({d:DN[i],s:a})}
S.plan=p;save();rs()};
var cur=-1,flipped=false;
function cshow(){
var cf=$('cf'),n=S.cards.length,m=S.cards.filter(function(c){return c.k>=3}).length;
$('cs').textContent=n?('أتقنت '+m+' من '+n+' بطاقة'):'';
$('cc').textContent=n;
if(cur<0||cur>=n){cur=-1;cf.className='flip';$('cle').textContent='سؤال';$('ct').textContent='أضف أول بطاقة من تحت.';$('cb').style.display='none'}
else{var c=S.cards[cur];cf.className='flip'+(flipped?' back':'');
$('cle').textContent=flipped?'الإجابة':'السؤال (اضغط لقلب البطاقة)';
$('ct').textContent=flipped?c.a:c.q;$('cb').style.display=flipped?'flex':'none'}
var L=$('cls');L.innerHTML='';
S.cards.forEach(function(c,i){var d=document.createElement('div'),t=document.createElement('span'),x=document.createElement('button');
t.textContent=c.q;x.type='button';x.textContent='حذف';
x.onclick=function(){S.cards.splice(i,1);cur=-1;save();cnext()};
d.appendChild(t);d.appendChild(x);L.appendChild(d)});
}
function cnext(){
var n=S.cards.length;flipped=false;
if(!n){cur=-1;cshow();return}
var pool=[];S.cards.forEach(function(c,i){if(c.k<3&&i!==cur)pool.push(i)});
if(!pool.length)S.cards.forEach(function(c,i){if(i!==cur)pool.push(i)});
if(!pool.length)pool=[0];
cur=pool[Math.floor(Math.random()*pool.length)];cshow();
}
$('cf').onclick=function(){if(cur<0)return;flipped=!flipped;cshow()};
function cans(ok){if(cur<0)return;var c=S.cards[cur];c.k=ok?(c.k||0)+1:0;save();
if(ok&&c.k===3)toast('أتقنت بطاقة! كمل');cnext()}
$('ck').onclick=function(){cans(true)};$('cn').onclick=function(){cans(false)};
$('cadd').onclick=function(){var q=$('cq').value.trim(),a=$('ca').value.trim();
if(!q||!a){toast('اكتب السؤال والإجابة');return}
S.cards.push({q:q,a:a,k:0});$('cq').value='';$('ca').value='';save();
if(cur<0)cnext();else cshow();toast('اتحفظت البطاقة')};
var CH=['ذاكر 45 دقيقة من غير ما تفتح موبايلك','لخّص درس في 5 أسطر','راجع 5 بطاقات في تبويب البطاقات','حل 10 مسائل في مادة بتضعف فيها','اشرح درس لحد من أهلك بصوت عالي','اكتب 3 أسئلة متوقعة في الامتحان','نظّم مكان مذاكرتك وابدأ بأصعب مادة'];
function dl(d){var t=new Date();t.setHours(0,0,0,0);return Math.round((new Date(d+'T00:00')-t)/864e5)}
function rh(){
var g=S.goal||2,t=S.days[key()]||0,done=t>=g*3600;
$('gl').value=g;$('gb').style.width=Math.min(100,t/(g*3600)*100)+'%';
$('gt').textContent=done?'حققت هدف اليوم 🎉':'باقي '+hrs(g*3600-t)+' ساعة على هدفك';
if(done&&S.gd!==key()){S.gd=key();save();toast('حققت هدف اليوم! 🎉')}
$('chp').textContent=CH[Math.floor(Date.now()/864e5)%CH.length];
var cd=S.ch===key();$('chb').disabled=cd;$('chb').textContent=cd?'خلصت تحدي اليوم ✅':'خلصت التحدي';
var nx=null;S.exams.forEach(function(e){var d=dl(e.d);if(d>=0&&(!nx||d<nx.d))nx={n:e.n,d:d}});
$('nx').textContent=nx?('أقرب امتحان: '+nx.n+' '+(nx.d?'بعد '+nx.d+' يوم':'النهاردة')):'';
var L=$('el');L.innerHTML='';
S.exams.slice().sort(function(a,b){return a.d<b.d?-1:1}).forEach(function(e){
var d=dl(e.d),r=document.createElement('div'),t1=document.createElement('span'),x=document.createElement('button');
t1.textContent=e.n+' – '+(d<0?'عدّى':d===0?'النهاردة':'باقي '+d+' يوم');x.type='button';x.textContent='حذف';
x.onclick=function(){S.exams.splice(S.exams.indexOf(e),1);save();rh()};
r.appendChild(t1);r.appendChild(x);L.appendChild(r)});
}
$('gl').onchange=function(){S.goal=+$('gl').value;save();rh()};
$('chb').onclick=function(){if(S.ch===key())return;S.ch=key();S.cdone=(S.cdone||0)+1;save();render();toast('برافو! خلصت تحدي اليوم')};
$('ea').onclick=function(){var n=$('en').value.trim(),d=$('ed').value;if(!n||!d){toast('اكتب المادة والتاريخ');return}
S.exams.push({n:n,d:d});$('en').value='';save();rh()};
var ac=null,sn=null;
function snd(t){
if(sn){try{sn.stop()}catch(e){}sn=null}
if(t==='off')return;
try{ac=ac||new (window.AudioContext||window.webkitAudioContext)();ac.resume();
var len=ac.sampleRate*2,buf=ac.createBuffer(1,len,ac.sampleRate),d=buf.getChannelData(0),l=0,o=null;
for(var i=0;i<len;i++){var w=Math.random()*2-1;l=(l+0.02*w)/1.02;d[i]=t==='rain'?w:l*3.5}
var src=ac.createBufferSource();src.buffer=buf;src.loop=true;
var f=ac.createBiquadFilter(),g=ac.createGain();
if(t==='rain'){f.type='highpass';f.frequency.value=1200;g.gain.value=.18}
else{f.type='lowpass';f.frequency.value=500;g.gain.value=.5;o=ac.createOscillator();var og=ac.createGain();o.frequency.value=.12;og.gain.value=.3;o.connect(og);og.connect(g.gain);o.start()}
src.connect(f);f.connect(g);g.connect(ac.destination);src.start();
sn={stop:function(){src.stop();if(o)o.stop()}};
}catch(e){toast('الصوت مش متاح على جهازك')}
}
document.querySelectorAll('[data-s]').forEach(function(b){b.onclick=function(){snd(b.dataset.s)}});
var SH=[["T", 600, "🥉", "أول خطوة", "10 دقايق مذاكرة"], ["T", 3600, "⏰", "ساعة أولى", "إجمالي ساعة"], ["T", 10800, "📖", "3 ساعات", "إجمالي المذاكرة"], ["T", 18000, "✏️", "5 ساعات", "إجمالي المذاكرة"], ["T", 36000, "🏆", "10 ساعات", "إجمالي المذاكرة"], ["T", 54000, "📚", "15 ساعة", "إجمالي المذاكرة"], ["T", 72000, "🎯", "20 ساعة", "إجمالي المذاكرة"], ["T", 108000, "🥇", "30 ساعة", "إجمالي المذاكرة"], ["T", 180000, "💎", "50 ساعة", "إجمالي المذاكرة"], ["T", 270000, "🌟", "75 ساعة", "إجمالي المذاكرة"], ["T", 360000, "👑", "100 ساعة", "إجمالي المذاكرة"], ["B", 3600, "🕐", "ساعة في يوم", "ساعة في يوم واحد"], ["B", 7200, "🛡️", "درع الساعتين", "ساعتين في يوم واحد"], ["B", 10800, "⚡", "3 ساعات في يوم", "في يوم واحد"], ["B", 14400, "☄️", "4 ساعات في يوم", "في يوم واحد"], ["B", 18000, "🚀", "5 ساعات في يوم", "في يوم واحد"], ["B", 21600, "🦸", "6 ساعات في يوم", "في يوم واحد"], ["K", 2, "🌿", "يومين ورا بعض", "30 دقيقة كل يوم"], ["K", 3, "🔥", "3 أيام متتالية", "30 دقيقة كل يوم"], ["K", 5, "🌈", "5 أيام متتالية", "30 دقيقة كل يوم"], ["K", 7, "🗓️", "أسبوع كامل", "7 أيام متتالية"], ["K", 10, "🧗", "10 أيام متتالية", "30 دقيقة كل يوم"], ["K", 14, "🦅", "أسبوعين متتاليين", "14 يوم"], ["K", 21, "🐉", "21 يوم متتالي", "30 دقيقة كل يوم"], ["K", 30, "🏔️", "شهر كامل", "30 يوم متتالي"], ["Y", 5, "🐣", "5 أيام مذاكرة", "أي 5 أيام"], ["Y", 10, "🐥", "10 أيام مذاكرة", "أي 10 أيام"], ["Y", 20, "🦉", "20 يوم مذاكرة", "أي 20 يوم"], ["Y", 30, "🐺", "30 يوم مذاكرة", "أي 30 يوم"], ["Y", 50, "🦁", "50 يوم مذاكرة", "أي 50 يوم"], ["Y", 100, "🦄", "100 يوم مذاكرة", "أي 100 يوم"], ["C", 1, "🃏", "أول بطاقة", "أضف بطاقة مراجعة"], ["C", 10, "🗂️", "10 بطاقات", "أضف 10 بطاقات"], ["C", 25, "🧾", "25 بطاقة", "أضف 25 بطاقة"], ["C", 50, "🗃️", "50 بطاقة", "أضف 50 بطاقة"], ["C", 100, "🎴", "100 بطاقة", "أضف 100 بطاقة"], ["M", 1, "✅", "أول بطاقة متقنة", "أتقن بطاقة"], ["M", 5, "🧩", "أتقنت 5 بطاقات", "أتقن 5 بطاقات"], ["M", 10, "🔑", "أتقنت 10 بطاقات", "أتقن 10 بطاقات"], ["M", 20, "🧠", "متقن البطاقات", "أتقن 20 بطاقة"], ["M", 50, "🔬", "أتقنت 50 بطاقة", "أتقن 50 بطاقة"], ["H", 1, "🎲", "أول تحدي", "خلّص تحدي يومي"], ["H", 3, "🎪", "3 تحديات", "خلّص 3 تحديات"], ["H", 5, "⚔️", "محارب التحديات", "خلّص 5 تحديات"], ["H", 10, "🏹", "10 تحديات", "خلّص 10 تحديات"], ["H", 20, "🥋", "20 تحدي", "خلّص 20 تحدي"], ["H", 30, "🏅", "30 تحدي", "خلّص 30 تحدي"], ["E", 1, "📅", "أول امتحان", "سجّل امتحان"], ["E", 3, "🧮", "3 امتحانات", "سجّل 3 امتحانات"], ["E", 5, "🎓", "5 امتحانات", "سجّل 5 امتحانات"]];
var VAL={T:total,B:function(){var m=0;for(var k in S.days)m=Math.max(m,S.days[k]);return m},K:streak,
Y:function(){var c=0;for(var k in S.days)if(S.days[k]>0)c++;return c},C:function(){return S.cards.length},
M:function(){return S.cards.filter(function(c){return c.k>=3}).length},H:function(){return S.cdone||0},E:function(){return S.exams.length}};
var COL=['#CD7F32','#9AA7B8','#F5B700','#3FB6F0','#9B6BFF'];
var SHP=["polygon(0 0,100% 0,100% 55%,50% 100%,0 55%)", "polygon(25% 5%,75% 5%,100% 50%,75% 95%,25% 95%,0 50%)", "polygon(50% 0,100% 50%,50% 100%,0 50%)", "polygon(50% 0,61% 35%,98% 35%,68% 57%,79% 91%,50% 70%,21% 91%,32% 57%,2% 35%,39% 35%)", "circle(50%)", "polygon(30% 0,70% 0,100% 30%,100% 70%,70% 100%,30% 100%,0 70%,0 30%)", "polygon(50% 0,100% 38%,82% 100%,18% 100%,0 38%)"];
function rsh(){
var box=$('shields'),nw=[],ok=0,vals={},pos={},cnt={};box.innerHTML='';
for(var c in VAL)vals[c]=VAL[c]();
SH.forEach(function(s){cnt[s[0]]=(cnt[s[0]]||0)+1});
SH.forEach(function(s,i){
var p=pos[s[0]]||0;pos[s[0]]=p+1;var tier=Math.min(4,Math.floor(p*5/cnt[s[0]]));
var on=S.b.indexOf(s[3])>=0||vals[s[0]]>=s[1];
if(on){ok++;if(S.b.indexOf(s[3])<0){S.b.push(s[3]);nw.push(s[3])}}
var d=document.createElement('div');d.className='sh'+(on?' on':'');
var sb=document.createElement('div');sb.className='sb';sb.style.background=COL[tier];sb.style.clipPath=SHP[i%7];sb.style.webkitClipPath=SHP[i%7];sb.textContent=s[2];
var b=document.createElement('b');b.textContent=s[3];
var m=document.createElement('small'),tm=s[0]==='T'||s[0]==='B';
m.textContent=on?s[4]:(tm?hrs(Math.min(vals[s[0]],s[1]))+'/'+hrs(s[1])+' س':Math.min(vals[s[0]],s[1])+'/'+s[1]);
d.appendChild(sb);d.appendChild(b);d.appendChild(m);box.appendChild(d);
});
var t='حصلت على '+ok+' من '+SH.length+' درع';
$('shc').textContent=t;$('shc2').textContent=t;
$('shb').style.width=$('shb2').style.width=(ok/SH.length*100)+'%';
if(nw.length){save();toast(nw.length===1?'درع جديد: '+nw[0]+' 🛡️':'حصلت على '+nw.length+' دروع جديدة! 🛡️')}
}
$('shgo').onclick=function(){document.querySelector('nav button[data-t="shields"]').click()};
gate();render();tshow();cnext();
})();
</script>
</body>
</html>
