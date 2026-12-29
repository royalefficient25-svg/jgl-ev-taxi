<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>JGL EV TAXI | Yangon ↔ Taungoo</title>
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;600;800&family=Noto+Sans+Myanmar:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#fff;--fg:#0b1f3a;--mut:#5a6b82;--soft:#f1f5f9;--line:#d5deea;--navy:#0b1f3a;--cy:#00b8d9;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0);color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#081528;--fg:#eef4fb;--mut:#9fb0c8;--soft:#10223d;--line:#27405f;color-scheme:dark}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--fg);font:16px/1.6 Manrope,'Noto Sans Myanmar',sans-serif}
.w{max-width:880px;margin:auto;padding:0 16px}
header,.hero,footer{background:var(--navy);color:#fff}
header .w{display:flex;justify-content:space-between;align-items:center;padding-block:12px}
header b{font-size:1.15rem}
button,input,select{font:inherit}
button,.btn{cursor:pointer;border:1px solid var(--line);background:var(--bg);color:var(--fg);border-radius:8px;padding:10px 14px;text-decoration:none;display:inline-block;text-align:center}
header button{background:none;color:#fff;border-color:#27405f}
.hero{padding:20px 0 90px}
h1{font-size:clamp(1.8rem,7vw,3rem);line-height:1.25;margin:0;font-weight:800}
.hero p{margin:8px 0;color:#c7d6ea}
svg{display:block;width:100%;max-width:460px;margin:12px auto 0}
.card{background:var(--bg);border:1px solid var(--line);border-radius:16px;padding:16px;margin-bottom:16px}
#book{margin-top:-70px;box-shadow:0 12px 30px #0002}
.grid{display:grid;gap:12px;grid-template-columns:repeat(auto-fit,minmax(210px,1fr))}
label{display:block;font-size:.85rem;color:var(--mut)}
input,select{width:100%;padding:11px;border:1px solid var(--line);border-radius:8px;background:var(--bg);color:var(--fg);margin-top:4px}
.tabs{display:flex;gap:8px;margin-bottom:12px}
.tabs button,.seat{flex:1}
.on{background:var(--navy)!important;color:#fff!important;border-color:var(--cy)!important}
.go{width:100%;background:var(--cy);border:0;color:#04162b;font-weight:800;margin-top:14px;padding:14px}
button:disabled{opacity:.4;cursor:not-allowed}
:focus-visible{outline:3px solid var(--cy)}
.seats{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;max-width:300px}
.drv{grid-column:span 2;background:var(--soft);border-radius:8px;padding:10px;text-align:center}
h2{font-size:1.25rem;margin:4px 0 10px}
h3{font-size:1rem;margin:14px 0 6px}
table{width:100%;border-collapse:collapse;margin-top:10px}
td{padding:6px 0;border-bottom:1px solid var(--line)}
td+td{text-align:right}
.bk{border-top:1px solid var(--line);padding:12px 0;white-space:pre-line}
.actions{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.actions .btn,.actions button{flex:1;min-width:140px;font-weight:600}
.btn-msg{background:#0084ff;color:#fff;border:0}
.btn-call{background:#087f5b;color:#fff;border:0}
.btn-copy{background:var(--navy);color:#fff;border:0}
.summary{background:var(--soft);padding:12px;border-radius:10px;white-space:pre-line;font-size:.95rem;margin-top:10px}
#msg{color:#d9480f;font-weight:600;margin:8px 0}
footer{padding:24px 0;margin-top:24px;font-size:.9rem}
[hidden]{display:none!important}
</style>
</head>
<body>
<header>
  <div class="w">
    <b>JGL EV TAXI</b>
    <button id="lang">မြန်မာ</button>
  </div>
</header>

<section class="hero">
  <div class="w">
    <h1 data-t="h1">Yangon ↔ Taungoo, from your door</h1>
    <p data-t="tag">Door-to-Door Electric Taxi Service</p>
    <svg viewBox="0 0 400 150" role="img" aria-label="White electric SUV">
      <path fill="#fff" d="M20 108V82q4-12 30-18l52-8q35-32 75-34h75q45 2 72 36l45 10q14 6 14 22v18z"/>
      <path fill="#1c365c" d="M118 57q28-24 60-26h25v28zM212 31h40q30 2 50 29l-90-1z"/>
      <path stroke="#00b8d9" stroke-width="4" d="M22 86h30M352 76h28"/>
      <g fill="#07111f" stroke="#c7d6ea" stroke-width="7"><circle cx="92" cy="112" r="25"/><circle cx="308" cy="112" r="25"/></g>
    </svg>
    <p style="text-align:center">Toyota bZ3X <span data-t="ev">electric SUV</span></p>
  </div>
</section>

<main class="w">
  <div class="card" id="book">
    <div class="tabs">
      <button id="ow" class="on" data-t="ow">One-way</button>
      <button id="rt" data-t="rt">Round trip</button>
    </div>
    <div class="grid">
      <label><span data-t="route">Route</span>
        <select id="route">
          <option value="YT">Yangon → Taungoo</option>
          <option value="TY">Taungoo → Yangon</option>
        </select>
      </label>
      <label><span data-t="dep">Departure date</span><input type="date" id="d1"></label>
      <label><span data-t="time">Time</span>
        <select id="t1"><option>06:00</option><option>13:00</option></select>
      </label>
      <label id="l2" hidden><span data-t="ret">Return date</span><input type="date" id="d2"></label>
      <label id="l3" hidden><span data-t="rtime">Return time</span>
        <select id="t2"><option>06:00</option><option>13:00</option></select>
      </label>
      <label><span data-t="pax">Passengers</span>
        <select id="pax"><option>1</option><option>2</option><option>3</option><option>4</option></select>
      </label>
    </div>
    <button class="go" id="search" data-t="search">Choose seats</button>
  </div>

  <div id="step" hidden>
    <div class="card">
      <h2 data-t="seat">Select seats</h2>
      <div id="maps"></div>
    </div>
    <div class="card">
      <h2 data-t="door">Pickup and drop-off</h2>
      <div class="grid" id="places"></div>
    </div>
    <div class="card">
      <h2 data-t="you">Passenger and payment</h2>
      <div class="grid">
        <label><span data-t="name">Full name</span><input id="name" autocomplete="name"></label>
        <label><span data-t="phone">Phone (09…)</span><input id="phone" type="tel" inputmode="tel"></label>
        <label><span data-t="pay">Pay with</span>
          <select id="pay">
            <option>KBZPay</option>
            <option>WavePay</option>
            <option>Cash</option>
          </select>
        </label>
        <label><span data-t="txn">Transaction ID (if already paid)</span><input id="txn"></label>
      </div>
      <p><span data-t="payhelp">Pay by KBZPay or WavePay to this number, then enter the transaction ID or send booking details to confirm.</span> <b>09775181950</b></p>
      <div id="total"></div>
      <button class="go" id="ok" data-t="confirm">Create booking & send</button>
    </div>
  </div>

  <p id="msg" role="alert"></p>

  <div class="card" id="sendBox" hidden>
    <h2 data-t="sendTitle">Send your booking to confirm</h2>
    <div class="summary" id="bkText"></div>
    <div class="actions">
      <button class="btn-copy" id="copyBtn" data-t="copy">Copy booking details</button>
      <a class="btn btn-msg" id="msgrBtn" href="https://m.me/YOUR_PAGE_USERNAME" target="_blank" rel="noopener" data-t="messenger">Open Messenger</a>
      <a class="btn btn-call" href="tel:09775181950" data-t="call">Call 09775181950</a>
      <a class="btn" id="smsBtn" href="#" data-t="sms">Send SMS</a>
    </div>
  </div>

  <div class="card">
    <h2 data-t="look">My bookings (on this device)</h2>
    <label><span data-t="q">Booking number or phone</span><input id="q"></label>
    <button class="go" id="find" data-t="find">Find booking</button>
    <div id="res"></div>
  </div>

  <p data-t="note">Seat 1 is the front seat (70,000 MMK). Seats 2 to 4 are back seats (60,000 MMK). Extra township charges apply as listed.</p>
</main>

<footer>
  <div class="w">JGL EV TAXI • Yangon ↔ Taungoo • Phone: 09775181950</div>
</footer>

<script>
const $=id=>document.getElementById(id);

// ======= ပြင်ဆင်ရန် နေရာ (ဖုန်းနံပါတ်၊ Messenger Page Username နဲ့ ဈေးနှုန်းများ) =======
const SHOP_PHONE = '09775181950';
const MESSENGER_URL = 'https://m.me/YOUR_PAGE_USERNAME'; // သင့် Facebook Page username နဲ့ ပြောင်းထည့်ပါ

const cfg = {
  front: 70000, // ရှေ့ခုံ (Seat 1)
  back: 60000,  // နောက်ခုံ (Seat 2, 3, 4)
  y: [ // ရန်ကုန် မြို့နယ်များနှင့် အပိုကြေး (MMK)
    {n:'Ahlone', f:0}, {n:'Bahan', f:0}, {n:'Dagon', f:0},
    {n:'Hlaing', f:0}, {n:'Insein', f:5000}, {n:'Kamayut', f:0},
    {n:'Kyimyindaing', f:0}, {n:'Latha', f:0}, {n:'Mayangone', f:0},
    {n:'Mingaladon', f:5000}, {n:'North Dagon', f:5000}, {n:'North Okkalapa', f:5000},
    {n:'Sanchaung', f:0}, {n:'Shwepyithar', f:10000}, {n:'South Dagon', f:5000},
    {n:'South Okkalapa', f:0}, {n:'Tamwe', f:0}, {n:'Thingangyun', f:0}, {n:'Yankin', f:0}
  ],
  t: [ // တောင်ငူ မြို့နယ်/နေရာများနှင့် အပိုကြေး (MMK)
    {n:'Taungoo Town', f:0},
    {n:'Taungoo Station', f:0},
    {n:'Kyaukkyi', f:5000},
    {n:'Oktwin', f:5000},
    {n:'Yedashe', f:10000}
  ]
};
// =========================================================================

const esc=v=>String(v??'').replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
const mmk=n=>(+n||0).toLocaleString('en')+' MMK';

const MY={
  h1:'ရန်ကုန် ↔ တောင်ငူ၊ အိမ်တိုင်ရာရောက်',
  tag:'အိမ်တိုင်ရာရောက် လျှပ်စစ်တက္ကစီ ဝန်ဆောင်မှု',
  ev:'လျှပ်စစ်ကား',
  ow:'အသွား',
  rt:'အသွားအပြန်',
  route:'ခရီးစဉ်',
  dep:'ထွက်ခွာမည့်ရက်',
  time:'အချိန်',
  ret:'ပြန်မည့်ရက်',
  rtime:'ပြန်ချိန်',
  pax:'ခရီးသည်ဦးရေ',
  search:'ထိုင်ခုံရွေးမည်',
  seat:'ထိုင်ခုံရွေးပါ',
  door:'ကြိုမည့်နေရာနှင့် ပို့မည့်နေရာ',
  you:'ခရီးသည်နှင့် ငွေပေးချေမှု',
  name:'အမည်',
  phone:'ဖုန်းနံပါတ် (09…)',
  pay:'ငွေပေးချေနည်း',
  txn:'ငွေလွှဲအမှတ် (ပေးပြီးလျှင်)',
  payhelp:'KBZPay သို့မဟုတ် WavePay ဖြင့် ဤနံပါတ်သို့ လွှဲပြီး ဘိုကင်အချက်အလက်ကို ပေးပို့အတည်ပြုပါ။',
  confirm:'ဘိုကင်အချက်အလက် ထုတ်ယူမည်',
  sendTitle:'အတည်ပြုရန် ဘိုကင်ကို ပေးပို့ပါ',
  copy:'စာသား Copy ကူးမည်',
  messenger:'Messenger ဖြင့်ပို့မည်',
  call:'ဖုန်းခေါ်မည် 09775181950',
  sms:'SMS ပို့မည်',
  look:'ကျွန်ုပ်၏ဘိုကင်များ (ဤဖုန်း/စက်ထဲတွင်)',
  q:'ဘိုကင်နံပါတ် သို့မဟုတ် ဖုန်း',
  find:'ရှာမည်',
  note:'ရှေ့ခုံ (Seat 1) ၇၀,၀၀၀ ကျပ်၊ နောက်ခုံ (Seat 2–4) ၆၀,၀၀၀ ကျပ် ဖြစ်ပါသည်။ မြို့နယ်အလိုက် အပိုကြေး ရှိနိုင်ပါသည်။',
  pick:'ကြိုမည့်',
  drop:'ပို့မည့်',
  tw:'မြို့နယ်',
  wd:'ရပ်ကွက်',
  st:'လမ်းနှင့် အိမ်အမှတ်',
  base:'အခြေခံကားခ',
  px:'ကြိုခ အပို',
  dx:'ပို့ခ အပို',
  out:'အသွား',
  back:'အပြန်',
  driver:'ယာဉ်မောင်း',
  total:'စုစုပေါင်း'
};
const EN={
  pick:'Pickup', drop:'Drop-off', tw:'township', wd:'ward', st:'street and house no.',
  base:'Base route fare', px:'Pickup extra charge', dx:'Drop-off extra charge',
  out:'Outbound', back:'Return', driver:'Driver', total:'Total'
};
document.querySelectorAll('[data-t]').forEach(e=>EN[e.dataset.t]=e.textContent);

let my=false, round=false, sel=[[],[]], legs=[];
const T=k=>(my?MY:EN)[k], say=(a,b)=>$('msg').textContent=my?b:a;

function quote(ls,a,b){
  if(!ls[0]) return null;
  const c=ls[0].dir==='YT'?['y','t']:['t','y'];
  const f=(k,n)=>cfg[k].find(x=>x.n===n);
  const x=f(c[0],a), z=f(c[1],b);
  const base=ls.reduce((t,l)=>t+l.seats.reduce((u,q)=>u+(q===1?cfg.front:cfg.back),0),0);
  const pick=x?x.f*ls.length:0, drop=z?z.f*ls.length:0;
  return {base, pick, drop, total:base+pick+drop, ok:!!(x&&z)};
}

function total(){
  const q=quote(legs.map((l,i)=>({dir:l.dir,seats:sel[i]})), $('pick0')?.value, $('drop0')?.value);
  $('total').innerHTML = q ? `<table>
    <tr><td>${T('base')}</td><td>${mmk(q.base)}</td></tr>
    <tr><td>${T('px')}</td><td>${mmk(q.pick)}</td></tr>
    <tr><td>${T('dx')}</td><td>${mmk(q.drop)}</td></tr>
    <tr><td><b>${T('total')}</b></td><td><b>${mmk(q.total)}</b></td></tr>
  </table>` : '';
}

function places(){
  const c=$('route').value==='YT'?['y','t']:['t','y'];
  const old=[...$('places').querySelectorAll('input,select')].map(e=>e.value);
  $('places').innerHTML=['pick','drop'].map((k,i)=>`<div>
    <h3>${T(k)} (${c[i]==='y'?'Yangon':'Taungoo'})</h3>
    <label>${T(k)} ${T('tw')}
      <select id="${k}0">
        <option value="">—</option>
        ${cfg[c[i]].map(x=>`<option value="${esc(x.n)}">${esc(x.n)} (+${mmk(x.f)})</option>`).join('')}
      </select>
    </label>
    <label>${T(k)} ${T('wd')}<input id="${k}1"></label>
    <label>${T(k)} ${T('st')}<input id="${k}2"></label>
  </div>`).join('');
  [...$('places').querySelectorAll('input,select')].forEach((e,i)=>{if(old[i])e.value=old[i]});
  $('pick0').onchange=$('drop0').onchange=total;
}

function maps(){
  $('maps').innerHTML=legs.map((l,i)=>`<h3>${T(i?'back':'out')}: ${l.dir==='YT'?'Yangon → Taungoo':'Taungoo → Yangon'}, ${l.date} ${l.time}</h3>
    <div class="seats">
      <div class="drv">${T('driver')}</div>
      ${[1,2,3,4].map(s=>`<button class="seat${sel[i].includes(s)?' on':''}" data-l="${i}" data-s="${s}" aria-pressed="${sel[i].includes(s)}">${s}${s===1?' (Front)':''}</button>`).join('')}
    </div>`).join('');
  total();
}

$('maps').onclick=e=>{
  const b=e.target.closest('button'); if(!b)return;
  const a=sel[b.dataset.l], s=+b.dataset.s, i=a.indexOf(s);
  if(i>=0)a.splice(i,1); else{a.push(s); if(a.length>+$('pax').value)a.shift();}
  maps();
};

function reset(){$('step').hidden=true; $('sendBox').hidden=true; sel=[[],[]];}
['route','d1','d2','t1','t2','pax'].forEach(i=>$(i).onchange=reset);
function trip(r){round=r;$('rt').className=r?'on':'';$('ow').className=r?'':'on';$('l2').hidden=$('l3').hidden=!r;reset()}
$('ow').onclick=()=>trip(false); $('rt').onclick=()=>trip(true);

const now=new Date(), today=new Date(now-now.getTimezoneOffset()*6e4).toISOString().slice(0,10);
$('d1').min=$('d2').min=today; $('d1').value=today;

$('search').onclick=()=>{
  const r=$('route').value, d=$('d1').value, d2=$('d2').value; say('','');
  if(!d||d<today||(round&&(!d2||d2<d||(d2===d&&$('t2').value<=$('t1').value))))
    return say('Choose a valid date. The return must be after departure.','ရက်စွဲ မှန်ကန်စွာရွေးပါ။');
  legs=[[r,d,$('t1').value]]; if(round)legs.push([r==='YT'?'TY':'YT',d2,$('t2').value]);
  legs=legs.map(([dir,date,time])=>({dir,date,time}));
  sel=[[],[]]; $('step').hidden=false; places(); maps(); $('step').scrollIntoView({behavior:'smooth'});
};

$('ok').onclick=()=>{
  const n=+$('pax').value, v=i=>$(i).value.trim(), phone=v('phone').replace(/[\s-]/g,'');
  const Q=quote(legs.map((l,i)=>({dir:l.dir,seats:sel[i]})), $('pick0').value, $('drop0').value);
  if(legs.some((l,i)=>sel[i].length!==n)) return say(`Select ${n} seat(s) on each trip.`,'ခရီးစဉ်တိုင်းအတွက် ထိုင်ခုံရွေးပါ။');
  if(['pick0','pick1','pick2','drop0','drop1','drop2','name'].some(i=>!v(i))||!/^(\+?959|09)\d{7,9}$/.test(phone))
    return say('Fill in both addresses, your name and a valid phone number.','လိပ်စာ၊ အမည်နှင့် ဖုန်းနံပါတ် မှန်ကန်စွာဖြည့်ပါ။');
  if(!Q||!Q.ok) return say('Choose serviced townships.','ဝန်ဆောင်မှုရသော မြို့နယ်ရွေးပါ။');

  const id='JGL-'+Date.now().toString(36).toUpperCase();
  const booking={
    id, name:v('name'), phone, pay:v('pay'), txn:v('txn'),
    total:Q.total, base:Q.base, pick:Q.pick, drop:Q.drop,
    legs:legs.map((l,i)=>({dir:l.dir,date:l.date,time:l.time,seats:[...sel[i]]})),
    pickup:[v('pick0'),v('pick1'),v('pick2')],
    dropoff:[v('drop0'),v('drop1'),v('drop2')],
    at:new Date().toISOString()
  };

  // Save locally so user can find it in "My bookings"
  const list=JSON.parse(localStorage.getItem('jgl_orders')||'[]');
  list.unshift(booking);
  localStorage.setItem('jgl_orders', JSON.stringify(list));

  const text=`JGL EV TAXI Booking
Booking ID: ${id}
Name: ${booking.name}
Phone: ${booking.phone}
${booking.legs.map(g=>`${g.dir==='YT'?'Yangon → Taungoo':'Taungoo → Yangon'} | ${g.date} ${g.time} | Seat: ${g.seats.join(', ')}`).join('\n')}
Pickup: ${booking.pickup.join(', ')}
Drop-off: ${booking.dropoff.join(', ')}
Payment: ${booking.pay}${booking.txn?' (Txn: '+booking.txn+')':''}
Total: ${mmk(booking.total)}`;

  $('bkText').textContent=text;
  $('msgrBtn').href=MESSENGER_URL;
  $('smsBtn').href=`sms:${SHOP_PHONE}?body=${encodeURIComponent(text)}`;
  $('sendBox').hidden=false;
  $('sendBox').scrollIntoView({behavior:'smooth'});
  say('Booking created! Copy or send it via Messenger/SMS/Call to confirm.','ဘိုကင်အချက်အလက် ရပါပြီ။ အတည်ပြုရန် Copy ကူးပြီး Messenger / SMS / ဖုန်းဖြင့် ပေးပို့ပါ။');
  $('q').value=id;
  find();
};

$('copyBtn').onclick=async()=>{
  try{
    await navigator.clipboard.writeText($('bkText').textContent);
    $('copyBtn').textContent=my?'Copy ကူးပြီးပါပြီ ✓':'Copied ✓';
    setTimeout(()=>$('copyBtn').textContent=T('copy'),2000);
  }catch(e){
    say('Please select and copy the text manually.','စာသားကို ကိုယ်တိုင် Copy ကူးပေးပါ။');
  }
};

function find(){
  const r=$('res'), q=$('q').value.trim().toUpperCase();
  const list=JSON.parse(localStorage.getItem('jgl_orders')||'[]').filter(b=>!q||b.id===q||b.phone.includes(q));
  r.replaceChildren(...(list.length?list:[null]).map(b=>{
    const d=document.createElement('div'); d.className='bk';
    d.textContent=b?`${b.id}\n${b.legs.map(g=>`${g.dir==='YT'?'Yangon → Taungoo':'Taungoo → Yangon'}, ${g.date} ${g.time}, seat ${g.seats.join(', ')}`).join('\n')}\n${b.name}, ${b.phone}, ${b.pay}, ${mmk(b.total)}`:(my?'ဘိုကင်မတွေ့ပါ။':'No booking found.');
    return d;
  }));
}
$('find').onclick=find;
find();

$('lang').onclick=()=>{
  my=!my; document.documentElement.lang=my?'my':'en';
  $('lang').textContent=my?'English':'မြန်မာ';
  document.querySelectorAll('[data-t]').forEach(e=>e.textContent=T(e.dataset.t));
  say('','');
  if(!$('step').hidden){places();maps();}
};
</script>
</body>
</html>
