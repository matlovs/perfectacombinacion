<template>
  <section id="announcement" aria-labelledby="musical-title">
    <div class="musical-skyline" aria-hidden="true"></div>

    <div class="inner">
      <div class="musical-copy">
        <span class="musical-kicker">
          <span class="neon-dot" aria-hidden="true"></span>
          Il nostro musical
        </span>

        <h2 id="musical-title">
          <span class="musical-title-line">Street</span>
          <span class="musical-title-line">Side Story</span>
        </h2>

        <ul class="musical-details">
          <li>
            <i class="fa-regular fa-calendar" aria-hidden="true"></i>
            <time datetime="2027-05-29">29 Maggio 2027</time>
          </li>
          <li>
            <i class="fa-solid fa-location-dot" aria-hidden="true"></i>
            Teatro Galleria, Legnano
          </li>
        </ul>

        <p class="musical-tagline">
          New York, una notte, due bande e una storia d'amore che si balla.
          Un musical di <strong>Perfecta Combinacion</strong>.
        </p>

        <a
          class="musical-cta"
          :href="TICKET_URL"
          target="_blank"
          rel="noopener"
        >
          <i class="fa-solid fa-ticket" aria-hidden="true"></i>
          Acquista il biglietto
          <span class="sr-only">(si apre in una nuova scheda)</span>
        </a>
      </div>

      <a
        class="musical-ticket"
        :href="TICKET_URL"
        target="_blank"
        rel="noopener"
        aria-label="Acquista il biglietto per Street Side Story (si apre in una nuova scheda)"
      >
        <picture>
          <source srcset="/images/musical/street-side-story-ticket.webp" type="image/webp" />
          <img
            src="/images/musical/street-side-story-ticket.jpg"
            alt="Biglietto del musical Street Side Story di Perfecta Combinacion"
            width="1200"
            height="600"
            loading="lazy"
            decoding="async"
          />
        </picture>
        <span class="musical-ticket-shine" aria-hidden="true"></span>
        <span class="musical-ticket-stub" aria-hidden="true">
          <i class="fa-solid fa-arrow-right"></i> Biglietti
        </span>
      </a>
    </div>
  </section>
</template>

<script setup>
// TODO: sostituire con il link reale della biglietteria
const TICKET_URL = 'https://example.com/biglietti-street-side-story'
</script>
