<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from "vue";

import hero1 from "../assets/hero/hero-01.jpg";
import hero2 from "../assets/hero/hero-02.jpg";
import hero3 from "../assets/hero/hero-03.jpg";
import hero4 from "../assets/hero/hero-04.jpg";
import hero5 from "../assets/hero/hero-05.jpg";
import hero6 from "../assets/hero/hero-06.jpg";
import hero7 from "../assets/hero/hero-07.jpg";
import hero8 from "../assets/hero/hero-08.jpg";

const slides = [
  { src: hero1, alt: "Hero photo 1" },
  { src: hero2, alt: "Hero photo 2" },
  { src: hero3, alt: "Hero photo 3" },
  { src: hero4, alt: "Hero photo 4" },
  { src: hero5, alt: "Hero photo 5" },
  { src: hero6, alt: "Hero photo 6" },
  { src: hero7, alt: "Hero photo 7" },
  { src: hero8, alt: "Hero photo 8" },
];

const index = ref(0);
const isPaused = ref(false);

const current = computed(() => slides[index.value]);

function next() {
  index.value = (index.value + 1) % slides.length;
}
function prev() {
  index.value = (index.value - 1 + slides.length) % slides.length;
}
function goTo(i) {
  index.value = i;
}

let timer;
function start() {
  stop();
  timer = window.setInterval(() => {
    if (!isPaused.value) next();
  }, 4500); // скорость автослайда
}
function stop() {
  if (timer) window.clearInterval(timer);
  timer = null;
}

function onKey(e) {
  if (e.key === "ArrowRight") next();
  if (e.key === "ArrowLeft") prev();
}

onMounted(() => {
  start();
  window.addEventListener("keydown", onKey);
});
onBeforeUnmount(() => {
  stop();
  window.removeEventListener("keydown", onKey);
});
</script>

<template>
  <section
    class="hero"
    aria-label="Featured photos carousel"
    @mouseenter="isPaused = true"
    @mouseleave="isPaused = false"
  >
    <!-- background image -->
    <div class="bg" :style="{ backgroundImage: `url(${current.src})` }" />

    <!-- overlays -->
    <div class="overlay" aria-hidden="true"></div>
    <div class="side-fade left" aria-hidden="true"></div>
    <div class="side-fade right" aria-hidden="true"></div>

    <div class="content">
      <p class="kicker">Natalia Sokko • Vantaa</p>
      <h1 class="title">Tuote- ja ruokavalokuvaus</h1>
      <p class="subtitle">
        Laadukkaat kuvat verkkokauppaan, kampanjoihin ja someen.
      </p>

      <div class="actions">
        <a class="btn" href="#yhteystiedot">Ota yhteyttä</a>
        <a class="btn ghost" href="#portfolio">Katso portfolio</a>
      </div>
    </div>

    <!-- controls -->
    <button class="arrow left" type="button" aria-label="Previous slide" @click="prev">
      ‹
    </button>
    <button class="arrow right" type="button" aria-label="Next slide" @click="next">
      ›
    </button>

    <!-- dots -->
    <div class="dots" role="tablist" aria-label="Slides">
      <button
        v-for="(_, i) in slides"
        :key="i"
        class="dot"
        :class="{ active: i === index }"
        type="button"
        :aria-label="`Go to slide ${i + 1}`"
        :aria-current="i === index ? 'true' : 'false'"
        @click="goTo(i)"
      />
    </div>
  </section>
</template>

<style scoped>
.hero{
  position: relative;
  min-height: 72vh;
  width: 100%;
  overflow: hidden;
  background: #070a1a;
}

/* background image as cover */
.bg{
  position:absolute;
  inset:0;
  background-size: cover;
  background-position: center;
  transform: scale(1.02);
  filter: saturate(1.02);
  transition: opacity .35s ease, transform .8s ease;
}

/* overlay like dark cinematic */
.overlay{
  position:absolute;
  inset:0;
  background: linear-gradient(
    90deg,
    rgba(0,0,0,.65),
    rgba(0,0,0,.35) 45%,
    rgba(0,0,0,.55)
  );
}

/* side fades like in themeforest examples */
.side-fade{
  position:absolute;
  top:0; bottom:0;
  width: 120px;
  pointer-events:none;
}
.side-fade.left{
  left:0;
  background: linear-gradient(90deg, rgba(0,0,0,.75), transparent);
}
.side-fade.right{
  right:0;
  background: linear-gradient(270deg, rgba(0,0,0,.75), transparent);
}

/* content */
.content{
  position: relative;
  max-width: 1180px;
  margin: 0 auto;
  padding: 110px 18px 70px;
  color: rgba(255,255,255,.92);
  text-align: center;
}

.kicker{
  margin: 0 0 14px;
  letter-spacing: .14em;
  text-transform: uppercase;
  font-size: 22px;
  color: rgba(255,255,255,.75);
}

.title{
  margin: 0 0 14px;
  font-size: clamp(38px, 5vw, 74px);
  line-height: 1.02;
  letter-spacing: .02em;
  text-shadow: 0 10px 30px rgba(0,0,0,.45);
}

.subtitle{
  margin: 0 auto 22px;
  max-width: 760px;
  font-size: 22px;
  line-height: 1.6;
  color: rgba(255,255,255,.78);
}

.actions{
  display:flex;
  gap: 12px;
  justify-content:center;
  flex-wrap: wrap;
}

.btn{
  display:inline-flex;
  align-items:center;
  justify-content:center;

  height: 44px;
  padding: 0 16px;
  border-radius: 999px;

  font-weight: 700;
  font-size: 20px;
  letter-spacing: .08em;
  text-transform: uppercase;
  text-decoration:none;


  border: 1px solid rgba(157,135,87,.55);
  background: rgba(157,135,87,.16);
  color: rgba(255,255,255,.95);

  backdrop-filter: blur(8px);
  transition: background .18s ease, border-color .18s ease, transform .18s ease;
}

.btn:hover{
  background: rgba(157,135,87,.24);
  border-color: rgba(157,135,87,.72);
  transform: translateY(-1px);
}


.btn.ghost{
  background: rgba(0,0,0,.18);
  border-color: rgba(157,135,87,.35);
  color: rgba(255,255,255,.92);
}

.btn.ghost:hover{
  background: rgba(0,0,0,.26);
  border-color: rgba(157,135,87,.50);
}


.arrow{
  position:absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 44px;
  height: 44px;
  border-radius: 999px;
  border: 1px solid rgba(255,255,255,.22);
  background: rgba(0,0,0,.25);
  color: rgba(255,255,255,.9);
  font-size: 28px;
  line-height: 1;
  cursor:pointer;
  display:flex;
  align-items:center;
  justify-content:center;
  backdrop-filter: blur(8px);
}
.arrow.left{ left: 18px; }
.arrow.right{ right: 18px; }
.arrow:hover{ background: rgba(0,0,0,.38); }

/* dots */
.dots{
  position:absolute;
  left: 0;
  right: 0;
  bottom: 18px;
  display:flex;
  gap: 10px;
  justify-content:center;
}
.dot{
  width: 5px;
  height: 5px;
  border-radius: 999px;
  border: 1px solid rgba(255,255,255,.35);
  background: rgba(255,255,255,.12);
  cursor:pointer;
}
.dot.active{
  background: rgba(255,255,255,.78);
  border-color: rgba(255,255,255,.78);
}

/* mobile */
@media (max-width: 760px){
  .content{ padding: 92px 18px 72px; }
  .arrow{ display:none; }
}
</style>
