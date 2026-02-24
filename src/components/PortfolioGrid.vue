<script setup>
import { computed, ref, watch, onBeforeUnmount } from "vue";
import { descriptions, categoryDesc } from "../data/portfolioDescriptions.js";

const fiilis = import.meta.glob("../assets/portfolio/fiiliskuvat/*.{jpg,jpeg,png,webp}", {
  eager: true,
  import: "default",
});

const mainos = import.meta.glob("../assets/portfolio/mainoskuvat/*.{jpg,jpeg,png,webp}", {
  eager: true,
  import: "default",
});

const outdoor = import.meta.glob("../assets/portfolio/maisemakuvat/*.{jpg,jpeg,png,webp}", {
  eager: true,
  import: "default",
});

const ruoka = import.meta.glob("../assets/portfolio/ruokakuvat/*.{jpg,jpeg,png,webp}", {
  eager: true,
  import: "default",
});


function fileKeyFromPath(path) {
  const file = path.split("/").pop() || "";
  return file.replace(/\.[^/.]+$/, ""); 
}

function toItems(globObj, category) {
  return Object.entries(globObj).map(([path, src]) => {
    const key = fileKeyFromPath(path);
    return {
      id: path,
      key,
      src,
      category,
      desc: descriptions[key] || categoryDesc[category] || "",
    };
  });
}

const allItems = [
  ...toItems(fiilis, "fiiliskuvat"),
  ...toItems(mainos, "mainoskuvat"),
  ...toItems(outdoor, "maisemakuvat"),
  ...toItems(ruoka, "ruokakuvat"),
];

const tabs = [
  { key: "all", label: "ALL" },
  { key: "mainoskuvat", label: "MAINOSKUVAT • TUOTEKUVAT" },
  { key: "fiiliskuvat", label: "FIILISKUVAT" },
  { key: "ruokakuvat", label: "RUOKAKUVAT" },
  { key: "maisemakuvat", label: "OUTDOOR • MAISEMAKUVAT" },
];

const active = ref("all");

const pageSize = 12;
const visibleCount = ref(pageSize);

function setTab(key) {
  active.value = key;
  visibleCount.value = pageSize;
}

function loadMore() {
  visibleCount.value += pageSize;
}

function mixedAll(items) {
  const groups = {
    fiiliskuvat: items.filter((i) => i.category === "fiiliskuvat"),
    mainoskuvat: items.filter((i) => i.category === "mainoskuvat"),
    maisemakuvat: items.filter((i) => i.category === "maisemakuvat"),
    ruokakuvat: items.filter((i) => i.category === "ruokakuvat"),
  };

  const keys = Object.keys(groups);
  const result = [];
  let added = true;

  while (added) {
    added = false;
    for (const k of keys) {
      const next = groups[k].shift();
      if (next) {
        result.push(next);
        added = true;
      }
    }
  }
  return result;
}

const filtered = computed(() => {
  if (active.value === "all") return mixedAll([...allItems]);
  return allItems.filter((i) => i.category === active.value);
});

const visible = computed(() => filtered.value.slice(0, visibleCount.value));
const canLoadMore = computed(() => visibleCount.value < filtered.value.length);


const selected = ref(null);

function openItem(item) {
  selected.value = item;
}

function closeItem() {
  selected.value = null;
}

function onKeydown(e) {
  if (e.key === "Escape") closeItem();
}

watch(
  () => selected.value,
  (v) => {
    document.body.style.overflow = v ? "hidden" : "";
    if (v) window.addEventListener("keydown", onKeydown);
    else window.removeEventListener("keydown", onKeydown);
  }
);

onBeforeUnmount(() => {
  document.body.style.overflow = "";
  window.removeEventListener("keydown", onKeydown);
});
</script>

<template>
  <section id="portfolio" class="portfolio">
    <div class="wrap">
      <h2 class="h2">PORTFOLIO</h2>

      <div class="tabs" role="tablist" aria-label="Portfolio categories">
        <button
          v-for="t in tabs"
          :key="t.key"
          class="tab"
          :class="{ active: active === t.key }"
          type="button"
          @click="setTab(t.key)"
        >
          {{ t.label }}
        </button>
      </div>

      <div class="grid" aria-label="Portfolio grid">
        <figure
          v-for="item in visible"
          :key="item.id"
          class="tile"
          role="button"
          tabindex="0"
          @click="openItem(item)"
          @keydown.enter.prevent="openItem(item)"
          @keydown.space.prevent="openItem(item)"
        >
          <img class="img" :src="item.src" :alt="`${item.category} photo`" loading="lazy" />
        </figure>
      </div>

      <div class="actions">
        <button v-if="canLoadMore" class="btn btn--pill" type="button" @click="loadMore">
          NÄYTÄ LISÄÄ
        </button>
        <p v-else class="hint">Kaikki kuvat näkyvissä.</p>
      </div>
    </div>


    <div v-if="selected" class="lb" role="dialog" aria-modal="true" @click.self="closeItem">
      <div class="lbCard">
        <button class="lbClose" type="button" aria-label="Sulje" @click="closeItem">×</button>

        <img class="lbImg" :src="selected.src" :alt="`${selected.category} photo`" />

        <div class="lbMeta">
          <div class="lbCat">{{ selected.category }}</div>
          <p v-if="selected.desc" class="lbDesc">{{ selected.desc }}</p>
          <p v-else class="lbDesc muted">
            (Lisää kuvaus tähän — teen tästä myös valmiin listan, jos haluat.)
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.portfolio{
  padding: 84px 18px;
  background: #ffffff;
  color: #0b0f24;
}
.wrap{
  max-width: 1180px;
  margin: 0 auto;
}
.h2{
  margin: 0 0 14px;
  font-size: 22px;
  letter-spacing: .18em;
  text-transform: uppercase;
  color: #0b0f24;
}

/* tabs */
.tabs{
  display:flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 35px;
  padding: 16px 0 18px;
  border-top: 1px solid rgba(11,15,36,.18);
  border-bottom: 1px solid rgba(11,15,36,.12);
  margin-bottom: 18px;
}
.tab{
  background: transparent;
  border: 0;
  padding: 6px 2px;
  color: rgba(11,15,36,.72);
  letter-spacing: .12em;
  text-transform: uppercase;
  font-size: 20px;
  cursor: pointer;
  position: relative;
}
.tab.active{ color: rgba(11,15,36,.95); }
.tab.active::after{
  content:"";
  position:absolute;
  left: 0;
  right: 0;
  bottom: -10px;
  height: 2px;
  background: #9D8757;
}

/* masonry-like via columns */
.grid{
  column-count: 3;
  column-gap: 14px;
}
.tile{
  break-inside: avoid;
  margin: 0 0 14px;
  border-radius: 10px;
  overflow: hidden;
  background: #f5f6f8;
  border: 1px solid rgba(11,15,36,.10);
  cursor: pointer;
}
.tile:focus-visible{
  outline: none;
  box-shadow: 0 0 0 6px rgba(157,135,87,.18);
}
.img{
  width: 100%;
  height: auto;
  display: block;
  transform: scale(1.001);
}

/* actions */
.actions{
  display:flex;
  justify-content:center;
  padding-top: 22px;
}
.hint{
  color: rgba(11,15,36,.55);
  margin: 10px 0 0;
  font-size: 14px;
}

/* LIGHTBOX */
.lb{
  position: fixed;
  inset: 0;
  z-index: 100;
  background: rgba(0,0,0,.55);
  display:flex;
  align-items:center;
  justify-content:center;
  padding: 18px;
}
.lbCard{
  width: min(980px, 96vw);
  max-height: 92vh;
  background: #ffffff;
  border-radius: 18px;
  overflow: hidden;
  border: 1px solid rgba(0,0,0,.10);
  box-shadow: 0 24px 60px rgba(0,0,0,.28);
  position: relative;
  display:flex;
  flex-direction: column;
}
.lbClose{
  position:absolute;
  top: 10px;
  right: 10px;
  width: 44px;
  height: 44px;
  border-radius: 999px;
  border: 1px solid rgba(11,15,36,.12);
  background: rgba(11,15,36,.04);
  cursor:pointer;
  font-size: 26px;
  line-height: 1;
  color: rgba(11,15,36,.80);
}
.lbImg{
  width: 100%;
  height: auto;
  max-height: 68vh;
  object-fit: contain;
  background: #0b0f24;
}
.lbMeta{
  padding: 16px 18px 18px;
}
.lbCat{
  font-size: 14px;
  letter-spacing: .16em;
  text-transform: uppercase;
  color: rgba(40,51,112,.75);
  margin-bottom: 8px;
}
.lbDesc{
  margin: 0;
  font-size: 18px;
  line-height: 1.7;
  color: rgba(40,51,112,.92);
}
.lbDesc.muted{
  color: rgba(40,51,112,.55);
}

/* responsive */
@media (max-width: 980px){
  .grid{ column-count: 2; }
}
@media (max-width: 640px){
  .grid{ column-count: 1; }
  .lbDesc{ font-size: 16px; }
}
</style>