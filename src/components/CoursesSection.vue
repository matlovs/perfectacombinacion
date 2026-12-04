<template>
  <section id="two">
    <div class="inner">
      <div class="section-header">
        <h2>I nostri corsi</h2>
        <p>Dalle danze caraibiche al fitness, c'è il corso giusto per te. Prima lezione gratuita!</p>
      </div>

      <transition-group
        tag="div"
        class="courses-grid"
        :class="{ 'is-expanded': isExpanded }"
        name="card"
      >
        <div
          v-for="cat in sortedCategories"
          :key="cat.name"
          class="card-wrap"
          :class="{
            'card-wrap--active': selectedCategory === cat.name,
            'card-wrap--fading': selectedCategory && selectedCategory !== cat.name
          }"
        >
          <div
            class="course-card"
            @click="!selectedCategory && selectCategory(cat.name)"
          >
            <button
              v-if="selectedCategory === cat.name"
              class="close-btn"
              @click.stop="closeExpanded"
              aria-label="Chiudi"
            >
              <i class="fas fa-times"></i>
            </button>

            <div class="card-body">
              <div class="icon"><i :class="cat.icon"></i></div>
              <h3>{{ cat.name }}</h3>
              <p>{{ cat.description }}</p>
            </div>

            <transition name="slide-down">
              <div v-if="isExpanded && selectedCategory === cat.name" class="card-expansion">
                <div class="course-selector">
                  <button
                    v-for="item in filteredCourses"
                    :key="item.corso"
                    class="course-btn"
                    :class="{ active: selectedCorso === item.corso }"
                    @click.stop="selectedCorso = item.corso"
                  >
                    {{ item.corso }}
                  </button>
                </div>

                <transition name="fade" mode="out-in">
                  <div v-if="selectedSchedule" :key="selectedCorso" class="week-schedule">
                    <div class="week-head">
                      <h3>{{ selectedSchedule.corso }}</h3>
                      <p v-if="selectedSchedule.sottotitolo" class="week-subtitle">
                        {{ selectedSchedule.sottotitolo }}
                      </p>
                    </div>
                    <ol class="week">
                      <li
                        v-for="day in DAY_ORDER"
                        :key="day"
                        class="week-day"
                        :class="{ 'week-day--empty': !groupedByDay[day] }"
                      >
                        <span class="week-day-name">
                          <span class="long">{{ day }}</span><span class="short" aria-hidden="true">{{ day.slice(0, 3) }}</span>
                        </span>
                        <template v-if="groupedByDay[day]">
                          <a
                            v-for="(slot, i) in groupedByDay[day]"
                            :key="i"
                            class="week-slot"
                            :href="mapsUrl(slot)"
                            target="_blank"
                            rel="noopener"
                          >
                            <span class="week-time">{{ slot.orario }}</span>
                            <span class="week-venue">{{ slot.sede }}</span>
                            <span class="week-city"><i class="fas fa-map-marker-alt" aria-hidden="true"></i> {{ slot.città }}</span>
                          </a>
                        </template>
                        <span v-else class="week-none" aria-label="Nessuna lezione">—</span>
                      </li>
                    </ol>
                  </div>
                  <p v-else class="schedule-hint">Seleziona un corso per vedere giorni, sedi e orari.</p>
                </transition>
              </div>
            </transition>
          </div>
        </div>
      </transition-group>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, nextTick } from 'vue'
import schedule from '../data/schedule.json'

const DAY_ORDER = ['Lunedì','Martedì','Mercoledì','Giovedì','Venerdì','Sabato','Domenica']

const categories = [
  { name: 'Area Latina',            icon: 'fas fa-fire',    description: 'Salsa, Bachata e ritmi caraibici dal livello base all\'avanzato.' },
  { name: 'Tango Argentino',        icon: 'fas fa-heart',   description: 'Eleganza e passione con il Maestro Alessandro Antonucci.' },
  { name: 'Liscio e Ballo da Sala', icon: 'fas fa-music',   description: 'Valzer, liscio e ballo da sala per tutti i livelli.' },
  { name: 'Balli di Gruppo',        icon: 'fas fa-users',   description: 'Balli di gruppo per tutti i livelli, Boogie Woogie e Swing.' },
  { name: 'Fitness e Aeree',        icon: 'fas fa-dumbbell',description: 'Zumba, Pilates, Posturale, Pole Dance, Cerchio Aereo e Heels Dance.' },
  { name: 'Bambini e Ragazzi',      icon: 'fas fa-child',   description: 'Corsi dedicati ai più giovani, dai 3 ai 16 anni.' },
]

const selectedCategory = ref(null)
const selectedCorso    = ref(null)
const isExpanded       = ref(false)

const sortedCategories = computed(() => {
  if (!selectedCategory.value) return categories
  const active = categories.find(c => c.name === selectedCategory.value)
  const others = categories.filter(c => c.name !== selectedCategory.value)
  return [active, ...others]
})

const filteredCourses = computed(() =>
  schedule.filter(s => s.categoria === selectedCategory.value)
)
const selectedSchedule = computed(() =>
  schedule.find(s => s.corso === selectedCorso.value) ?? null
)
const groupedByDay = computed(() => {
  const groups = {}
  if (!selectedSchedule.value) return groups
  for (const l of selectedSchedule.value.lezioni) {
    if (!groups[l.giorno]) groups[l.giorno] = []
    groups[l.giorno].push({ orario: l.orario, città: l.città, sede: l.sede })
  }
  for (const slots of Object.values(groups)) {
    slots.sort((a, b) => a.orario.localeCompare(b.orario))
  }
  return groups
})

function selectCategory(name) {
  selectedCategory.value = name
  selectedCorso.value = null
  isExpanded.value = true
  nextTick(() => {
    document.getElementById('two')?.scrollIntoView({ behavior: 'smooth', block: 'start' })
  })
}

function closeExpanded() {
  isExpanded.value = false
  selectedCorso.value = null
  setTimeout(() => { selectedCategory.value = null }, 500)
}

function mapsUrl(slot) {
  const query = encodeURIComponent(`${slot.sede}, ${slot.città}`)
  return `https://www.google.com/maps/search/?api=1&query=${query}`
}
</script>

<style scoped>
/* FLIP: transition-group move animation */
.card-move {
  transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Wrapper: gestisce SOLO il layout (flex-basis + margin) */
.card-wrap {
  flex: 1 1 calc(33.333% - 1.5rem);
  min-width: 0;
  overflow: hidden;
  /* Il wrapper ritaglia il contenuto (serve all'animazione di chiusura): il padding
     verticale lascia alla card lo spazio per sollevarsi in hover senza perdere il bordo. */
  --card-gap: 0.75rem;
  --card-lift: 6px;
  margin: calc(var(--card-gap) - var(--card-lift)) var(--card-gap);
  padding: var(--card-lift) 0;
  transition: flex-basis 0.5s cubic-bezier(0.4, 0, 0.2, 1),
              flex-grow   0.5s cubic-bezier(0.4, 0, 0.2, 1),
              margin      0.5s cubic-bezier(0.4, 0, 0.2, 1),
              padding     0.5s cubic-bezier(0.4, 0, 0.2, 1);
  will-change: flex-basis, margin;
}

.card-wrap--fading {
  flex: 0 0 0% !important;
  flex-grow: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  max-height: 0 !important;
}

.courses-grid.is-expanded .card-wrap--active {
  flex: 1 1 100% !important;
}

/* Card interna: gestisce SOLO il visuale (opacity, transform) */
.course-card {
  height: 100%;
  min-height: 170px;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
  transition: opacity 0.35s ease,
              transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  will-change: opacity, transform;
}

.card-wrap--fading .course-card {
  opacity: 0;
  transform: scale(0.88);
}

.card-wrap--active .course-card {
  cursor: default;
}

/* Pulsante chiudi */
.close-btn {
  position: absolute;
  top: 1rem;
  right: 1rem;
  width: 2rem;
  height: 2rem;
  border-radius: 50%;
  border: 1px solid rgba(255,255,255,0.2);
  background: transparent;
  color: rgba(255,255,255,0.5);
  font-size: 0.9rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background 0.2s, color 0.2s;
  z-index: 1;
}
.close-btn:hover {
  background: rgba(255,255,255,0.1);
  color: #fff;
}

/* Espansione interna */
.card-expansion {
  margin-top: 1.75rem;
  padding-top: 1.75rem;
  border-top: 1px solid rgba(255,255,255,0.1);
  width: 100%;
}

/* Transizione contenuto espanso */
.slide-down-enter-active {
  transition: opacity 0.4s ease 0.25s, transform 0.4s ease 0.25s;
}
.slide-down-leave-active {
  transition: opacity 0.15s ease;
}
.slide-down-enter-from { opacity: 0; transform: translateY(-8px); }
.slide-down-leave-to   { opacity: 0; }

.fade-enter-active, .fade-leave-active { transition: opacity 0.2s ease; }
.fade-enter-from, .fade-leave-to       { opacity: 0; }

/* Orari: la settimana come asse continuo da lunedì a domenica */
.week-schedule {
  text-align: left;
}

.week-head {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.25rem 1rem;
  margin-bottom: 1rem;
}

.week-head h3 {
  color: #fff;
  font-size: clamp(1.6rem, 3.2vw, 2.1rem);
  font-weight: 800;
  line-height: 1.1;
  margin: 0;
}

.week-head .week-subtitle {
  color: var(--color-text-subtle);
  font-size: 1rem;
  font-style: italic;
  margin: 0;
}

.week {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  grid-template-columns: repeat(7, minmax(0, 1fr));
  border-top: 3px solid var(--color-primary);
}

.week-day {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  min-height: 9rem;
  padding: 0.85rem 0.3rem 0.5rem 0.6rem;
  border-left: 1px dashed rgba(255,255,255,0.14);
}

.week-day:first-child {
  border-left: 0;
  padding-left: 0;
}

.week-day-name {
  font-weight: 700;
  font-size: 0.95rem;
  line-height: 1;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #fff;
}

.week-day-name .long { display: none; }

.week-day--empty .week-day-name,
.week-none {
  color: rgba(255,255,255,0.3);
}

.week-slot {
  display: grid;
  gap: 0.15rem;
  margin-inline: -0.45rem;
  padding: 0.4rem 0.45rem 0.45rem;
  border-radius: 6px;
  text-decoration: none;
  transition: background 0.2s ease;
}

.week-slot:hover {
  background: rgba(255,255,255,0.07);
}

.week-time {
  font-size: 1.65rem;
  font-weight: 800;
  line-height: 1;
  font-variant-numeric: tabular-nums;
  color: var(--color-primary);
}

.week-venue {
  font-size: 0.84rem;
  font-weight: 600;
  line-height: 1.3;
  color: var(--color-text);
}

.week-city {
  font-size: 0.82rem;
  color: var(--color-text-subtle);
}

.week-city i {
  font-size: 0.85em;
  margin-right: 0.2rem;
}

/* Sotto i 1100px la settimana si impila: un giorno per riga, solo quelli con lezioni */
@media (max-width: 1100px) {
  .week { grid-template-columns: 1fr; }

  .week-day {
    flex-direction: row;
    flex-wrap: wrap;
    align-items: baseline;
    gap: 0.25rem 1.25rem;
    min-height: 0;
    padding: 0.85rem 0;
    border-left: 0;
  }

  .week-day:not(.week-day--empty) ~ .week-day {
    border-top: 1px dashed rgba(255,255,255,0.14);
  }

  .week-day--empty { display: none; }

  .week-day-name {
    flex: none;
    width: 7.5rem;
  }

  .week-day-name .long { display: inline; }
  .week-day-name .short { display: none; }

  .week-slot {
    margin: 0;
    min-width: 12rem;
  }
}

@media (max-width: 480px) {
  .week-day-name { width: 100%; }

  .week-slot {
    width: 100%;
    grid-template-columns: auto 1fr;
    column-gap: 0.9rem;
    padding-inline: 0;
  }

  .week-time {
    grid-row: span 2;
    font-size: 1.5rem;
  }
}
</style>
