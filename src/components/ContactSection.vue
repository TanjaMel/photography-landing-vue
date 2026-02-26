<script setup>
import { ref } from "vue";
import contactImg from "../assets/profile.jpg";
import logoMark from "../assets/logo.png";
import emailjs from "@emailjs/browser";


const name = ref("");
const fromEmail = ref("");
const message = ref("");
const status = ref("idle");

async function onSubmit() {
  status.value = "sending";
  try {
    await emailjs.send(
      import.meta.env.VITE_EMAILJS_SERVICE_ID,
      import.meta.env.VITE_EMAILJS_TEMPLATE_ID,
      {
        name: name.value,
        email: fromEmail.value,
        message: message.value,
      },
      import.meta.env.VITE_EMAILJS_PUBLIC_KEY
    );

    status.value = "success";
    name.value = "";
    fromEmail.value = "";
    message.value = "";
  } catch (err) {
    console.error(err);
    status.value = "error";
  }
}

</script>

<template>
  <section id="yhteystiedot" class="contact">
    <div class="wrap">
      <div class="head">
        <h2 class="h2">YHTEYSTIEDOT</h2>
        <div class="line" aria-hidden="true"></div>
      </div>

      <div class="panel">
        <!-- LEFT -->
        <aside class="left">
          <h3 class="title">Ota yhteyttä</h3>

          <div class="mini">
            <div class="avatar">
              <img :src="contactImg" alt="Natalia Sokko" loading="lazy" />
            </div>

            <div class="meta">
              <div class="name">Natalia Sokko</div>
              <div class="role">Tuote- ja ruokavalokuvaus • Vantaa</div>
              <div class="promise">Vastaan yleensä 24h sisällä.</div>
            </div>
          </div>

          <p class="lead">
            Kerro lyhyesti projektista — mitä kuvataan, missä ja milloin. Vastaan nopeasti ja ehdotan
            sopivaa ratkaisua.
          </p>

          <div class="quick">
            <a class="qbtn" href="tel:+358405764712">SOITA</a>
            <a class="qbtn ghost" href="mailto:natalia.sokko@gmail.com">LÄHETÄ SÄHKÖPOSTI</a>
          </div>

          <div class="smallLine" aria-hidden="true"></div>
           
          <div class="brandMark" aria-hidden="true">
            <img :src="logoMark" alt="Logo" />
          </div>
        </aside>

        <!-- RIGHT -->
        <form class="form" @submit.prevent="onSubmit">
          <div class="row">
            <label class="field">
              <span class="label">Nimi</span>
              <input v-model="name" class="input" type="text" placeholder="Nimesi" required />
            </label>

            <label class="field">
              <span class="label">Sähköposti</span>
              <input
                v-model="fromEmail"
                class="input"
                type="email"
                placeholder="example@email.com"
                required
              />
            </label>
          </div>

          <label class="field">
            <span class="label">Viesti</span>
            <textarea
              v-model="message"
              class="input textarea"
              rows="7"
              placeholder="Tuote/ruoka/mainos/fiiliskuvaus • määrä • käyttö (web/some/print) • aikataulu"
              required
            ></textarea>
          </label>

          <button class="submit" type="submit">LÄHETÄ PYYNTÖ</button>

          <div class="hint">
            Lähettämällä pyynnön hyväksyt, että otan yhteyttä antamiisi tietoihin perustuen.
          </div>

        </form>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact{
  padding: 92px 18px;
  background: #ffffff;
  color: #283370;
}

.wrap{
  max-width: 1180px;
  margin: 0 auto;
}

.head{
  display:flex;
  align-items:flex-end;
  gap: 18px;
  margin-bottom: 18px;
}

.h2{
  margin: 0;
  font-size: 22px;
  letter-spacing: .18em;
  text-transform: uppercase;
  white-space: nowrap;
  color: rgba(40,51,112,.92);
}

.line{
  height: 1px;
  flex: 1;
  background: rgba(40,51,112,.16);
  transform: translateY(-2px);
}

/* panel */
.panel{
  display:grid;
  grid-template-columns: 1fr 1.25fr;
  border-radius: 18px;
  border: 1px solid rgba(40,51,112,.10);
  box-shadow: 0 18px 40px rgba(11,15,36,.06);
  overflow:hidden;
  background: #fff;
}

/* left */
.left{
  padding: 26px;
  background: #ffffff;
}

.title{
  margin: 0 0 18px;
  font-size: 26px;
  line-height: 1.2;
  color: rgba(40,51,112,.95);
}

.mini{
  display:flex;
  gap: 14px;
  align-items:center;
  margin-bottom: 14px;
}

.avatar{
  width: 100px;
  height: 100px;
  border-radius: 18px;
  overflow:hidden;
  border: 1px solid rgba(40,51,112,.12);
  background: #f2f4f8;
  flex: 0 0 auto;
}

.avatar img{
  width:100%;
  height:100%;
  object-fit: cover;
  display:block;
}

.name{
  font-weight: 800;
  font-size: 22px;
  color: rgba(40,51,112,.95);
  margin-bottom: 1px;
}

.role{
  font-size: 20px;
  color: rgba(40,51,112,.70);
  letter-spacing: .02em;
  margin-bottom: 2px;
}

.promise{
  font-size: 20px;
  color: rgba(40,51,112,.78);
}

.lead{
  margin: 12px 0 16px;
  font-size: 20px;
  line-height: 1.85;
  color: rgba(40,51,112,.82);
  max-width: 520px;
}

.quick{
  display:flex;
  justify-content: center;
  gap: 12px;
  flex-wrap: wrap;
  margin: 10px 0 18px;
}

.qbtn{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  height: 44px;
  padding: 0 18px;
  border-radius: 999px;
  border: 1px solid #9D8757;
  background: #ffffff;
  color: #283370;
  text-decoration:none;
  font-weight: 500;
  font-size: 18px;
  letter-spacing: .14em;
  text-transform: uppercase;
}

.qbtn:hover{ background: rgba(40,51,112,.10); }

.qbtn.ghost{ background: transparent; }

.smallLine{
  height: 1px;
  background: rgba(40,51,112,.10);
  margin: 6px 0 12px;
}

.note{
  margin: 0;
  font-size: 20px;
  line-height: 1.6;
  color: rgba(40,51,112,.62);
}

/* RIGHT FORM*/
.form{
  padding: 28px;
  background: #ffffff; /* чище, чем серый фон */
  border-left: 1px solid rgba(40,51,112,.10);
  display:grid;
  gap: 18px;
}

.row{
  display:grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
}

.field{
  display:grid;
  gap: 10px;
}


.label{
  font-size: 20px;              
  line-height: 1.2;
  font-weight: 700;
  letter-spacing: 0;           
  text-transform: none;         
  color: rgba(40,51,112,.92);
}

.input{
  width: 100%;
  border-radius: 10px;
  border: 1px solid rgba(40,51,112,.16);
  background: #ffffff;
  color: rgba(40,51,112,.95);

  font-size: 20px;             
  line-height: 1.4;
  padding: 10px 10px;

  outline: none;
  transition: border-color .18s ease, box-shadow .18s ease;
}

.input::placeholder{
  color: rgba(40,51,112,.45);
}

.textarea{
  resize: vertical;
  min-height: 220px;            
  padding-top: 10px;
}
.input:focus{
  border-color: rgba(40,51,112,.40);
  box-shadow: 0 0 0 6px rgba(40,51,112,.10);
}
.submit{
  height: 52px;
  border-radius: 999px;
  border: 1px solid #9D8757;
  background: #ffffff;
  color: #283370;
  font-weight: 500;
  letter-spacing: .14em;
  text-transform: uppercase;
  font-size: 20px;
  cursor:pointer;
  margin-top: 4px;
}

.submit:hover{ background: rgba(40,51,112,.12); }

.hint{
  font-size: 18px;
  line-height: 1.5;
  color: rgba(40,51,112,.60);
}

.fine{
  margin: 0;
  font-size: 20px;
  color: rgba(40,51,112,.55);
  line-height: 1.5;
}

@media (max-width: 980px){
  .panel{ grid-template-columns: 1fr; }
  .form{
    border-left: none;
    border-top: 1px solid rgba(40,51,112,.10);
  }
}
@media (max-width: 640px){
  .row{ grid-template-columns: 1fr; }
  .avatar{ width: 78px; height: 78px; border-radius: 16px; }
}


.brandMark{
  width: 100%;
  max-width: 360px;       
  margin: 0 auto;         
  padding: 18px 16px;
  border-radius: 14px;
  

  display: flex;          
  align-items: center;
  justify-content: center;
}

.brandMark img{
  display: block;         
  max-width: 240px;       
  width: 100%;
  height: auto;
  margin: 0 auto;        
  object-fit: contain;
  opacity: .85;
}


</style>
