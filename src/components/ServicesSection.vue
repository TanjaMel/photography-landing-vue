<script setup>
import { computed, onMounted, ref } from "vue";

import tuoteImg from "../assets/services/tuotekuvat.jpg";
import ruokaImg from "../assets/services/ruokakuvat.jpg";
import mainosImg from "../assets/services/mainoskuvat.jpg";
import fiilisImg from "../assets/services/fiiliskuvat.jpg";
import henkiloImg from "../assets/services/henkilökuvaus.jpg";
import tapahtumaImg from "../assets/services/tapahtumakuvaus.jpg";

const items = [
  {
    title: "Tuotekuvat",
    subtitle: "Verkkokauppaan kuvat, jotka myyvät",
    desc: "Selkeä packshot tai brändiympäristö — auttaa asiakasta valitsemaan ja ostamaan nopeammin.",
    priceLeft: "20 € + ALV / kuva",
   
    img: tuoteImg,
  },
  {
    title: "Ruokakuvat",
    subtitle: "Houkuttelevat annoskuvat ravintoloille ja brändeille",
    desc: "Valo, tekstuuri ja sommittelu edellä — kuvat, jotka herättävät nälän ja lisäävät tilauksia.",
    priceLeft: "300 € + ALV / kuvaus",
    
    img: ruokaImg,
  },
  {
    title: "Mainoskuvat",
    subtitle: "Kampanjat ja markkinointi, joissa on selkeä viesti",
    desc: "Mainos- ja kampanjakuvat, jotka tukevat brändiä ja auttavat erottumaan kilpailijoista.",
    priceLeft: "50 € + ALV / kuva",
    
    img: mainosImg,
  },
  {
    title: "Fiiliskuvat",
    subtitle: "Brändi & some – sisältö, joka näyttää premiumilta",
    desc: "Tunnelmakuvat tuotteelle ja brändille: some, landingit ja kampanjat.",
    priceLeft: "20 € + ALV / kuva",
    
    img: fiilisImg,
  },
  {
    title: "Henkilökuvaus",
    subtitle: "Luottamusta herättävät kuvat ihmisistä",
    desc: "Profiili- ja yrityskuvat, jotka näyttävät luonnollisilta ja ammattimaisilta.",
    priceLeft: "200 € + ALV / tunti",
  
    img: henkiloImg,
  },
  {
    title: "Tapahtumakuvaus",
    subtitle: "Hetket talteen – valmiit kuvat nopeasti käyttöön",
    desc: "Yritystilaisuudet ja tapahtumat — toimitus sovitussa ajassa.",
    priceLeft: "300 € + ALV / kuvaus",
   
    img: tapahtumaImg,
  },
];

const trackRef = ref(null);
const canScroll = ref(false);

const hasTrack = computed(() => !!trackRef.value);

function goContact() {
  const el = document.getElementById("yhteystiedot");
  if (!el) return;
  const headerOffset = 96;
  const y = el.getBoundingClientRect().top + window.scrollY - headerOffset;
  window.scrollTo({ top: y, behavior: "smooth" });
}

function scrollByCards(dir = 1) {
  const track = trackRef.value;
  if (!track) return;
  const firstCard = track.querySelector(".slide");
  const cardWidth = firstCard ? firstCard.getBoundingClientRect().width : 360;
  const gap = 18;
  track.scrollBy({ left: dir * (cardWidth + gap), behavior: "smooth" });
}

onMounted(() => {
  // show arrows only if overflow exists
  const track = trackRef.value;
  if (!track) return;
  const update = () => {
    canScroll.value = track.scrollWidth > track.clientWidth + 2;
  };
  update();
  window.addEventListener("resize", update, { passive: true });
});
</script>

<template>
  <section id="palvelut" class="services">
    <div class="wrap">
      <div class="head">
        <h2 class="h2">PALVELUT</h2>
        <div class="line" aria-hidden="true"></div>
      </div>

      <p class="intro">
        Valitse palvelu — autan suunnittelemaan kuvauksen, joka tukee myyntiä ja brändiä.
      </p>

      <!-- Carousel -->
      <div class="carousel">
        <button
          v-if="canScroll && hasTrack"
          class="nav prev"
          type="button"
          aria-label="Edellinen"
          @click="scrollByCards(-1)"
        >
          ‹
        </button>

        <div ref="trackRef" class="track" aria-label="Palvelut karuselli">
          <article v-for="s in items" :key="s.title" class="slide">
            <div class="media">
              <img class="img" :src="s.img" :alt="s.title" loading="lazy" />
              <div class="shade" aria-hidden="true"></div>

              <div class="priceBar">
                <span class="pLeft">{{ s.priceLeft }}</span>
                <span class="pRight">{{ s.priceRight }}</span>
              </div>
            </div>

            <div class="body">
              <h3 class="title">{{ s.title }}</h3>
              <p class="sub">{{ s.subtitle }}</p>
              <p class="desc">{{ s.desc }}</p>
            </div>
          </article>
        </div>

        <button
          v-if="canScroll && hasTrack"
          class="nav next"
          type="button"
          aria-label="Seuraava"
          @click="scrollByCards(1)"
        >
          ›
        </button>
      </div>

      <!-- White info block -->
      <div class="info">
        <div class="infoGrid">
          <div class="copy">
            <h3 class="infoTitle">Kuvat, jotka tukevat myyntiä</h3>
            <p class="infoText">
              Saat selkeän prosessin: brief → kuvaus → kevyt editointi → toimitus.
              
            </p>

            <div class="bullets">
              <div class="b">• Suunnittelu & kuvakäsikirjoitus</div>
              <div class="b">• Kuvaus studiossa tai asiakkaan tiloissa</div>
              <div class="b">• Editointi ja valmiit kuvat nopeasti käyttöön</div>
            </div>
          </div>

          <div class="ctaBox">
            <div class="ctaTop">
              <div class="ctaKicker">Valmis aloittamaan?</div>
            </div>

            <button class="mainCta" type="button" @click="goContact">
              VARAA KUVAUS
            </button>

            <div class="ctaNote">
              Studio Vantaalla • kuvaus myös asiakkaan tiloissa
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* dark section for carousel */
.services{
  padding: 96px 18px;
  background: #050b22;
  color: rgba(255,255,255,.92);
}

.wrap{
  max-width: 1180px;
  margin: 0 auto;
}

.head{
  display:flex;
  align-items:center;
  gap: 24px;
  margin-bottom: 16px;
}

.h2{
  margin:0 0 14px;
  font-size: 22px;
  letter-spacing: .18em;
  text-transform: uppercase;
  font-weight: var(--fw-700);
  text-transform: uppercase;
  white-space: nowrap;
}

.line{
  height:1px;
  flex:1;
  background: #ffffff38;
}

.intro{
  margin: 0 0 26px;
  max-width: 760px;
  font-size: 20px;
  line-height: 1.8;
  color: rgba(255,255,255,.72);
}

/* carousel */
.carousel{
  position: relative;
}

.track{
  display:flex;
  gap: 18px;
  overflow-x: auto;
  padding: 6px 4px 14px;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  -webkit-overflow-scrolling: touch;
}

.track::-webkit-scrollbar{ height: 10px; }
.track::-webkit-scrollbar-thumb{
  background: rgba(255,255,255,.16);
  border-radius: 999px;
}
.track::-webkit-scrollbar-track{
  background: rgba(255,255,255,.06);
  border-radius: 999px;
}

.slide{
  flex: 0 0 360px;
  scroll-snap-align: start;
  border-radius: 18px;
  overflow:hidden;
  background: #ffffff;
  border: 1px solid rgba(0,0,0,.06);
  box-shadow: 0 8px 24px rgba(0,0,0,.06);
}


@media (max-width: 420px){
  .slide{ flex-basis: 320px; }
}

.media{
  position: relative;
  aspect-ratio: 4 / 3;
  overflow:hidden;
}

.img{
  width:100%;
  height:100%;
  object-fit: cover;
  display:block;
  transform: scale(1.01);
  transition: transform .55s ease;
}

.slide:hover .img{ transform: scale(1.05); }

.shade{
  position:absolute;
  inset:0;
  background: linear-gradient(180deg, rgba(0,0,0,.05) 30%, rgba(0,0,0,.45) 100%);
}


/* price strip inside image */
.priceBar{
  position:absolute;
  left: 14px;
  right: 14px;
  bottom: 14px;
  display:flex;
  justify-content:space-between;
  align-items:baseline;
  padding: 10px 12px;
  border-radius: 14px;
  border: 1px solid rgba(255,255,255,.16);
  background: rgba(0,0,0,.28);
  backdrop-filter: blur(6px);
}

.pLeft{
font-weight: 500;
  font-size: 18px;
  letter-spacing: .08em;
  text-transform: uppercase;
}

.pRight{
  font-size: 20px;
  color: rgba(255,255,255,.70);
}

/* body */
.body{
  padding: 22px;
  color: #283370;
}

.title{
  margin: 0 0 8px;
  font-size: 20px;
  font-weight: 800;
  color: #283370;
}


.sub{
  margin: 0 0 12px;
  font-size: 14px;
  letter-spacing: .08em;
  text-transform: uppercase;
  color: rgba(40,51,112,.65);
}


.desc{
  margin: 0;
  font-size: 20px;
  line-height: 1.8;
  color: rgba(40,51,112,.85);
}

/* nav arrows */
.nav{
  position:absolute;
  top: 46%;
  transform: translateY(-50%);
  width: 44px;
  height: 44px;
  border-radius: 999px;
  border: 1px solid rgba(255,255,255,.18);
  background: rgba(0,0,0,.35);
  color: rgba(255,255,255,.92);
  cursor:pointer;
  display:flex;
  align-items:center;
  justify-content:center;
  font-size: 24px;
  z-index: 2;
}
.nav:hover{ background: rgba(0,0,0,.50); }
.prev{ left: -8px; }
.next{ right: -8px; }

@media (max-width: 980px){
  .prev, .next{ display:none; }
}

/* White info block under carousel */
.info{
  margin-top: 38px;
  background: #ffffff;
  border-radius: 18px;
  border: 1px solid rgba(255,255,255,.10);
  overflow:hidden;
}

.infoGrid{
  display:grid;
  grid-template-columns: 1.5fr 1fr;
  gap: 0;
}

.copy{
  padding: 26px;
  color: #283370; /* requested */
}

.infoTitle{
  margin: 0 0 10px;
  font-size: 20px;
  color: var(--brand-navy);
  letter-spacing: .01em;
}

.infoText{
  margin: 0 0 14px;
  font-size: 20px;
  line-height: 1.9;
  color: rgba(40,51,112,.82);
}

.bullets{
  display:grid;
  gap: 8px;
  font-size: 20px;
  line-height: 1.85;
  color: rgba(40,51,112,.78);
}

/* right CTA box */
.ctaBox{
  padding: 26px;
  border-left: 1px solid rgba(40,51,112,.12);
  display:flex;
  justify-content: center;
  flex-direction: column;

  gap: 16px;
  color: #283370;
}

.ctaKicker{
  justify-content: center;
  font-size: 22px;
  font-weight: 500;
  letter-spacing: .18em;
  text-transform: uppercase;
  color: rgba(40,51,112,.70);
  margin-bottom: 8px;
}

.ctaSmall{
  font-size: 20px;
  line-height: 1.7;
  color: rgba(40,51,112,.82);
}

.mainCta{
  height: 52px;
  border-radius: 999px;
   border: 1px solid #9D8757;
  background: #ffffff;
  color: #283370;
  font-size: 20px;
  font-weight: 500;
  letter-spacing: .14em;
  text-transform: uppercase;
  cursor:pointer;
}
.mainCta:hover{
  background: rgba(40,51,112,.10);
}

.ctaNote{
  
  font-size: 20px;
  color: rgba(40,51,112,.62);
}

@media (max-width: 980px){
  .infoGrid{
    grid-template-columns: 1fr;
  }
  .ctaBox{
    border-left: none;
    border-top: 1px solid rgba(40,51,112,.12);
  }
}
</style>
