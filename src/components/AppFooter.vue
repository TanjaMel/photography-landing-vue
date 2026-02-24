<template>
  <footer class="site-footer">
    <div class="footer-inner">
      <!-- top line -->
      <div class="footer-top">
        <span>Vantaa</span>
        <span class="sep">•</span>
        <span>kuvaus myös asiakkaan tiloissa</span>
        <span class="sep">•</span>
        <a class="link" href="tel:+358405764712">040 576 47 12</a>
        <span class="sep">•</span>
        <a class="link" href="mailto:natalia.sokko@gmail.com">natalia.sokko@gmail.com</a>
      </div>

      <div class="footer-line" aria-hidden="true"></div>

      <!-- bottom row -->
      <div class="footer-bottom">
        <div class="bottom-left">© 2026 Natalia Sokko</div>
        <div class="bottom-center">Y-tunnus: 3349316-3</div>
        <div class="bottom-right">
          <a class="link" href="/terms">Terms</a>
          <span class="sep">·</span>
          <a class="link" href="/privacy">Privacy</a>
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.site-footer{
  background:#000;
  color: rgba(255,255,255,.85);
  padding: 18px 18px 22px;
}

.footer-inner{
  max-width: 1180px;
  margin: 0 auto;
}

.footer-top{
  display:flex;
  align-items:center;
  justify-content:center;
  flex-wrap: wrap;
  gap: 10px;
  font-size: 16px;
  letter-spacing: .02em;
  opacity: .92;
  text-align:center;
}

.footer-line{
  margin: 16px auto 14px;
  height: 1px;
  background: rgba(255,255,255,.55);
  max-width: 100%;
}

.footer-bottom{
  display:grid;
  grid-template-columns: 1fr 1fr 1fr;
  align-items:center;
  gap: 12px;
  font-size: 18px;
  letter-spacing: .02em;
}

.bottom-left{ justify-self: start; }
.bottom-center{ justify-self: center; opacity: .95; }
.bottom-right{ justify-self: end; display:flex; align-items:center; gap: 10px; }

.link{
  color: rgba(255,255,255,.9);
  text-decoration:none;
  border-bottom: 1px solid transparent;
  padding-bottom: 2px;
  transition: opacity .15s ease, border-color .15s ease;
}
.link:hover{
  opacity: 1;
  border-color: rgba(255,255,255,.7);
}

.sep{
  color: rgba(255,255,255,.65);
}

/* responsive */
@media (max-width: 820px){
  .footer-bottom{
    grid-template-columns: 1fr;
    text-align:center;
  }
  .bottom-left, .bottom-center, .bottom-right{
    justify-self: center;
  }
  .footer-top{ font-size: 14px; }
  .footer-bottom{ font-size: 16px; }
}
</style>
