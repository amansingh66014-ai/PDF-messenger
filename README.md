kk# PDF-messenger!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>PDF.messenger</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#f3f5fb;color:#172033;font-family:system-ui,-apple-system,"Noto Sans Devanagari",sans-serif}
header{background:linear-gradient(120deg,#4436d8,#7657f4);color:#fff;padding:24px 18px 30px;border-radius:0 0 26px 26px}
.top{max-width:850px;margin:auto;display:flex;align-items:center;justify-content:space-between}.brand{font-size:22px;font-weight:850}.brand span{color:#ffe58c}.tag{font-size:12px;background:#ffffff25;border:1px solid #ffffff55;padding:6px 10px;border-radius:20px}
h1{max-width:850px;margin:25px auto 5px;font-size:28px}header p{max-width:850px;margin:0 auto;color:#e6e3ff}
main{max-width:850px;margin:20px auto;padding:0 16px}.upload{background:white;border:2px dashed #b8b5ef;border-radius:18px;padding:22px;text-align:center;box-shadow:0 8px 24px #24205a0b}.upload .symbol{font-size:35px}.upload h2{font-size:18px;margin:5px}.upload p{color:#68738a;font-size:13px;margin:5px 0 15px}.btn{display:inline-block;border:0;border-radius:11px;background:#5142dc;color:white;font-weight:700;padding:11px 17px;cursor:pointer;font:inherit}.btn.alt{background:#edeaff;color:#4235bd}.file{font-size:13px;color:#4d5870;margin-top:12px;overflow-wrap:anywhere}
.heading{display:flex;align-items:end;justify-content:space-between;margin:24px 2px 12px}.heading h2{font-size:19px;margin:0}.heading small{color:#778197}
.grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px}.tool{background:white;border:1px solid #e7e9f2;border-radius:16px;padding:16px;text-align:left;cursor:pointer;min-height:112px;box-shadow:0 5px 18px #20264a08}.tool:active{transform:scale(.98)}.ico{width:39px;height:39px;display:grid;place-items:center;border-radius:12px;background:#efedff;font-size:21px;margin-bottom:9px}.tool b{display:block}.tool small{color:#788197}.status{font-size:11px;color:#8b64c9;background:#f4efff;padding:3px 7px;border-radius:8px;float:right}

.extra{background:#fff;border:1px solid #e7e9f2;border-radius:16px;padding:16px;margin-top:14px}
.extra h3{margin:0 0 5px;font-size:17px}.extra p{margin:0 0 12px;color:#788197;font-size:13px}
.loc-result{font-size:13px;color:#4d5870;margin-top:10px;overflow-wrap:anywhere}
.calendar-row{display:grid;grid-template-columns:1fr 1fr;gap:9px;margin:10px 0}
input[type=date],input[type=time]{width:100%;padding:11px;border:1px solid #dfe2ee;border-radius:10px;font:inherit;color:#172033;background:#fff}
@media(max-width:420px){.calendar-row{grid-template-columns:1fr}}

.info{margin-top:17px;background:#fff8e8;border:1px solid #f4dfaa;padding:13px 15px;border-radius:13px;color:#695326;font-size:13px}
footer{text-align:center;color:#8991a3;font-size:12px;padding:25px}
@media(min-width:620px){.grid{grid-template-columns:repeat(3,1fr)}}
</style></head>
<body>
<header><div class="top"><div class="brand">📄 PDF<span>.messenger</span></div><div class="tag">आपका PDF साथी</div></div>
<h1>PDF के काम, अब आसान</h1><p>PDF खोलें, चुनें और अपने दस्तावेज़ व्यवस्थित करें।</p></header>
<main>
<section class="upload"><div class="symbol">📂</div><h2>अपनी PDF फ़ाइल चुनें</h2><p>अपने फोन या कंप्यूटर से PDF चुनकर पढ़ें।</p>
<label class="btn" for="picker">PDF चुनें</label><input id="picker" type="file" accept="application/pdf,.pdf" hidden>
<div class="file" id="filename">अभी कोई फ़ाइल नहीं चुनी गई</div>
</section>
<div class="heading"><h2>PDF टूल्स</h2><small>टूल चुनें</small></div>
<section class="grid">
<button class="tool" id="open"><div class="ico">📖</div><b>PDF Reader</b><small>PDF फ़ाइल पढ़ें</small></button>
<button class="tool" id="share"><div class="ico">📤</div><b>Share PDF</b><small>फ़ाइल शेयर करें</small></button>
<button class="tool" data-soon><span class="status">जल्द आ रहा है</span><div class="ico">🖼️</div><b>Image to PDF</b><small>फोटो से PDF बनाएँ</small></button>
<button class="tool" data-soon><span class="status">जल्द आ रहा है</span><div class="ico">🔗</div><b>Merge PDF</b><small>PDF फ़ाइलें जोड़ें</small></button>
<button class="tool" data-soon><span class="status">जल्द आ रहा है</span><div class="ico">✂️</div><b>Split PDF</b><small>PDF के पेज अलग करें</small></button>
<button class="tool" data-soon><span class="status">जल्द आ रहा है</span><div class="ico">🗜️</div><b>Compress PDF</b><small>PDF का आकार घटाएँ</small></button>
</section>

<section class="extra" aria-labelledby="locatorTitle">
<h3 id="locatorTitle">📍 लोकेटर — मेरी लोकेशन</h3>
<p>आपकी अनुमति मिलने पर यह आपके डिवाइस की वर्तमान लोकेशन दिखाएगा।</p>
<button class="btn" id="locate">मेरी लोकेशन खोजें</button>
<div class="loc-result" id="locationResult" aria-live="polite">लोकेशन अभी साझा नहीं की गई है।</div>
</section>
<section class="extra" aria-labelledby="calendarTitle">
<h3 id="calendarTitle">🗓️ कैलेंडर रिमाइंडर</h3>
<p>PDF पढ़ने या जमा करने के लिए तारीख और समय चुनें।</p>
<div class="calendar-row"><input type="date" id="reminderDate" aria-label="तारीख चुनें"><input type="time" id="reminderTime" aria-label="समय चुनें"></div>
<button class="btn" id="addCalendar">कैलेंडर में जोड़ें</button>
<p class="loc-result" id="calendarResult" aria-live="polite">रिमाइंडर बनाने के लिए तारीख और समय चुनें।</p>
</section>

<div class="info" id="message">सुझाव: पहले PDF चुनें, फिर “PDF Reader” या “Share PDF” इस्तेमाल करें। बाकी टूल्स इस शुरुआती संस्करण में अभी उपलब्ध नहीं हैं।</div>
</main><footer>© PDF.messenger · दस्तावेज़ आपके डिवाइस पर ही चुने जाते हैं।</footer>
<script>
let file=null;const picker=document.getElementById('picker'),name=document.getElementById('filename'),msg=document.getElementById('message');
picker.addEventListener('change',()=>{file=picker.files[0]||null;name.textContent=file?file.name+' ('+(file.size/1024/1024).toFixed(2)+' MB)':'अभी कोई फ़ाइल नहीं चुनी गई';msg.textContent=file?'फ़ाइल चुनी गई। अब PDF Reader या Share PDF चुनें।':'कोई फ़ाइल नहीं चुनी गई।'});
document.getElementById('open').onclick=()=>{if(!file){msg.textContent='पहले PDF फ़ाइल चुनें।';return}const url=URL.createObjectURL(file);window.open(url,'_blank');msg.textContent='PDF आपके ब्राउज़र में खोली गई।'};
document.getElementById('share').onclick=async()=>{if(!file){msg.textContent='पहले PDF फ़ाइल चुनें।';return}try{if(navigator.share&&navigator.canShare&&navigator.canShare({files:[file]})){await navigator.share({files:[file],title:file.name});msg.textContent='शेयर मेन्यू खोला गया।'}else{const a=document.createElement('a');a.href=URL.createObjectURL(file);a.download=file.name;a.click();msg.textContent='इस डिवाइस पर सीधा शेयर उपलब्ध नहीं; फ़ाइल डाउनलोड की गई।'}}catch(e){msg.textContent='शेयर रद्द हुआ या उपलब्ध नहीं है।'}};
document.querySelectorAll('[data-soon]').forEach(b=>b.onclick=()=>msg.textContent='यह सुविधा अगले संस्करण में जोड़ी जाएगी।');

document.getElementById('locate').addEventListener('click',()=>{
 const out=document.getElementById('locationResult');
 if(!navigator.geolocation){out.textContent='इस ब्राउज़र में लोकेशन सुविधा उपलब्ध नहीं है।';return}
 out.textContent='लोकेशन की अनुमति माँगी जा रही है…';
 navigator.geolocation.getCurrentPosition(pos=>{
  const lat=pos.coords.latitude,lon=pos.coords.longitude;
  out.innerHTML='लोकेशन मिली: '+lat.toFixed(5)+', '+lon.toFixed(5)+'<br><a target="_blank" rel="noopener" href="https://www.google.com/maps?q='+lat+','+lon+'">Google Maps में खोलें ↗</a>';
 },err=>{
  out.textContent=err.code===1?'लोकेशन की अनुमति नहीं मिली। ब्राउज़र सेटिंग में अनुमति दें।':'लोकेशन नहीं मिल सकी। GPS/Location चालू करके दोबारा कोशिश करें।';
 },{enableHighAccuracy:true,timeout:12000,maximumAge:60000});
});
document.getElementById('addCalendar').addEventListener('click',()=>{
 const d=document.getElementById('reminderDate').value,t=document.getElementById('reminderTime').value;
 const out=document.getElementById('calendarResult');
 if(!d||!t){out.textContent='कृपया तारीख और समय दोनों चुनें।';return}
 const start=new Date(d+'T'+t);
 if(Number.isNaN(start.getTime())||start.getTime()<Date.now()){out.textContent='कृपया भविष्य की तारीख और समय चुनें।';return}
 const end=new Date(start.getTime()+30*60000);
 const stamp=x=>x.toISOString().replace(/[-:]/g,'').replace(/\.\d{3}Z$/,'Z');
 const esc=s=>s.replace(/\\/g,'\\\\').replace(/,/g,'\\,').replace(/;/g,'\\;').replace(/\n/g,'\\n');
 const title=file?'PDF याद दिलाना: '+file.name:'PDF.messenger रिमाइंडर';
 const ics='BEGIN:VCALENDAR\r\nVERSION:2.0\r\nPRODID:-//PDF.messenger//Reminder//HI\r\nBEGIN:VEVENT\r\nUID:'+Date.now()+'@pdf-messenger\r\nDTSTAMP:'+stamp(new Date())+'\r\nDTSTART:'+stamp(start)+'\r\nDTEND:'+stamp(end)+'\r\nSUMMARY:'+esc(title)+'\r\nDESCRIPTION:PDF.messenger से बनाया गया रिमाइंडर।\r\nEND:VEVENT\r\nEND:VCALENDAR';
 const blob=new Blob([ics],{type:'text/calendar;charset=utf-8'});
 const url=URL.createObjectURL(blob),a=document.createElement('a');
 a.href=url;a.download='pdf-messenger-reminder.ics';a.click();URL.revokeObjectURL(url);
 out.textContent='कैलेंडर फ़ाइल डाउनलोड हुई। इसे अपने Calendar ऐप में खोलकर सेव करें।';
});

</script></body></html>