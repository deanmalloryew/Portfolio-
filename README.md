# Portfolio-
r{font-
document.querySelectorAll('.poster,h2,.meta,article p,#about p,#contact p,.social').forEach(el=>observer.observe(el));
const heading=$('h1'),nameText=heading.textContent;
if(!still){
 const start=performance.now();
 function decode(now){
  const i=(now-start)/67;
  heading.textContent=[...nameText].map((ch,j)=>ch===' '||j<i?ch:'01+*%#'[Math.floor(Math.random()*6)]).join('');
  if(i<nameText.length&&!still)requestAnimationFrame(decode);else heading.textContent=nameText
 }
 requestAnimationFrame(decode)
}
</script>
</body></html>
