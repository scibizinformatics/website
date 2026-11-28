<template>
  <div class="ventures-page">
    <div class="hero-section text-center mb-5" data-aos="fade-down">
      <h1 class="display-4">
        Our Ventures
      </h1>
      <div class="hero-divider" />
    </div>

    <b-row class="venture-grid">
      <b-col
        sm="12"
        md="6"
        class="venture-col"
        data-aos="fade-up"
        data-aos-duration="800"
        data-aos-offset="120"
      >
        <a class="venture-card" href="https://www.paytaca.com/" target="_blank" rel="noopener">
          <div class="venture-media">
            <img src="~/assets/portfolio/paytaca.jpg" alt="Paytaca Bitcoin Cash wallet app">
          </div>
          <div class="venture-body">
            <h2 class="venture-name">
              Paytaca
            </h2>
            <p class="venture-company">
              Paytaca Inc., Philippines
            </p>
            <p class="venture-desc">
              Paytaca is a decentralized financial ecosystem anchored on a powerful Bitcoin Cash super app, built to let the world experience the security, convenience, and efficiency of a truly modern digital currency system. It combines a non-custodial wallet with tools for merchant payments, peer-to-peer exchange, token utilities, and more—empowering individuals and businesses to transact freely and seamlessly.
            </p>
            <span class="venture-link">Paytaca.com</span>
          </div>
        </a>
      </b-col>

      <b-col
        sm="12"
        md="6"
        class="venture-col"
        data-aos="fade-up"
        data-aos-duration="800"
        data-aos-offset="120"
      >
        <a class="venture-card" href="https://purelypeer.cash/" target="_blank" rel="noopener">
          <div class="venture-media">
            <img src="~/assets/portfolio/purelypeer.jpg" alt="PurelyPeer geolocation quests app">
          </div>
          <div class="venture-body">
            <h2 class="venture-name">
              Purely Peer
            </h2>
            <p class="venture-company">
              Peer Quest Ventures Ltd., Hong Kong
            </p>
            <p class="venture-desc">
              PurelyPeer combines geolocation gaming with digital finance. At its core it is a digital wallet that enables users to create and participate in location-based quests, with Bitcoin Cash cashdrops placed in real-world locations — a blend of digital treasure hunting and micro-advertising that drives real-world economic activity at participating merchants.
            </p>
            <span class="venture-link">PurelyPeer.cash</span>
          </div>
        </a>
      </b-col>

      <b-col
        sm="12"
        md="6"
        class="venture-col"
        data-aos="fade-up"
        data-aos-duration="800"
        data-aos-offset="120"
      >
        <a class="venture-card" href="https://wageyapp.com" target="_blank" rel="noopener">
          <div class="venture-media venture-media--wordmark">
            <span class="venture-wordmark">Wagey</span>
          </div>
          <div class="venture-body">
            <h2 class="venture-name">
              Wagey
            </h2>
            <p class="venture-company">
              Wagey Technologies Inc., Philippines
            </p>
            <p class="venture-desc">
              Wagey is a payroll and attendance platform that connects scheduling, verified attendance, review, payroll computation and salary release in one system. Attendance is captured at the source and feeds directly into payroll, with rates applied according to company policy. Salaries are disbursed through supported payment channels, with payslips delivered and acknowledged in the app.
            </p>
            <span class="venture-link">WageyApp.com</span>
          </div>
        </a>
      </b-col>

      <b-col
        sm="12"
        md="6"
        class="venture-col"
        data-aos="fade-up"
        data-aos-duration="800"
        data-aos-offset="120"
      >
        <a class="venture-card" href="https://www.covenexlabs.com" target="_blank" rel="noopener">
          <div class="venture-media venture-media--wordmark">
            <span class="venture-wordmark">Covenex</span>
          </div>
          <div class="venture-body">
            <h2 class="venture-name">
              Covenex Labs
            </h2>
            <p class="venture-company">
              Covenex Labs Inc., Philippines
            </p>
            <p class="venture-desc">
              Covenex Labs is a digital infrastructure company developing secure, programmable and independently verifiable systems for enterprises and governments. Its flagship product, Covenium, leverages the proven architecture of Bitcoin Cash to deliver enterprise-grade blockchain infrastructure for data integrity, operational resilience and digital sovereignty.
            </p>
            <span class="venture-link">CovenexLabs.com</span>
          </div>
        </a>
      </b-col>
    </b-row>
  </div>
</template>

<script>
export default {
  data () {
    return {
    }
  },
  head () {
    return {
      title: 'Our Ventures | SciBiz Informatics',
      meta: [
        {
          hid: 'description',
          name: 'description',
          content: 'Explore SciBiz Informatics\' portfolio of ventures. Discover how we\'re building the future of technology.'
        },
        {
          hid: 'og:title',
          property: 'og:title',
          content: 'Our Ventures | SciBiz Informatics'
        },
        {
          hid: 'og:description',
          property: 'og:description',
          content: 'Explore SciBiz Informatics\' portfolio of ventures. Discover how we\'re building the future of technology.'
        },
        {
          hid: 'og:type',
          property: 'og:type',
          content: 'website'
        }
      ]
    }
  }
}
</script>

<style scoped>
.ventures-page {
  padding: 40px 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.hero-section {
  position: relative;
  padding: 10px 0;
}

.hero-divider {
  width: 100px;
  height: 4px;
  background: #5fbcd3;
  margin: 20px auto;
}

.venture-grid {
  margin-top: 20px;
}

.venture-col {
  display: flex;
  margin-bottom: 30px;
}

.venture-card {
  display: flex;
  flex-direction: column;
  width: 100%;
  background: #fff;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 2px 15px rgba(0, 0, 0, 0.08);
  text-decoration: none;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.venture-card:hover,
.venture-card:focus-visible {
  transform: translateY(-5px);
  box-shadow: 0 10px 28px rgba(0, 68, 170, 0.16);
  text-decoration: none;
}

.venture-media {
  position: relative;
  overflow: hidden;
  background: #f1f4f9;
}

.venture-media::before {
  content: '';
  display: block;
  padding-top: 38%;
}

.venture-media img {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.venture-media--wordmark {
  background: linear-gradient(135deg, #0044aa 0%, #2b7fc4 55%, #5fbcd3 100%);
}

.venture-wordmark {
  position: absolute;
  top: 50%;
  left: 0;
  width: 100%;
  transform: translateY(-50%);
  text-align: center;
  color: #fff;
  font-size: 2.1rem;
  font-weight: 700;
  letter-spacing: 0.06em;
}

.venture-body {
  display: flex;
  flex-direction: column;
  flex: 1;
  padding: 26px 28px 28px;
}

.venture-name {
  color: #0044aa;
  font-size: 1.6rem;
  font-weight: 600;
  margin-bottom: 4px;
}

.venture-company {
  color: #6c757d;
  font-style: italic;
  font-size: 0.95rem;
  margin-bottom: 16px;
}

.venture-desc {
  color: #495057;
  line-height: 1.65;
  margin-bottom: 20px;
}

.venture-link {
  margin-top: auto;
  align-self: flex-start;
  color: #0044aa;
  font-size: 0.9rem;
  font-weight: 600;
  border-bottom: 2px solid #5fbcd3;
  padding-bottom: 2px;
}

@media (max-width: 767.98px) {
  .ventures-page {
    padding: 24px 15px;
  }

  .venture-body {
    padding: 22px 20px 24px;
  }

  .venture-media img {
    object-fit: contain;
    background: #f1f4f9;
  }
}
</style>
