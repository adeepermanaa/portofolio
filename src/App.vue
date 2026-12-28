
<script setup>
import { ref } from 'vue'
import {
  ArrowUpRight,
  Github,
  Linkedin,
  Mail,
  MapPin,
  Menu,
  X,
  Code2,
  ExternalLink,
  BriefcaseBusiness
} from 'lucide-vue-next'

import {
  profile,
  skills,
  projects,
  experiences
} from './data/portofolio'

const menuOpen = ref(false)

const navigation = [
  { label: 'About', href: '#about' },
  { label: 'Skills', href: '#skills' },
  { label: 'Experience', href: '#experience' },
  { label: 'Projects', href: '#projects' },
  { label: 'Contact', href: '#contact' }
]

const closeMenu = () => {
  menuOpen.value = false
}
</script>

<template>
  <div class="portfolio">

    <!-- NAVBAR -->
    <header class="navbar">
      <div class="container nav-content">

        <a href="#" class="logo">
          <span class="logo-icon">&lt;/&gt;</span>
          <span>Portfolio<span class="accent">.</span></span>
        </a>

        <nav :class="{ 'nav-open': menuOpen }">
          <a
            v-for="item in navigation"
            :key="item.href"
            :href="item.href"
            @click="closeMenu"
          >
            {{ item.label }}
          </a>

          <a href="#contact" class="nav-cta" @click="closeMenu">
            Let's Talk <ArrowUpRight :size="16" />
          </a>
        </nav>

        <button
          class="menu-toggle"
          @click="menuOpen = !menuOpen"
          aria-label="Toggle navigation"
        >
          <X v-if="menuOpen" />
          <Menu v-else />
        </button>

      </div>
    </header>

    <main>

      <!-- HERO -->
      <section class="hero section-padding">
        <div class="container hero-grid">

          <div class="hero-content">

            <div class="availability">
              <span class="status-dot"></span>
              {{ profile.availability }}
            </div>

            <p class="eyebrow">HELLO, I'M</p>

            <h1>
              {{ profile.name }}
              <span class="accent">.</span>
            </h1>

            <h2>
              {{ profile.role }}
            </h2>

            <p class="hero-description">
              {{ profile.description }}
            </p>

            <div class="hero-actions">
              <a href="#projects" class="btn btn-primary">
                Explore My Work
                <ArrowUpRight :size="18" />
              </a>

              <a href="#contact" class="btn btn-outline">
                Contact Me
              </a>
            </div>

            <div class="social-links">
              <a :href="profile.github" target="_blank" aria-label="GitHub">
                <Github :size="20" />
              </a>

              <a :href="profile.linkedin" target="_blank" aria-label="LinkedIn">
                <Linkedin :size="20" />
              </a>

              <a :href="`mailto:${profile.email}`" aria-label="Email">
                <Mail :size="20" />
              </a>
            </div>

          </div>

          <div class="hero-visual">
            <div class="visual-glow"></div>

            <div class="code-card">
              <div class="code-header">
                <div class="window-dots">
                  <span></span>
                  <span></span>
                  <span></span>
                </div>
                <span>developer.js</span>
              </div>

              <div class="code-content">
                <p><span class="code-purple">const</span> developer = {</p>
                <p class="indent">
                  name: <span class="code-green">'{{ profile.name }}'</span>,
                </p>
                <p class="indent">
                  role: <span class="code-green">'Full-Stack Developer'</span>,
                </p>
                <p class="indent">
                  location: <span class="code-green">'{{ profile.location }}'</span>,
                </p>
                <p class="indent">
                  passion: <span class="code-green">'Building Solutions'</span>,
                </p>
                <p class="indent">
                  learning: <span class="code-blue">true</span>,
                </p>
                <p>};</p>
                <br />
                <p>
                  <span class="code-purple">console</span>.log(
                  <span class="code-green">'Hello World!'</span>
                  );
                </p>
                <span class="cursor"></span>
              </div>

              <div class="floating-tag tag-one">
                <Code2 :size="18" />
                <span>Clean Code</span>
              </div>

              <div class="floating-tag tag-two">
                <span class="status-dot"></span>
                <span>Problem Solver</span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- ABOUT -->
      <section id="about" class="section-padding">
        <div class="container">

          <div class="section-heading">
            <p class="eyebrow">GET TO KNOW ME</p>
            <h2>About <span class="accent">Me</span></h2>
          </div>

          <div class="about-grid">
            <div class="about-image">
              <div class="profile-placeholder">
                <!-- <img
                  src="/images/profile.jpg"
                  alt="My Profile"
                  class="profile-image"
                /> -->
                <img
                  :src="`${import.meta.env.BASE_URL}images/profile.jpg`"
                  alt="My Profile"
                  class="profile-image"
                />
              </div>
            </div>

            <div class="about-content">
              <h3>
                Turning ideas into
                <span class="accent">digital solutions.</span>
              </h3>

              <p>
                I'm a Full-Stack Web Developer passionate about
                creating efficient, scalable, and user-friendly
                applications.
              </p>

              <p>
                My experience includes developing business
                applications, building REST APIs, designing
                database structures, and implementing frontend
                interfaces using modern web technologies.
              </p>

              <div class="about-details">
                <div>
                  <MapPin :size="18" />
                  {{ profile.location }}
                </div>

                <div>
                  <BriefcaseBusiness :size="18" />
                  {{ profile.role }}
                </div>
              </div>

              <a href="#contact" class="text-link">
                Let's work together
                <ArrowUpRight :size="18" />
              </a>
            </div>
          </div>

        </div>
      </section>

      <!-- SKILLS -->
      <section id="skills" class="section-padding section-alt">
        <div class="container">

          <div class="section-heading">
            <p class="eyebrow">MY TECH STACK</p>
            <h2>Technical <span class="accent">Skills</span></h2>
            <p class="section-description">
              Technologies and tools I use to build modern web applications.
            </p>
          </div>

          <div class="skills-grid">
            <div
              v-for="skill in skills"
              :key="skill.category"
              class="skill-card"
            >
              <div class="skill-icon">
                <Code2 :size="24" />
              </div>

              <h3>{{ skill.category }}</h3>

              <div class="skill-tags">
                <span v-for="item in skill.items" :key="item">
                  {{ item }}
                </span>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- EXPERIENCE -->
      <section id="experience" class="section-padding">
        <div class="container">

          <div class="section-heading">
            <p class="eyebrow">MY JOURNEY</p>
            <h2>Work <span class="accent">Experience</span></h2>
          </div>

          <div class="experience-list">
            <article
              v-for="(item, index) in experiences"
              :key="index"
              class="experience-card"
            >
              <div class="experience-marker"></div>

              <div class="experience-info">
                <span class="experience-period">{{ item.period }}</span>
                <h3>{{ item.role }}</h3>
                <h4>{{ item.company }}</h4>
                <p>{{ item.description }}</p>
              </div>
            </article>
          </div>

        </div>
      </section>

      <!-- PROJECTS -->
      <section id="projects" class="section-padding section-alt">
        <div class="container">

          <div class="section-heading">
            <p class="eyebrow">SELECTED WORK</p>
            <h2>Featured <span class="accent">Projects</span></h2>
            <p class="section-description">
              A selection of projects that showcase my development skills.
            </p>
          </div>

          <div class="projects-grid">
            <article
              v-for="project in projects"
              :key="project.id"
              class="project-card"
            >
              <div class="project-preview">
                <div class="project-preview-icon">
                  <Code2 :size="48" />
                </div>

                <span class="project-number">
                  0{{ project.id }}
                </span>
              </div>

              <div class="project-content">
                <span class="project-category">
                  {{ project.category }}
                </span>

                <h3>{{ project.name }}</h3>

                <p>{{ project.description }}</p>

                <div class="project-technologies">
                  <span
                    v-for="tech in project.technologies"
                    :key="tech"
                  >
                    {{ tech }}
                  </span>
                </div>

                <div class="project-links">
                  <a
                    v-if="project.github"
                    :href="project.github"
                    target="_blank"
                  >
                    <Github :size="17" />
                    Source Code
                  </a>

                  <a
                    v-if="project.demo"
                    :href="project.demo"
                    target="_blank"
                  >
                    <ExternalLink :size="17" />
                    Live Demo
                  </a>
                </div>
              </div>
            </article>
          </div>

        </div>
      </section>

      <!-- CONTACT -->
      <section id="contact" class="section-padding">
        <div class="container contact-container">

          <p class="eyebrow">GET IN TOUCH</p>

          <h2>
            Have a project in
            <span class="accent">mind?</span>
          </h2>

          <p>
            I'm open to new opportunities and collaborations.
            Let's build something meaningful together.
          </p>

          <a
            :href="`mailto:${profile.email}`"
            class="btn btn-primary"
          >
            Say Hello
            <ArrowUpRight :size="18" />
          </a>

          <div class="contact-email">
            <Mail :size="18" />
            {{ profile.email }}
          </div>

        </div>
      </section>

    </main>

    <!-- FOOTER -->
    <footer class="footer">
      <div class="container footer-content">
        <a href="#" class="logo">
          <span class="logo-icon">&lt;/&gt;</span>
          Portfolio<span class="accent">.</span>
        </a>

        <p>
          © {{ new Date().getFullYear() }} {{ profile.name }}.
          All rights reserved.
        </p>

        <a href="#" class="back-top">
          Back to top ↑
        </a>
      </div>
    </footer>

  </div>
</template>