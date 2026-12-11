<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

const activeSocial = ref<string | null>(null)
const activeSkill = ref<string | null>(null)
const underlineWidths = ref<Record<string, string>>({
  work: '—',
  email: '—',
  linkedin: '—',
  github: '—',
})

function updateUnderlineWidths() {
  document.querySelectorAll<HTMLElement>('[data-underline-width]').forEach((link) => {
    const name = link.dataset.underlineWidth
    if (!name) return

    let width = link.getBoundingClientRect().width
    if (name === 'work' && link.firstChild) {
      const textRange = document.createRange()
      textRange.selectNode(link.firstChild)
      width = textRange.getBoundingClientRect().width
    }

    underlineWidths.value[name] = `${(width / 96).toFixed(2)}″`
  })
}

onMounted(() => {
  void document.fonts.ready.then(updateUnderlineWidths)
  window.addEventListener('resize', updateUnderlineWidths)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', updateUnderlineWidths)
})

const experiences = [
  {
    role: 'Frontend Engineer',
    company: 'FirepipsFX',
    period: 'Nov 2024 — Dec 2026',
    link: 'https://firepipsfx.com',
    icon: 'https://www.google.com/s2/favicons?domain=firepipsfx.com&sz=64',
    preview: '/exp/firepipsfx_page.preview.jpg',
    mark: 'F',
    detail: 'Built a high-performance learning platform for 10k+ monthly users, with reusable systems and payment flows.',
  },
  {
    role: 'Full-stack Engineer',
    company: 'Tred Finance',
    period: 'Sep 2022 — Oct 2024',
    link: 'https://tred.finance',
    icon: '/exp/tred_logo.png',
    preview: '/exp/tred_page.preview.jpg',
    mark: 'T',
    detail: 'Designed responsive finance experiences and automated support workflows with Vue.js, Python and Telegram.',
  },
]

const activeExperience = ref<(typeof experiences)[number] | null>(null)
const mobilePreview = ref<(typeof experiences)[number] | null>(null)

function supportsHoverPreview() {
  return window.matchMedia('(hover: hover) and (pointer: fine)').matches
}

function showDesktopPreview(job: (typeof experiences)[number]) {
  if (supportsHoverPreview()) activeExperience.value = job
}

function hideDesktopPreview() {
  if (supportsHoverPreview()) activeExperience.value = null
}

function toggleMobilePreview(job: (typeof experiences)[number]) {
  mobilePreview.value = mobilePreview.value?.company === job.company ? null : job
}

function scrollToSection(sectionId: string) {
  document.getElementById(sectionId)?.scrollIntoView({
    behavior: window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'instant' : 'smooth',
  })
}

const skills = [
  { name: 'TypeScript', icon: 'typescript', color: '#3178c6' },
  { name: 'Python', icon: 'python', color: '#3776ab' },
  { name: 'Vue.js', icon: 'vue', color: '#4fc08d' },
  { name: 'Nuxt.js', icon: 'nuxt', color: '#00dc82' },
  { name: 'Next.js', icon: 'next', color: '#111111' },
  { name: 'React Native', icon: 'react', color: '#61dafb' },
  { name: 'TailwindCSS', icon: 'tailwind', color: '#06b6d4' },
  { name: 'REST APIs', icon: 'api', color: '#b44d32' },
]
</script>

<template>
  <main
    class="portfolio"
    :class="{
      'social-is-active': activeSocial !== null,
      'experience-is-active': activeExperience !== null,
    }"
  >
    <header class="topbar">
      <button
        class="wordmark"
        type="button"
        aria-label="Muh-Awwal Fabowale — home"
        @click="scrollToSection('top')"
      >MA.</button>
      <nav aria-label="Main navigation">
        <button type="button" @click="scrollToSection('work')">Work</button>
        <button type="button" @click="scrollToSection('about')">About</button>
        <button class="contact-link" type="button" @click="scrollToSection('contact')">
          Contact
          <svg viewBox="0 0 18 18" fill="none" stroke="currentColor" aria-hidden="true">
            <path d="M2.5 4.5h13v9h-13z" />
            <path d="m3 5 6 4.5L15 5" />
          </svg>
        </button>
      </nav>
    </header>

    <section id="top" class="hero" aria-labelledby="intro-title">
      <h1 id="intro-title">Muh-Awwal<br />Fabowale.</h1>
      <p class="lede">
        I’m a software engineer in Lagos, Nigeria, focused on making digital products
        <em>clear, fast, and human.</em>
      </p>

      <p class="outside-work">
        Outside of
        <button
          class="inline-work-link"
          data-underline-width="work"
          type="button"
          @click="scrollToSection('work')"
        >
          work<span class="inline-work-index" aria-hidden="true">{{ underlineWidths.work }}</span>
        </button>
        , I play
        <span class="basketball-hobby">
          basketball
          <svg class="basketball" viewBox="0 0 32 32" aria-hidden="true">
            <circle cx="16" cy="16" r="13.5" />
            <path d="M3.3 13.5c8.3 1.1 15.3 8.2 15.2 17.1M7.1 5.2c7.9 5.1 12.5 13.6 12 23.8M28.7 13.5c-8.3 1.1-15.3 8.2-15.2 17.1M24.9 5.2c-7.9 5.1-12.5 13.6-12 23.8M2.6 16h26.8" />
          </svg>
        </span>
        and read
        <span class="reading-hobby">
          books
          <svg class="book" viewBox="0 0 32 32" aria-hidden="true">
            <path class="book-pages" d="M16 8.2c-3.5-2.1-7.1-2.4-11.2-1.1v16.2c4.1-1.3 7.7-1 11.2 1.1 3.5-2.1 7.1-2.4 11.2-1.1V7.1C23.1 5.8 19.5 6.1 16 8.2Z" />
            <path class="book-spine" d="M16 8.2v16.2M7.5 10.1c2.4-.5 4.5-.2 6.4.7M24.5 10.1c-2.4-.5-4.5-.2-6.4.7M7.5 14c2.4-.5 4.5-.2 6.4.7M24.5 14c-2.4-.5-4.5-.2-6.4.7" />
            <path class="book-page" d="M16 8.2c-2.2-1.3-4.4-1.9-6.8-1.8v16.2c2.4-.1 4.6.5 6.8 1.8Z" />
          </svg>
        </span>
        .
      </p>

      <div class="socials" aria-label="Social profiles">
        <a
          class="social-link"
          data-underline-width="email"
          :class="{ 'is-active': activeSocial === 'email' }"
          href="mailto:fabowalemuhawwal@gmail.com"
          @pointerenter="activeSocial = 'email'"
          @pointerleave="activeSocial = null"
          @focus="activeSocial = 'email'"
          @blur="activeSocial = null"
        >
          <span class="social-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M3.5 6.5h17v11h-17z" /><path d="m4 7 8 6 8-6" /></svg>
          </span>
          Email
          <svg class="social-arrow" viewBox="0 0 16 16" aria-hidden="true">
            <path d="M4.5 11.5 11.5 4.5M5 4.5h6.5V11" />
          </svg>
          <span class="social-index" aria-hidden="true">{{ underlineWidths.email }}</span>
        </a>
        <a
          class="social-link"
          data-underline-width="linkedin"
          :class="{ 'is-active': activeSocial === 'linkedin' }"
          href="https://linkedin.com/in/awwal234"
          target="_blank"
          rel="noopener"
          @pointerenter="activeSocial = 'linkedin'"
          @pointerleave="activeSocial = null"
          @focus="activeSocial = 'linkedin'"
          @blur="activeSocial = null"
        >
          <span class="social-icon social-icon-brand" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M5.2 8.8H2.4V21h2.8V8.8ZM3.8 2.5a1.7 1.7 0 1 0 0 3.4 1.7 1.7 0 0 0 0-3.4ZM21.6 13.9c0-3.7-2-5.4-4.7-5.4a4.1 4.1 0 0 0-3.7 2v-1.7H10.4V21h2.8v-6c0-1.6.3-3.1 2.3-3.1s2 1.8 2 3.2V21h2.8l1.3-7.1Z" /></svg>
          </span>
          LinkedIn
          <svg class="social-arrow" viewBox="0 0 16 16" aria-hidden="true">
            <path d="M4.5 11.5 11.5 4.5M5 4.5h6.5V11" />
          </svg>
          <span class="social-index" aria-hidden="true">{{ underlineWidths.linkedin }}</span>
        </a>
        <a
          class="social-link"
          data-underline-width="github"
          :class="{ 'is-active': activeSocial === 'github' }"
          href="https://github.com/Awwal234"
          target="_blank"
          rel="noopener"
          @pointerenter="activeSocial = 'github'"
          @pointerleave="activeSocial = null"
          @focus="activeSocial = 'github'"
          @blur="activeSocial = null"
        >
          <span class="social-icon social-icon-brand" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="M12 .9a11.2 11.2 0 0 0-3.54 21.83c.56.1.76-.24.76-.54v-2.1c-3.1.68-3.76-1.32-3.76-1.32-.5-1.29-1.24-1.63-1.24-1.63-1.02-.7.08-.69.08-.69 1.12.08 1.71 1.15 1.71 1.15 1 1.71 2.6 1.22 3.23.93.1-.73.39-1.22.7-1.5-2.48-.28-5.09-1.24-5.09-5.52 0-1.22.44-2.22 1.15-3-.12-.28-.5-1.43.11-2.97 0 0 .94-.3 3.08 1.15a10.7 10.7 0 0 1 5.6 0c2.13-1.45 3.07-1.15 3.07-1.15.61 1.54.23 2.69.12 2.97.71.78 1.14 1.78 1.14 3 0 4.29-2.61 5.23-5.1 5.5.4.35.75 1.03.75 2.08v3.1c0 .3.2.65.77.54A11.2 11.2 0 0 0 12 .9Z" /></svg>
          </span>
          GitHub
          <svg class="social-arrow" viewBox="0 0 16 16" aria-hidden="true">
            <path d="M4.5 11.5 11.5 4.5M5 4.5h6.5V11" />
          </svg>
          <span class="social-index" aria-hidden="true">{{ underlineWidths.github }}</span>
        </a>
      </div>
      <button class="scroll-cue" type="button" @click="scrollToSection('about')">
        <span>Scroll to explore</span>
        <span class="scroll-cue-arrow" aria-hidden="true">↓</span>
      </button>
    </section>

    <section id="about" class="statement">
      <p class="section-label">01 / About</p>
      <div>
        <p>
          I build interfaces that turn complicated systems into calm, useful experiences.
          My work spans product engineering, design systems, technical SEO, and the occasional
          automation that gives teams their time back.
        </p>
        <p class="muted">
          Diploma in Backend Engineering · AltSchool Africa, 2023
        </p>
      </div>
    </section>

    <section id="work" class="work">
      <p class="section-label">02 / Selected experience</p>

      <article
        v-for="job in experiences"
        :key="job.company"
        class="job"
        :class="{
          'is-preview-active':
            activeExperience?.company === job.company || mobilePreview?.company === job.company,
        }"
        @pointerenter="showDesktopPreview(job)"
        @pointerleave="hideDesktopPreview"
        @focusin="showDesktopPreview(job)"
        @focusout="hideDesktopPreview"
      >
        <div class="job-heading">
          <div>
            <p class="job-role">{{ job.role }}</p>
            <a class="job-company" :href="job.link" target="_blank" rel="noopener">
              <span class="company-icon" aria-hidden="true">
                <span>{{ job.mark }}</span>
                <img :src="job.icon" alt="" @error="($event.target as HTMLImageElement).style.display = 'none'" />
              </span>
              {{ job.company }}
              <svg class="external-arrow" viewBox="0 0 16 16" aria-hidden="true">
                <path d="M4.5 11.5 11.5 4.5M5 4.5h6.5V11" />
              </svg>
            </a>
          </div>
          <p class="period">{{ job.period }}</p>
        </div>
        <p class="job-detail">{{ job.detail }}</p>
        <button
          class="mobile-preview-toggle"
          type="button"
          :aria-expanded="mobilePreview?.company === job.company"
          @click="toggleMobilePreview(job)"
        >
          {{ mobilePreview?.company === job.company ? 'Hide site preview' : 'View site preview' }}
          <span aria-hidden="true">{{ mobilePreview?.company === job.company ? '−' : '+' }}</span>
        </button>
        <figure v-if="mobilePreview?.company === job.company" class="mobile-experience-preview">
          <img
            :src="job.preview"
            :alt="`${job.company} website preview`"
            loading="lazy"
            decoding="async"
          />
        </figure>
      </article>

      <article class="project">
        <div class="project-mark" aria-hidden="true">D.</div>
        <div>
          <p class="job-role">Hackathon project · 2nd place</p>
          <h3>DelveAI</h3>
          <p class="job-detail">
            An AI-powered platform that transforms documents into concise summaries,
            mini PDFs, and audiobooks—cutting processing time by 70%.
          </p>
        </div>
      </article>
    </section>

    <section class="skills">
      <p class="section-label">03 / Tools &amp; practice</p>
      <div class="skill-grid">
        <span
          v-for="skill in skills"
          :key="skill.name"
          @pointerenter="activeSkill = skill.name"
          @pointerleave="activeSkill = null"
        >
          <svg
            class="skill-icon"
            :class="`skill-icon-${skill.icon}`"
            :style="{
              color: activeSkill === skill.name ? skill.color : '#777',
              fill: skill.icon === 'api'
                ? 'none'
                : activeSkill === skill.name ? skill.color : '#777',
              stroke: skill.icon === 'api'
                ? activeSkill === skill.name ? skill.color : '#777'
                : undefined,
              '--skill-color': skill.color,
            }"
            viewBox="0 0 24 24"
            fill="currentColor"
            aria-hidden="true"
          >
            <path
              v-if="skill.icon === 'typescript'"
              d="M1.125 0C.502 0 0 .502 0 1.125v21.75C0 23.498.502 24 1.125 24h21.75c.623 0 1.125-.502 1.125-1.125V1.125C24 .502 23.498 0 22.875 0zm17.363 9.75c.612 0 1.154.037 1.627.111a6.38 6.38 0 0 1 1.306.34v2.458a3.95 3.95 0 0 0-.643-.361 5.093 5.093 0 0 0-.717-.26 5.453 5.453 0 0 0-1.426-.2c-.3 0-.573.028-.819.086a2.1 2.1 0 0 0-.623.242c-.17.104-.3.229-.393.374a.888.888 0 0 0-.14.49c0 .196.053.373.156.529.104.156.252.304.443.444s.423.276.696.41c.273.135.582.274.926.416.47.197.892.407 1.266.628.374.222.695.473.963.753.268.279.472.598.614.957.142.359.214.776.214 1.253 0 .657-.125 1.21-.373 1.656a3.033 3.033 0 0 1-1.012 1.085 4.38 4.38 0 0 1-1.487.596c-.566.12-1.163.18-1.79.18a9.916 9.916 0 0 1-1.84-.164 5.544 5.544 0 0 1-1.512-.493v-2.63a5.033 5.033 0 0 0 3.237 1.2c.333 0 .624-.03.872-.09.249-.06.456-.144.623-.25.166-.108.29-.234.373-.38a1.023 1.023 0 0 0-.074-1.089 2.12 2.12 0 0 0-.537-.5 5.597 5.597 0 0 0-.807-.444 27.72 27.72 0 0 0-1.007-.436c-.918-.383-1.602-.852-2.053-1.405-.45-.553-.676-1.222-.676-2.005 0-.614.123-1.141.369-1.582.246-.441.58-.804 1.004-1.089a4.494 4.494 0 0 1 1.47-.629 7.536 7.536 0 0 1 1.77-.201zm-15.113.188h9.563v2.166H9.506v9.646H6.789v-9.646H3.375z"
            />
            <path
              v-else-if="skill.icon === 'python'"
              d="M11.858 0c-.978.005-1.913.088-2.736.234C6.7.662 6.26 1.558 6.26 3.21v2.182h5.725v.727H4.111c-1.664 0-3.121 1-3.577 2.903-.526 2.181-.549 3.542 0 5.82.407 1.694 1.379 2.902 3.043 2.902h1.969v-2.616c0-1.89 1.635-3.557 3.576-3.557h5.72c1.591 0 2.862-1.31 2.862-2.91v-5.45c0-1.553-1.309-2.718-2.863-2.977A18 18 0 0 0 11.858 0M8.762 1.755c.591 0 1.074.491 1.074 1.095 0 .601-.483 1.087-1.074 1.087A1.08 1.08 0 0 1 7.688 2.85c0-.604.48-1.095 1.074-1.095m9.656 4.364v2.543c0 1.971-1.671 3.63-3.577 3.63H9.122c-1.566 0-2.862 1.34-2.862 2.91v5.452c0 1.551 1.349 2.464 2.862 2.91 1.813.532 3.55.628 5.72 0 1.44-.418 2.862-1.258 2.862-2.91V18.47h-5.719v-.727h8.582c1.664 0 2.284-1.16 2.862-2.903.598-1.793.573-3.518 0-5.819-.41-1.656-1.196-2.903-2.862-2.903zm-3.216 13.807c.592 0 1.074.49 1.074 1.088 0 .604-.48 1.094-1.074 1.094-.592 0-1.075-.49-1.075-1.094 0-.601.483-1.088 1.075-1.088"
            />
            <path
              v-else-if="skill.icon === 'vue'"
              d="M24 1.61h-9.94L12 5.16 9.94 1.61H0L12 22.39 24 1.61ZM12 14.08 5.16 2.23h4.43L12 6.41l2.41-4.18h4.43L12 14.08Z"
            />
            <path
              v-else-if="skill.icon === 'nuxt'"
              d="M13.4642 19.8295h8.9218c.2834 0 .5618-.0723.8072-.2098a1.5899 1.5899 0 0 0 .5908-.5732 1.5299 1.5299 0 0 0-.0007-1.5658l-5.9917-10.067a1.5904 1.5904 0 0 0-.5907-.5731 1.6524 1.6524 0 0 0-.807-.2098c-.2833 0-.5616.0723-.807.2098a1.5904 1.5904 0 0 0-.5907.573L13.4642 9.99l-2.9954-5.0366a1.5913 1.5913 0 0 0-.591-.573 1.6533 1.6533 0 0 0-.8071-.2098c-.2834 0-.5617.0723-.8072.2097a1.5913 1.5913 0 0 0-.591.573L.2168 17.4808A1.5292 1.5292 0 0 0 0 18.2635c0 .2749.0744.545.216.783a1.59 1.59 0 0 0 .5908.5732c.2454.1375.5238.2098.8072.2098h5.6003c2.219 0 3.8554-.9454 4.9813-2.7899l2.7337-4.5922L16.3935 9.99l4.3944 7.382h-5.8586L12 17.37l1.4642 2.4595ZM7.123 17.3694l-3.9083-.0009 5.8586-9.8421 2.9232 4.921-1.9572 3.2892c-.7478 1.1967-1.5972 1.6328-2.9163 1.6328"
            />
            <path
              v-else-if="skill.icon === 'next'"
              d="M18.665 21.978C16.758 23.255 14.465 24 12 24 5.377 24 0 18.623 0 12S5.377 0 12 0s12 5.377 12 12c0 3.583-1.574 6.801-4.067 9.001L9.219 7.2H7.2v9.596h1.615V9.251l9.85 12.727Zm-3.332-8.533 1.6 2.061V7.2h-1.6v6.245"
            />
            <path
              v-else-if="skill.icon === 'react'"
              d="M14.23 12.004a2.236 2.236 0 0 1-2.235 2.236 2.236 2.236 0 0 1-2.236-2.236 2.236 2.236 0 0 1 2.235-2.236 2.236 2.236 0 0 1 2.236 2.236zm2.648-10.69c-1.346 0-3.107.96-4.888 2.622-1.78-1.653-3.542-2.602-4.887-2.602-.41 0-.783.093-1.106.278-1.375.793-1.683 3.264-.973 6.365C1.98 8.917 0 10.42 0 12.004c0 1.59 1.99 3.097 5.043 4.03-.704 3.113-.39 5.588.988 6.38.32.187.69.275 1.102.275 1.345 0 3.107-.96 4.888-2.624 1.78 1.654 3.542 2.603 4.887 2.603.41 0 .783-.09 1.106-.275 1.374-.792 1.683-3.263.973-6.365C22.02 15.096 24 13.59 24 12.004c0-1.59-1.99-3.097-5.043-4.032.704-3.11.39-5.587-.988-6.38A2.2 2.2 0 0 0 16.878 1.314ZM12 8.1c.74 0 1.477.034 2.202.093.406.582.802 1.203 1.183 1.86.372.64.71 1.29 1.018 1.946-.308.655-.646 1.31-1.013 1.95-.38.66-.773 1.288-1.18 1.87-.728.063-1.466.098-2.21.098-.74 0-1.477-.035-2.202-.093-.406-.582-.802-1.204-1.183-1.86-.372-.64-.71-1.29-1.018-1.946.303-.657.646-1.313 1.013-1.954.38-.66.773-1.286 1.18-1.868.728-.064 1.466-.098 2.21-.098Zm0-3.1c.455.468.91.992 1.36 1.564-.44-.02-.89-.034-1.345-.034-.46 0-.915.01-1.36.034.44-.572.895-1.096 1.345-1.565zm6.375 2.22c.695.103 1.365.23 2.006.387-.18.632-.405 1.282-.66 1.933-.2-.39-.41-.783-.64-1.174-.225-.392-.465-.774-.705-1.146zM12 18.68c.455-.47.91-.992 1.36-1.564-.44.02-.89.034-1.345.034-.46 0-.915-.01-1.36-.034.44.572.895 1.095 1.345 1.565zm-6.375-11.06c-.695.102-1.365.23-2.006.386.18.63.406 1.282.66 1.933.2-.392.41-.783.64-1.175.23-.39.465-.772.705-1.143zM5.043 15.34c-.484-.15-.944-.318-1.37-.5-1.732-.737-2.852-1.706-2.852-2.474 0-.768 1.12-1.742 2.852-2.476.42-.18.88-.342 1.356-.494.278.96.645 1.957 1.1 2.98-.45 1.017-.812 2.01-1.086 2.964zm13.914 0c-.484-.15-.944-.318-1.355-.493.265-.957.64-1.955 1.1-2.98.45-1.017.81-2.01 1.085-2.964.484.15.944.317 1.375.498 1.732.74 2.852 1.708 2.852 2.476-.005.768-1.125 1.74-2.857 2.475-.42.18-.88.342-1.355.493z"
            />
            <path
              v-else-if="skill.icon === 'tailwind'"
              d="M12.001 4.8c-3.2 0-5.2 1.6-6 4.8 1.2-1.6 2.6-2.2 4.2-1.8.913.228 1.565.89 2.288 1.624C13.666 10.618 15.027 12 18.001 12c3.2 0 5.2-1.6 6-4.8-1.2 1.6-2.6 2.2-4.2 1.8-.913-.228-1.565-.89-2.288-1.624C16.337 6.182 14.976 4.8 12.001 4.8ZM6.001 12c-3.2 0-5.2 1.6-6 4.8 1.2-1.6 2.6-2.2 4.2-1.8.913.228 1.565.89 2.288 1.624 1.177 1.194 2.538 2.576 5.512 2.576 3.2 0 5.2-1.6 6-4.8-1.2 1.6-2.6 2.2-4.2 1.8-.913-.228-1.565-.89-2.288-1.624C10.337 13.382 8.976 12 6.001 12Z"
            />
            <template v-else>
              <circle cx="5" cy="12" r="2" />
              <circle cx="19" cy="6" r="2" />
              <circle cx="19" cy="18" r="2" />
              <path d="m7 11 10-4M7 13l10 4" fill="none" stroke="currentColor" stroke-width="1.4" />
            </template>
          </svg>
          {{ skill.name }}
        </span>
      </div>
    </section>

    <footer id="contact">
      <p>Let’s build something useful.</p>
      <a href="mailto:fabowalemuhawwal@gmail.com">
        fabowalemuhawwal@gmail.com
        <svg class="footer-mail-icon" viewBox="0 0 20 20" aria-hidden="true">
          <path d="M3 5.5h14v9H3z" />
          <path d="m3.5 6 6.5 5 6.5-5" />
        </svg>
      </a>
      <p class="copyright">© 2026 Muh-Awwal Fabowale</p>
    </footer>

    <div v-if="activeExperience" class="experience-preview" aria-hidden="true">
      <img
        :key="activeExperience.company"
        :src="activeExperience.preview"
        :alt="`${activeExperience.company} website preview`"
        decoding="async"
      />
    </div>
  </main>
</template>
