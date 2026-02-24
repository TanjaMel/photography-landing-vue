<script setup>
import { onBeforeUnmount, onMounted, ref, watch } from "vue";

const isOpen = ref(false);
const activeId = ref("home");

const leftLinks = [
  { label: "HOME", id: "home" },
  { label: "PORTFOLIO", id: "portfolio" },
];

const rightLinks = [
  { label: "PALVELUT", id: "palvelut" },
  { label: "YHTEYSTIEDOT", id: "yhteystiedot" },
];

// one mobile menu list
const mobileLinks = [...leftLinks, ...rightLinks];

function toggleMenu() {
  isOpen.value = !isOpen.value;
}
function closeMenu() {
  isOpen.value = false;
}

function scrollToId(id) {
  const el = document.getElementById(id);
  if (!el) return;

  const headerOffset = 96;
  const y = el.getBoundingClientRect().top + window.scrollY - headerOffset;
  window.scrollTo({ top: y, behavior: "smooth" });

  activeId.value = id;
  closeMenu();
}

/* lock body scroll when menu open */
watch(isOpen, (v) => {
  document.body.style.overflow = v ? "hidden" : "";
});

function onKeydown(e) {
  if (e.key === "Escape") closeMenu();
}

let observer;
onMounted(() => {
  window.addEventListener("keydown", onKeydown);

  const sections = document.querySelectorAll("section[id]");
  observer = new IntersectionObserver(
    (entries) => {
      const visible = entries
        .filter((e) => e.isIntersecting)
        .sort((a, b) => b.intersectionRatio - a.intersectionRatio)[0];
      if (visible?.target?.id) activeId.value = visible.target.id;
    },
    { threshold: [0.2, 0.35, 0.5], rootMargin: "-20% 0px -65% 0px" }
  );
  sections.forEach((s) => observer.observe(s));
});

onBeforeUnmount(() => {
  observer?.disconnect();
  window.removeEventListener("keydown", onKeydown);
  document.body.style.overflow = "";
});
</script>

<template>
  <header class="site-header">
    <div class="header-inner">
      <!-- LEFT: burger (mobile only) / left nav (desktop only) -->
      <div class="slot left">
        <button class="burger" type="button" aria-label="Avaa valikko" @click="toggleMenu">
          ☰
        </button>

        <nav class="nav nav-left" aria-label="Primary">
          <ul class="nav-list">
            <li v-for="(l, idx) in leftLinks" :key="l.id" class="nav-item">
              <a
                class="nav-link"
                :class="{ active: activeId === l.id }"
                href="#"
                @click.prevent="scrollToId(l.id)"
              >
                {{ l.label }}
              </a>
              <span v-if="idx < leftLinks.length - 1" class="dot" aria-hidden="true">•</span>
            </li>
          </ul>
        </nav>
      </div>

      <!-- CENTER LOGO -->
      <a class="brand" href="#" aria-label="Go to home" @click.prevent="scrollToId('home')">
        <img class="brand-logo" src="../assets/logo.png" alt="Natalia Sokko logo" />
      </a>

      <!-- RIGHT: right nav (desktop) / ghost spacer (mobile) -->
      <div class="slot right">
        <nav class="nav nav-right" aria-label="Secondary">
          <ul class="nav-list nav-list-right">
            <li v-for="(l, idx) in rightLinks" :key="l.id" class="nav-item">
              <a
                class="nav-link"
                :class="{ active: activeId === l.id }"
                href="#"
                @click.prevent="scrollToId(l.id)"
              >
                {{ l.label }}
              </a>
              <span v-if="idx < rightLinks.length - 1" class="dot" aria-hidden="true">•</span>
            </li>
          </ul>
        </nav>

        <!-- keeps logo centered on mobile -->
        <div class="ghost" aria-hidden="true"></div>
      </div>
    </div>

    <!-- bottom lines like in example -->
    <div class="bottom-lines" aria-hidden="true">
      <div class="line left"></div>
      <div class="line right"></div>
    </div>

    <!-- MOBILE MENU -->
    <div v-if="isOpen" class="overlay" @click="closeMenu"></div>
    <nav class="drawer" :class="{ open: isOpen }" aria-label="Mobile menu">
      <div class="drawer-top">
        <div class="drawer-title">MENU</div>
        <button class="drawer-close" type="button" aria-label="Sulje valikko" @click="closeMenu">
          ×
        </button>
      </div>

      <div class="drawer-links">
        <button
          v-for="l in mobileLinks"
          :key="l.id"
          class="drawer-link"
          :class="{ active: activeId === l.id }"
          type="button"
          @click="scrollToId(l.id)"
        >
          {{ l.label }}
        </button>
      </div>
    </nav>
  </header>
</template>

<style scoped>
/* Reset inside component so you never get blue links/bullets */
:deep(a){ color: inherit; text-decoration: none; }
:deep(ul){ list-style: none; margin: 0; padding: 0; }
:deep(li){ margin: 0; padding: 0; }

.site-header{
  position: sticky;
  top: 0;
  z-index: 50;
  background: linear-gradient(180deg, #050A22, #03061A);
  padding: 20px 18px 10px;
  color: rgba(255,255,255,.92);
}

.header-inner{
  max-width: 1180px;
  margin: 0 auto;
  display:grid;
  grid-template-columns: 1fr auto 1fr;
  align-items:center;
  gap: 16px;
}

/* left/right slots */
.slot{
  display:flex;
  align-items:center;
  min-width: 0;
}
.slot.left{ justify-content: flex-start; gap: 14px; }
.slot.right{ justify-content: flex-end; }

.ghost{
  width: 44px;
  height: 44px;
  display:none; /* only on mobile */
}

/* desktop nav */
.nav{
  display:flex;
  align-items:center;
}
.nav-left{ justify-content: flex-start; }
.nav-right{ justify-content: flex-end; }

.nav-list{
  display:flex;
  align-items:center;
  gap: 10px;
}

.nav-item{
  display:flex;
  align-items:center;
  gap: 10px;
}

.nav-link{
  display:inline-block;
  font-size: 22px;
  font-weight: 500;
  letter-spacing: .14em;
  text-transform: uppercase;
  white-space: nowrap;
  padding: 8px 2px;
  opacity: .95;
  position: relative;
  transition: opacity .15s ease, transform .15s ease;
}
.nav-link:hover{
  opacity: 1;
  transform: translateY(-1px);
}

/* active underline */
.nav-link.active::after{
  content:"";
  position:absolute;
  left:0;
  right:0;
  bottom:3px;
  height:1px;
  background: rgba(255,255,255,.75);
  opacity:.8;
}

.dot{
  color: rgba(255,255,255,.65);
  font-size: 12px;
  transform: translateY(-1px);
}

/* brand */
.brand{
  display:flex;
  align-items:center;
  justify-content:center;
  padding: 2px 10px;
}
.brand-logo{
  width: 100px;
  height: 100px;
  object-fit: contain;
  filter: drop-shadow(0 6px 14px rgba(0,0,0,.35));
  border-radius: 2px;
  padding: 6px;
}

/* bottom lines */
.bottom-lines{
  max-width: 1180px;
  margin: 10px auto 0;
  display:grid;
  grid-template-columns: 1fr 1fr;
  gap: 180px;
  padding: 0 4px;
}
.line{ height: 2px; background: #9D8757; }
.line.left{ justify-self: stretch; }
.line.right{ justify-self: stretch; }

/* burger */
.burger{
  display:none; /* desktop hidden */
  width: 44px;
  height: 44px;
  border-radius: 999px;
  border: 1px solid rgba(255,255,255,.18);
  background: rgba(0,0,0,.22);
  backdrop-filter: blur(8px);
  color: rgba(255,255,255,.92);
  cursor:pointer;
  align-items:center;
  justify-content:center;
  font-size: 22px;
  line-height: 1;
}
.burger:hover{ background: rgba(0,0,0,.30); }
.burger:focus-visible{
  outline:none;
  box-shadow: 0 0 0 6px rgba(157,135,87,.22);
}

/* ===== MOBILE: only burger + logo ===== */
@media (max-width: 980px){
  .nav{ display:none; }
  .burger{ display:inline-flex; }
  .ghost{ display:block; } /* keeps logo centered */
  .bottom-lines{ gap: 90px; }
}

/* tighter small screens */
@media (max-width: 760px){
  .bottom-lines{ gap: 60px; }
}

/* ===== Mobile drawer ===== */
.overlay{
  position: fixed;
  inset: 0;
  z-index: 60;
  background: rgba(0,0,0,.45);
}

.drawer{
  position: fixed;
  top: 0;
  left: 0;
  height: 100vh;
  width: 320px;
  max-width: 86vw;
  z-index: 70;

  background: rgba(3,6,26,.96);
  border-right: 1px solid rgba(255,255,255,.12);
  backdrop-filter: blur(10px);

  transform: translateX(-102%);
  transition: transform .22s ease;
  padding: 16px;
  display:flex;
  flex-direction: column;
  gap: 14px;
}

.drawer.open{ transform: translateX(0); }

.drawer-top{
  display:flex;
  align-items:center;
  justify-content: space-between;
  padding-bottom: 10px;
  border-bottom: 1px solid rgba(255,255,255,.12);
}

.drawer-title{
  font-size: 12px;
  font-weight: 900;
  letter-spacing: .18em;
  text-transform: uppercase;
  color: rgba(255,255,255,.92);
}

.drawer-close{
  width: 40px;
  height: 40px;
  border-radius: 999px;
  border: 1px solid rgba(255,255,255,.18);
  background: rgba(255,255,255,.06);
  color: rgba(255,255,255,.92);
  cursor:pointer;
  font-size: 22px;
  line-height: 1;
}

.drawer-links{
  display:grid;
  gap: 10px;
  padding-top: 6px;
}

.drawer-link{
  width: 100%;
  text-align: left;
  padding: 14px 14px;
  border-radius: 14px;
  border: 1px solid rgba(255,255,255,.10);
  background: rgba(255,255,255,.04);
  color: rgba(255,255,255,.92);
  cursor:pointer;

  font-size: 16px;
  font-weight: 700;
  letter-spacing: .06em;
  text-transform: uppercase;
}

.drawer-link:hover{ background: rgba(255,255,255,.08); }

.drawer-link.active{
  border-color: rgba(157,135,87,.45);
  background: rgba(157,135,87,.10);
}
</style>