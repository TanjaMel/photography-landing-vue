<script setup>
import AppHeader from "./components/AppHeader.vue";
import HeroCarousel from "./components/HeroCarousel.vue";
import AppFooter from "./components/AppFooter.vue";
import PortfolioGrid from "./components/PortfolioGrid.vue";
import ServicesSection from "./components/ServicesSection.vue";

import ContactSection from "./components/ContactSection.vue";
</script>

<template>
  <AppHeader />
    <HeroCarousel />
    <PortfolioGrid />
    <ServicesSection />

    <ContactSection />


  <AppFooter />
</template>

<style scoped>
.page{
  background: var(--bg);
}
.section{
  padding: 84px 18px;
}
.wrap{
  max-width: 1180px;
  margin: 0 auto;
}
.hero{
  padding-top: 72px;
  background: radial-gradient(1200px 520px at 50% 0%, rgba(80,170,255,.18), transparent 60%);
}
.kicker{
  color: rgba(255,255,255,.7);
  letter-spacing: .12em;
  text-transform: uppercase;
  font-size: 12px;
  margin: 0 0 14px;
}
.h1{
  font-size: 54px;
  margin: 0 0 10px;
  letter-spacing: .02em;
}
.lead{
  max-width: 720px;
  font-size: 18px;
  line-height: 1.6;
  color: rgba(255,255,255,.78);
  margin: 0 0 22px;
}
.cta{
  display:flex;
  gap: 12px;
  flex-wrap: wrap;
}
.h2{
  font-size: 34px;
  margin: 0 0 12px;
}
.h3{
  margin: 0 0 8px;
  font-size: 18px;
}
.sub{
  color: rgba(255,255,255,.72);
  margin: 0 0 20px;
  max-width: 800px;
}
.p{
  color: rgba(255,255,255,.75);
  line-height: 1.7;
  margin: 0 0 12px;
}

.grid{
  display:grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
}
.card{
  border: 1px solid rgba(255,255,255,.12);
  background: rgba(255,255,255,.04);
  border-radius: 16px;
  padding: 18px;
  min-height: 120px;
  backdrop-filter: blur(10px);
}
.services{ grid-template-columns: repeat(3, 1fr); }
.why{ grid-template-columns: repeat(3, 1fr); }

.two-col{
  display:grid;
  grid-template-columns: 1.4fr .8fr;
  gap: 16px;
  align-items:start;
}
.photo{
  min-height: 240px;
  display:flex;
  align-items:center;
  justify-content:center;
  color: rgba(255,255,255,.55);
}

.contact-grid{
  display:grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
  align-items:start;
}

.form{ display:grid; gap: 12px; }
.label{ display:grid; gap: 6px; color: rgba(255,255,255,.8); font-size: 13px; letter-spacing: .02em; }
.input{
  width: 100%;
  border-radius: 12px;
  border: 1px solid rgba(255,255,255,.14);
  background: rgba(0,0,0,.22);
  color: rgba(255,255,255,.9);
  padding: 12px 12px;
  outline: none;
}
.input:focus{
  border-color: rgba(80,170,255,.7);
  box-shadow: 0 0 0 3px rgba(80,170,255,.18);
}
.hint{
  margin: 0;
  font-size: 12px;
  color: rgba(255,255,255,.55);
}

.btn{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  height: 44px;
  padding: 0 16px;
  border-radius: 999px;
  border: 1px solid rgba(80,170,255,.65);
  background: rgba(80,170,255,.18);
  color: rgba(255,255,255,.92);
  text-decoration:none;
  letter-spacing: .08em;
  text-transform: uppercase;
  font-size: 12px;
  cursor:pointer;
}
.btn:hover{ background: rgba(80,170,255,.24); }
.btn.ghost{
  border-color: rgba(255,255,255,.18);
  background: rgba(255,255,255,.06);
}

.link{
  color: rgba(255,255,255,.9);
  text-decoration:none;
  border-bottom: 1px solid transparent;
}
.link:hover{ border-color: rgba(255,255,255,.7); }

@media (max-width: 980px){
  .grid{ grid-template-columns: repeat(2, 1fr); }
  .services, .why{ grid-template-columns: 1fr; }
  .two-col{ grid-template-columns: 1fr; }
  .contact-grid{ grid-template-columns: 1fr; }
  .h1{ font-size: 40px; }
}
</style>
