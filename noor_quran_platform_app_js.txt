const API = "https://api.alquran.cloud/v1";
const state = {
  surahs: [], currentSurah: 1, currentVerses: [], memorySurah: 1, memoryAyah: 0,
  hidden: false, saved: readStore("noor_saved", []), read: readStore("noor_read", []),
  reviews: Number(localStorage.getItem("noor_reviews") || 0)
};
const $ = id => document.getElementById(id);
function readStore(key, fallback){ try{return JSON.parse(localStorage.getItem(key)) || fallback}catch{return fallback} }
function saveStore(key, value){ localStorage.setItem(key, JSON.stringify(value)); }
function escapeHTML(s=""){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));}
function showToast(message){const t=$("toast");t.textContent=message;t.classList.add("show");clearTimeout(showToast.timer);showToast.timer=setTimeout(()=>t.classList.remove("show"),2300);}
function setStatus(id,msg){$(id).textContent=msg;}
function verseKey(v){return `${v.surah.number}:${v.numberInSurah}`;}
function isSaved(v){return state.saved.some(x=>x.key===verseKey(v));}
function updateStats(){
  $("savedCount").textContent=state.saved.length;$("readCount").textContent=state.read.length;$("reviewCount").textContent=state.reviews;
  const total=Math.min(100,Math.round((state.read.length/6236)*100));$("progressBar").style.width=total+"%";
}
function markRead(v){const key=verseKey(v);if(!state.read.includes(key)){state.read.push(key);saveStore("noor_read",state.read);updateStats();}}
function renderVerse(v, translation, showTranslation=true){
  const key=verseKey(v), saved=isSaved(v);
  return `<article class="verse-card">
    <div class="verse-meta"><span class="verse-number">AYAH ${v.numberInSurah}</span>
      <div class="verse-tools">
        <button class="small-action ${saved?"saved":""}" data-save="${key}" title="Ajouter aux favoris" aria-label="Favori">${saved?"♥":"♡"}</button>
        <button class="small-action" data-audio="${v.number}" title="Écouter" aria-label="Écouter">▶</button>
      </div>
    </div>
    <p class="verse-arabic" dir="rtl">${escapeHTML(v.text)}</p>
    ${showTranslation?`<p class="verse-translation">${escapeHTML(translation||"Traduction non disponible.")}</p>`:""}
    <div class="verse-ref">${escapeHTML(v.surah?.englishName||"Coran")} · ${v.surah?.number||""}:${v.numberInSurah}</div>
  </article>`;
}
async function getJSON(url){const res=await fetch(url);if(!res.ok)throw new Error("La réponse du service n'est pas disponible.");const json=await res.json();if(json.code!==200)throw new Error(json.status||"Erreur API");return json.data;}
async function init(){
  try{
    state.surahs=await getJSON(`${API}/surah`);
    fillSurahSelects();
    setStatus("readerStatus","Choisissez une sourate pour commencer.");
    setStatus("savedStatus",state.saved.length?"Vos ayat sauvegardées.":"Vous n’avez pas encore de favoris. Ajoutez une ayah avec le cœur.");
  }catch(e){setStatus("readerStatus","Impossible de charger la liste des sourates. Vérifiez votre connexion puis rechargez la page.");}
  updateStats();
}
function fillSurahSelects(){
  const options=state.surahs.map(s=>`<option value="${s.number}">${s.number}. ${escapeHTML(s.englishName)} — ${escapeHTML(s.name)}</option>`).join("");
  $("surahSelect").innerHTML=options;$("memorySurah").innerHTML=options;
  $("surahSelect").value="1";$("memorySurah").value="1";
}
async function loadSurah(number){
  $("verses").innerHTML="";setStatus("readerStatus","Chargement de la sourate…");$("surahInfo").classList.add("hidden");
  try{
    const edition=$("translationSelect").value;
    const [arabic, translated]=await Promise.all([getJSON(`${API}/surah/${number}`),getJSON(`${API}/surah/${number}/${edition}`)]);
    state.currentSurah=Number(number);state.currentVerses=arabic.ayahs;
    $("surahInfo").innerHTML=`<h2 dir="rtl">${escapeHTML(arabic.name)}</h2><p>${escapeHTML(arabic.englishName)} · ${escapeHTML(arabic.englishNameTranslation)} · ${arabic.numberOfAyahs} ayat</p>`;
    $("surahInfo").classList.remove("hidden");
    $("verses").innerHTML=arabic.ayahs.map((v,i)=>{markRead(v);return renderVerse(v,translated.ayahs[i]?.text)}).join("");
    setStatus("readerStatus","");
    $("crumb").textContent=arabic.englishName;
    window.scrollTo({top:0,behavior:"smooth"});
  }catch(e){setStatus("readerStatus","Chargement impossible. Vérifiez votre connexion et réessayez.");}
}
function toggleSave(key){
  const found=state.saved.findIndex(x=>x.key===key);
  if(found>=0){state.saved.splice(found,1);showToast("Retiré des favoris.");}
  else{
    const [sn,an]=key.split(":").map(Number);
    const v=state.currentVerses.find(x=>verseKey(x)===key);
    if(v){state.saved.unshift({key,surah:sn,ayah:an,text:v.text,name:v.surah?.englishName||""});}
    else state.saved.unshift({key,surah:sn,ayah:an,text:"",name:""});
    showToast("Ayah ajoutée aux favoris.");
  }
  saveStore("noor_saved",state.saved);updateStats();refreshVisibleSavedButton(key);
}
function refreshVisibleSavedButton(key){
  document.querySelectorAll(`[data-save="${key}"]`).forEach(b=>{b.classList.toggle("saved",isSaved({surah:{number:Number(key.split(":")[0])},numberInSurah:Number(key.split(":")[1])}));b.textContent=b.classList.contains("saved")?"♥":"♡";});
}
function renderSaved(){
  if(!state.saved.length){$("savedVerses").innerHTML="";setStatus("savedStatus","Votre collection est encore vide. Dans Lire le Coran, appuyez sur ♡ pour sauvegarder une ayah.");return;}
  setStatus("savedStatus",`${state.saved.length} ayah${state.saved.length>1?"s":""} sauvegardée${state.saved.length>1?"s":""}`);
  $("savedVerses").innerHTML=state.saved.map(v=>`<article class="verse-card"><div class="verse-meta"><span class="verse-number">AYAH ${v.ayah} · SOURATE ${v.surah}</span><div class="verse-tools"><button class="small-action saved" data-save="${v.key}" title="Retirer des favoris">♥</button><button class="small-action" data-open="${v.surah}" title="Ouvrir la sourate">↗</button></div></div><p class="verse-arabic" dir="rtl">${escapeHTML(v.text||"Ouvrez la sourate pour afficher le texte.")}</p><div class="verse-ref">${escapeHTML(v.name)} · ${v.key}</div></article>`).join("");
}
async function loadMemory(number, ayah=0){
  setStatus("memoryPosition","Chargement…");
  try{
    const data=await getJSON(`${API}/surah/${number}`);
    state.memorySurah=Number(number);state.memoryAyah=Math.max(0,Math.min(ayah,data.ayahs.length-1));
    const v=data.ayahs[state.memoryAyah];state.memoryVerse=v;
    $("memoryPosition").textContent=`Ayah ${v.numberInSurah} / ${data.numberOfAyahs}`;
    $("memoryVerse").textContent=v.text;$("memoryVerse").classList.toggle("is-hidden",state.hidden);
    $("memoryTranslation").textContent="";
    const tr=await getJSON(`${API}/ayah/${v.number}/fr.hamidullah`);
    $("memoryTranslation").textContent=tr.text;
    $("hideReveal").textContent=state.hidden?"Révéler le verset":"Masquer le verset";
    setStatus("memoryPosition",`Ayah ${v.numberInSurah} / ${data.numberOfAyahs}`);
  }catch(e){setStatus("memoryPosition","Impossible de charger le verset.");}
}
async function searchQuran(){
  const q=$("searchInput").value.trim();if(!q){setStatus("searchStatus","Entrez un mot en arabe ou en français.");return;}
  $("searchResults").innerHTML="";setStatus("searchStatus","Recherche en cours…");
  try{
    const data=await getJSON(`${API}/search/${encodeURIComponent(q)}/all/fr.hamidullah`);
    if(!data.matches?.length){setStatus("searchStatus","Aucun résultat. Essayez un autre mot.");return;}
    setStatus("searchStatus",`${data.count} résultat(s) trouvé(s).`);
    $("searchResults").innerHTML=data.matches.slice(0,30).map(v=>renderVerse({text:v.text,number:v.number,surah:v.surah,numberInSurah:v.numberInSurah},v.text,false)).join("");
  }catch(e){setStatus("searchStatus","La recherche n’a pas abouti. Essayez à nouveau.");}
}
function switchView(name){
  document.querySelectorAll(".view").forEach(v=>v.classList.remove("active-view"));
  $(`view-${name}`).classList.add("active-view");
  document.querySelectorAll(".nav-item").forEach(b=>b.classList.toggle("active",b.dataset.view===name));
  const labels={home:"Accueil",read:"Lire le Coran",memorize:"Mémorisation",search:"Explorer les ayat",saved:"Mes favoris"};
  $("crumb").textContent=labels[name]||"Accueil";
  if(name==="saved")renderSaved();
  if(name==="memorize"&&!state.memoryVerse)loadMemory(1,0);
  window.scrollTo({top:0,behavior:"smooth"});
}
document.addEventListener("click",async e=>{
  const nav=e.target.closest("[data-view]");if(nav){switchView(nav.dataset.view);return;}
  const save=e.target.closest("[data-save]");if(save){toggleSave(save.dataset.save);if($("view-saved").classList.contains("active-view"))renderSaved();return;}
  const audio=e.target.closest("[data-audio]");if(audio){try{const d=await getJSON(`${API}/ayah/${audio.dataset.audio}/ar.alafasy`);const a=new Audio(d.audio);a.play();}catch{showToast("Audio indisponible pour le moment.");}return;}
  const open=e.target.closest("[data-open]");if(open){switchView("read");$("surahSelect").value=open.dataset.open;loadSurah(open.dataset.open);}
});
document.querySelectorAll(".nav-item").forEach(b=>b.addEventListener("click",()=>switchView(b.dataset.view)));
$("loadSurah").addEventListener("click",()=>loadSurah($("surahSelect").value));
$("surahSelect").addEventListener("change",e=>{state.currentSurah=Number(e.target.value);});
$("hideReveal").addEventListener("click",()=>{state.hidden=!state.hidden;$("memoryVerse").classList.toggle("is-hidden",state.hidden);$("hideReveal").textContent=state.hidden?"Révéler le verset":"Masquer le verset";if(!state.hidden){state.reviews++;localStorage.setItem("noor_reviews",state.reviews);updateStats();$("reviewTotal").textContent=state.reviews;showToast("Révision enregistrée.");}});
$("nextMemory").addEventListener("click",()=>{state.hidden=false;loadMemory(state.memorySurah,state.memoryAyah+1);});
$("memorySurah").addEventListener("change",e=>{state.hidden=false;loadMemory(Number(e.target.value),0);});
$("searchBtn").addEventListener("click",searchQuran);
$("searchInput").addEventListener("keydown",e=>{if(e.key==="Enter")searchQuran();});
$("themeBtn").addEventListener("click",()=>{document.body.classList.toggle("light-mode");showToast("Thème ajusté.");});
$("openDaily").addEventListener("click",()=>{switchView("read");$("surahSelect").value="94";loadSurah(94);});
init();
