<template>
  <div class="home-page">

    <!-- ══ HERO SECTION ══ -->
    <section class="hero-section">
      <!-- Hero Slideshow Background -->
      <div class="video-bg">
        <div
          v-for="(img, i) in heroImages"
          :key="'hero-' + i"
          class="hero-slide"
          :class="{ active: i === currentSlide }"
        >
          <img
            class="hero-gif"
            :src="ikUrl(img.src, 1920)"
            :srcset="buildSrcset(img.src)"
            sizes="100vw"
            alt=""
            aria-hidden="true"
            decoding="async"
            :loading="i === 0 ? 'eager' : 'lazy'"
            :fetchpriority="i === 0 ? 'high' : 'auto'"
          />
        </div>
        <div class="video-overlay"></div>

        <!-- Slide dots -->
        <div class="hero-dots">
          <button
            v-for="(img, i) in heroImages"
            :key="'dot-' + i"
            class="hero-dot"
            :class="{ active: i === currentSlide }"
            :aria-label="'Go to slide ' + (i + 1)"
            @click="goToSlide(i)"
          ></button>
        </div>
      </div>
      <!-- Decorative orbs -->
      <div class="hero-orb hero-orb-1"></div>
      <div class="hero-orb hero-orb-2"></div>

      <div class="container hero-container">
        <div class="hero-content">
          <div class="hero-badge">
            <i class="fas fa-star"></i>
            <span>Sri Lanka's #1 Practical IT School</span>
          </div>
          <h1 class="hero-title">
            Shaping Your Future<br>
            with <span class="hero-highlight">CCIT</span>
          </h1>
          <p class="hero-subtitle">
            The national IT school that hones your child's ICT skills with
            <strong class="hero-strong">100% PRACTICAL</strong> content
            that goes beyond the subject.
          </p>
          <div class="hero-buttons">
            <router-link to="/courses" class="btn-hero-primary">
              <i class="fas fa-rocket"></i> Explore Courses
            </router-link>
            <router-link to="/contact" class="btn-hero-outline">
              Contact Us <i class="fas fa-arrow-right"></i>
            </router-link>
          </div>

          <!-- Quick stats row -->
          <div class="hero-stats">
            <div class="hero-stat" v-for="s in heroStats" :key="s.label">
              <span class="hero-stat-number">{{ s.value }}</span>
              <span class="hero-stat-label">{{ s.label }}</span>
            </div>
          </div>
        </div>

        <!-- <div class="hero-visual">
          <div class="hero-float-card">
            <div class="float-icon-ring">
              <i class="fas fa-laptop-code float-icon"></i>
            </div>
          </div>
        </div> -->
      </div>

      <!-- Scroll indicator -->
      <div class="scroll-indicator">
        <div class="scroll-dot"></div>
      </div>
    </section>

    <!-- ══ FEATURES SECTION ══ -->
    <section class="features-section">
      <div class="container">
        <div class="section-header">
          <p class="section-overline">Why CCIT?</p>
          <h2 class="section-title">Built for <span class="text-grad">Excellence</span></h2>
          <p class="section-subtitle">We go beyond textbooks — every lesson is a real-world experience.</p>
        </div>

        <div class="features-grid">
          <div class="feature-card" v-for="(feature, i) in features" :key="i">
            <div class="feature-icon-wrap">
              <i :class="feature.icon"></i>
            </div>
            <h3 class="feature-title">{{ feature.title }}</h3>
            <p class="feature-desc">{{ feature.description }}</p>
            <div class="feature-accent"></div>
          </div>
        </div>
      </div>
    </section>

    <!-- ══ STATS BANNER ══ -->
    <StatsbannerPage></StatsbannerPage>

    <!-- ══ COURSES SECTION ══ -->
    <section class="courses-section">
      <div class="container">
        <div class="section-header">
          <p class="section-overline">Our Programs</p>
          <h2 class="section-title">Popular <span class="text-grad">Courses</span></h2>
          <p class="section-subtitle">Tailored learning paths for every age group and skill level.</p>
        </div>

        <div class="courses-marquee-outer"
             @mouseenter="pauseCourses = true"
             @mouseleave="pauseCourses = false">
        <div class="courses-marquee-track" :class="{ paused: pauseCourses }">
          <div class="course-card" v-for="(course, i) in [...courses, ...courses, ...courses, ...courses]" :key="'c-' + i">
            <div class="course-image-wrap">
              <img :src="course.image" :alt="course.title" class="course-img" loading="lazy" />
              <div class="course-badge-overlay">{{ course.level }}</div>
              <div class="course-img-shimmer"></div>
            </div>
            <div class="course-body">
              <h3 class="course-title">{{ course.title }}</h3>
              <p class="course-desc">{{ course.description }}</p>
              <ul class="course-features">
                <li v-for="(f, idx) in course.features" :key="idx">
                  <i class="fas fa-check"></i> {{ f }}
                </li>
              </ul>
            </div>
          </div>
        </div>
        </div>

        <div class="courses-cta">
          <router-link to="/courses" class="btn-see-all">
            View All Courses <i class="fas fa-arrow-right"></i>
          </router-link>
        </div>
      </div>
    </section>

    <!-- ══ NEWS & EVENTS ══ -->
    <section class="news-section">
      <div class="section-header container">
        <p class="section-overline">Latest Updates</p>
        <h2 class="section-title">News &amp; <span class="text-grad">Events</span></h2>
        <p class="section-subtitle">Stay updated with the latest happenings at CCIT.</p>
      </div>

      <!-- Row 1 — scrolls LEFT -->
      <div class="news-marquee-outer"
           @mouseenter="pauseNews = true"
           @mouseleave="pauseNews = false">
        <div class="news-marquee-track" :class="{ paused: pauseNews }">
          <div
            class="news-card"
            v-for="(ev, i) in [...homeEvents, ...homeEvents]"
            :key="'ne-' + i"
          >
            <div class="news-card-img-wrap">
              <img :src="ev.image" :alt="ev.title" class="news-card-img" loading="lazy" />
              <span class="news-type-badge" :style="{ background: ev.color }">{{ ev.type }}</span>
            </div>
            <div class="news-card-body">
              <p class="news-card-date"><i class="fas fa-calendar-alt"></i> {{ ev.date.month }}</p>
              <h4 class="news-card-title">{{ ev.title }}</h4>
              <p class="news-card-desc">{{ ev.description }}</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Row 2 — scrolls RIGHT (reverse direction) -->
      <div class="news-marquee-outer news-marquee-outer--reverse"
           @mouseenter="pauseNews = true"
           @mouseleave="pauseNews = false">
        <div class="news-marquee-track news-marquee-track--reverse" :class="{ paused: pauseNews }">
          <div
            class="news-card"
            v-for="(ev, i) in [...homeEventsB, ...homeEventsB]"
            :key="'ne2-' + i"
          >
            <div class="news-card-img-wrap">
              <img :src="ev.image" :alt="ev.title" class="news-card-img" loading="lazy" />
              <span class="news-type-badge" :style="{ background: ev.color }">{{ ev.type }}</span>
            </div>
            <div class="news-card-body">
              <p class="news-card-date"><i class="fas fa-calendar-alt"></i> {{ ev.date.month }}</p>
              <h4 class="news-card-title">{{ ev.title }}</h4>
              <p class="news-card-desc">{{ ev.description }}</p>
            </div>
          </div>
        </div>
      </div>
      <br>
      <br>
      <div class="news-cta container">
        <router-link to="/news_event" class="btn-see-all">
          View All News &amp; Events <i class="fas fa-arrow-right"></i>
        </router-link>
      </div>
    </section>

    <!-- ══ AWARDS & RECOGNITIONS ══ -->
    <section class="awards-section">
      <div class="section-header container">
        <p class="section-overline">Our Achievements</p>
        <h2 class="section-title">Awards &amp; <span class="text-grad">Recognitions</span></h2>
        <p class="section-subtitle">Milestones that reflect our commitment to excellence in IT education.</p>
      </div>

      <div class="awards-marquee-outer"
           @mouseenter="pauseAwards = true"
           @mouseleave="pauseAwards = false">
        <div class="awards-marquee-track" :class="{ paused: pauseAwards }">
          <div
            class="award-card"
            v-for="(aw, i) in [...awards, ...awards, ...awards, ...awards]"
            :key="'aw-' + i"
          >
            <div class="award-img-wrap">
              <img :src="aw.image" :alt="aw.title" class="award-img" loading="lazy" />
              <span class="award-trophy"><i class="fas fa-trophy"></i></span>
              <span class="award-year-badge">{{ aw.year }}</span>
            </div>
            <div class="award-body">
              <p class="award-org"><i class="fas fa-award"></i> {{ aw.organization }}</p>
              <h4 class="award-title">{{ aw.title }}</h4>
              <p class="award-desc">{{ aw.description }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ══ TESTIMONIALS ══ -->
    <section class="testimonials-section">
      <div class="section-header container">
        <p class="section-overline">Real Stories</p>
        <h2 class="section-title">What <span class="text-grad">Parents</span> Say</h2>
        <p class="section-subtitle">Hear directly from the families who trust CCIT.</p>
      </div>

      <!-- Marquee track (duplicated for seamless loop) -->
      <div class="marquee-outer"
           @mouseenter="pauseMarquee = true"
           @mouseleave="pauseMarquee = false">
        <div class="marquee-track" :class="{ paused: pauseMarquee }">
          <!-- render list twice for infinite loop -->
          <div
            class="testimonial-card"
            v-for="(p, i) in [...parentTestimonials, ...parentTestimonials]"
            :key="'t-' + i"
          >
            <div class="quote-mark"><i class="fas fa-quote-left"></i></div>
            <p class="testimonial-text">"{{ p.quote }}"</p>
            <div class="testimonial-footer">
              <div class="testimonial-avatar">
                <i :class="p.avatar"></i>
              </div>
              <div class="testimonial-info">
                <span class="testimonial-name">{{ p.name }}</span>
                <span class="testimonial-sub">Parent of {{ p.childName }}</span>
                <span class="testimonial-course">{{ p.childCourse }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ══ CONTACT CTA ══ -->
    <section class="cta-section">
      <div class="cta-glow-1"></div>
      <div class="cta-glow-2"></div>
      <div class="container cta-container">
        <div class="cta-content">
          <p class="section-overline" style="color: rgba(255,255,255,0.7);">Get Started Today</p>
          <h2 class="cta-title">Ready to Start Your <span class="cta-highlight">IT Journey?</span></h2>
          <p class="cta-subtitle">Contact us today to learn more about our programs and enrollment.</p>
          <div class="cta-buttons">
            <a :href="`tel:${mobile}`" class="cta-btn cta-btn-primary">
              <i class="fas fa-phone"></i> Call Now
            </a>
            <a :href="`https://wa.me/${whatsapp.replace('+', '')}`" target="_blank" class="cta-btn cta-btn-whatsapp">
              <i class="fab fa-whatsapp"></i> WhatsApp
            </a>
            <a :href="`mailto:${email}`" class="cta-btn cta-btn-outline">
              <i class="fas fa-envelope"></i> Email Us
            </a>
          </div>
        </div>
      </div>
    </section>

  </div>
</template>

<script>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import StatsbannerPage from "./Statsbanner.vue"

export default {
  name: 'HomeView',
  components: { StatsbannerPage },
  setup() {
    const mobile = '0718864477'
    const whatsapp = '+94705205666'
    const email = 'email.ccit@gmail.com'
    //const videoBg = ref(null)

    // Hero slideshow — one base URL per image; the browser picks the right
    // width from srcset for any screen size / pixel density.
    const HERO_WIDTHS = [480, 768, 1024, 1366, 1600, 1920, 2560]

    // Appends ImageKit transforms safely (handles URLs that already have ?updatedAt=...)
    const ikUrl = (url, w) =>
      `${url}${url.includes('?') ? '&' : '?'}tr=w-${w},q-80,f-auto`

    const buildSrcset = (url) =>
      HERO_WIDTHS.map(w => `${ikUrl(url, w)} ${w}w`).join(', ')

    const heroImages = ref([
      { src: 'https://ik.imagekit.io/kp5tixhur/ccit-web/ccit-student/8.jpeg' },
      { src: 'https://ik.imagekit.io/kp5tixhur/ccit-web/ccit-student/6.jpeg' },
      { src: 'https://ik.imagekit.io/kp5tixhur/ccit-web/ccit-student/4.jpeg' },
      { src: 'https://ik.imagekit.io/kp5tixhur/ccit-web/ccit-student/9.jpeg' }
    ])
    const currentSlide = ref(0)
    let slideTimer = null

    const startSlideshow = () => {
      stopSlideshow()
      slideTimer = setInterval(() => {
        currentSlide.value = (currentSlide.value + 1) % heroImages.value.length
      }, 5000) // change every 5 seconds
    }
    const stopSlideshow = () => {
      if (slideTimer) clearInterval(slideTimer)
    }
    const goToSlide = (i) => {
      currentSlide.value = i
      startSlideshow() // restart timer after manual click
    }

    onMounted(() => {
      startSlideshow()
    })
    onBeforeUnmount(stopSlideshow)

    const heroStats = ref([
      { value: '500+', label: 'Students Trained' },
      { value: '10+',  label: 'Expert Courses' },
      { value: '5 Yrs',label: 'of Excellence' },
    ])

    const features = ref([
      {
        icon: 'fas fa-laptop-code',
        title: '100% Practical Training',
        description: 'Hands-on experience with real-world projects and industry-standard tools.'
      },
      {
        icon: 'fas fa-chalkboard-teacher',
        title: 'Expert Instructors',
        description: 'Learn from industry professionals with years of teaching experience.'
      },
      {
        icon: 'fas fa-certificate',
        title: 'Certification Programs',
        description: 'Internationally recognized certifications upon course completion.'
      }
    ])

    const courses = ref([
      {
        id: 'programming',
        image: 'https://ik.imagekit.io/kp5tixhur/ccit-web/1-1.jpg',
        title: 'PER SCHOOLERS',
        level: 'Starters',
        description: 'AGE RANGE: 5 Years',
        features: ['Basic Technology', 'Digital Typing', 'Digital Painting', 'Fun Activities', '100% Practical Oriented']
      },
      {
        id: 'web-dev',
        image: 'https://ik.imagekit.io/kp5tixhur/ccit-web/5.jpg',
        title: 'GRADE 04 & 05',
        level: 'Experts',
        description: 'AGE RANGE: 9 / 10 Years',
        features: ['Complex Software', 'History of ICT', 'Making Presentation', 'Programming Software', 'Online Behaviour']
      },
      {
        id: 'cyber',
        image: 'https://ik.imagekit.io/kp5tixhur/ccit-web/cursos-de-informatica1.jpg',
        title: 'GRADE 6 - GRADE 11',
        level: 'KFS_ICT',
        description: 'Cover: School Syllabus, Practical Activities and Written & Practical Tests',
        features: ['Theory', 'Practical', 'Study Guide', 'Exam Booster', 'Practical Book']
      }
    ])

    const parentTestimonials = ref([
      {
        quote: "I've seen tremendous growth in my son's confidence and technical skills. The supportive environment and dedicated instructors made all the difference.",
        name: 'Robert Chen', childName: 'Michael Chen',
        childCourse: 'Web Development Program', avatar: 'fas fa-user-circle'
      },
      {
        quote: "As a parent, I was concerned about my daughter's career choices. This institute provided her with practical skills and real-world experience. She's now thriving in her IT career.",
        name: 'Linda Johnson', childName: 'Sarah Johnson',
        childCourse: 'Full Stack Development', avatar: 'fas fa-user-circle'
      },
      {
        quote: "The communication from instructors and staff is excellent. We always knew how our child was progressing. The career guidance was exceptional.",
        name: 'David Patel', childName: 'Priya Patel',
        childCourse: 'Python Programming', avatar: 'fas fa-user-circle'
      },
      {
        quote: "Worth every penny. My son not only learned technical skills but also developed problem-solving abilities and professional etiquette.",
        name: 'Maria Rodriguez', childName: 'Alex Rodriguez',
        childCourse: 'IT Support Specialist Program', avatar: 'fas fa-user-circle'
      }
    ])

    const pauseMarquee = ref(false)
    const pauseNews    = ref(false)
    const pauseCourses = ref(false)
    const pauseAwards  = ref(false)

    // Awards & Recognitions
    const awards = ref([
      {
        title: 'Best Practical IT School',
        organization: 'Award Organization Name',
        description: 'Recognized for delivering 100% practical ICT education to school students.',
        year: '2026',
        image: 'https://ik.imagekit.io/kp5tixhur/ccit-web/awards/1.jpeg'
      },
      {
        title: 'Excellence in ICT Education',
        organization: 'Award Organization Name',
        description: 'Honoured for outstanding contribution to ICT learning across all branches.',
        year: '2025',
        image: 'https://ik.imagekit.io/kp5tixhur/ccit-web/awards/2.jpeg'
      },
      {
        title: 'Innovation in Teaching',
        organization: 'Award Organization Name',
        description: 'Awarded for innovative, hands-on teaching methods for young learners.',
        year: '2025',
        image: 'https://ik.imagekit.io/kp5tixhur/ccit-web/awards/3.jpeg'
      },
      {
        title: 'Community Service Recognition',
        organization: 'Award Organization Name',
        description: 'Recognized for supporting communities through CCIT social initiatives.',
        year: '2024',
        image: 'https://ik.imagekit.io/kp5tixhur/ccit-web/awards/4.jpeg'
      }
    ])

    // News & Events — Row 1 (5 cards)
    const homeEvents = ref([
        {
        title: "🌿 Husma Fruit Plant Dansal 2026",
        description: "The Husma Project 2026",
        date: { month: '2026' },
        type: "Teamwork",
        color: '#4CAF50',
        image: 'https://ik.imagekit.io/kp5tixhur/Husma%20Project%202026/3.jpeg'
      },
      {
        title: "International Women's Day 2026",
        description: "Celebrated at CCIT, honoring the strength and achievements of women everywhere.",
        date: { month: '2026' },
        type: "Women's Day",
        color: '#9C27B0',
        image: 'https://ik.imagekit.io/kp5tixhur/WOMENS%20DAY%202026/post%201.jpeg'
      },
      {
        title: 'Cambrians Day',
        description: 'Celebrating Unity, Talent & the Spirit of Cambrians across all branches.',
        date: { month: '2026' },
        type: 'Teamwork',
        color: '#4CAF50',
        image: 'https://ik.imagekit.io/u3wbiya66/News&Events/NE1.jpeg'
      },
      {
        title: 'Staff Wellness & Medical Screening',
        description: 'Caring for our team — building a healthier CCBE community.',
        date: { month: '2026' },
        type: 'Staff Wellness',
        color: '#2196F3',
        image: 'https://ik.imagekit.io/u3wbiya66/News&Events/NE2.jpeg'
      },
      {
        title: 'Cambrians Fit to Fight',
        description: 'Standing together to support flood-affected communities.',
        date: { month: '2025' },
        type: 'Power of Unity',
        color: '#FF9800',
        image: 'https://ik.imagekit.io/u3wbiya66/News&Events/NE3.jpeg'
      },
      {
        title: "International Women's Day 2026",
        description: 'A day to inspire and celebrate women at CCIT.',
        date: { month: '2026' },
        type: "Women's Day",
        color: '#9C27B0',
        image: 'https://ik.imagekit.io/kp5tixhur/WOMENS%20DAY%202026/post%203.jpeg'
      }
    ])

    // News & Events — Row 2 (reverse row)
    const homeEventsB = ref([
      {
        title: 'Religious Programme 2025',
        description: 'කංචුක පූජාව, කිරිපිඬු දානය හා අෂ්ඨපාන පූජාව',
        date: { month: '2025' },
        type: 'Religious Programme',
        color: '#F44336',
        image: 'https://ik.imagekit.io/u3wbiya66/News&Events/NE5.jpeg'
      },
      {
        title: "International Women's Day 2026",
        description: 'Celebrating the spirit of women at CCIT with warmth and pride.',
        date: { month: '2026' },
        type: "Women's Day",
        color: '#9C27B0',
        image: 'https://ik.imagekit.io/kp5tixhur/WOMENS%20DAY%202026/post%202.jpeg'
      },
      // {
      //   title: 'CCIT Partners with Tech Giants',
      //   description: 'New internship program launched for students across all IT courses.',
      //   date: { month: '2024' },
      //   type: 'Partnership',
      //   color: '#FF5F15',
      //   image: 'https://images.unsplash.com/photo-1556761175-b413da4baf72?auto=format&fit=crop&w=800&q=80'
      // },
      // {
      //   title: 'New Cybersecurity Lab Inaugurated',
      //   description: 'State-of-the-art lab to train the next generation of security professionals.',
      //   date: { month: '2024' },
      //   type: 'Facility',
      //   color: '#607D8B',
      //   image: 'https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80'
      // },
      {
        title: 'Cambrians Day',
        description: 'Staff from every branch united in one unforgettable celebration.',
        date: { month: '2026' },
        type: 'Teamwork',
        color: '#4CAF50',
        image: 'https://ik.imagekit.io/u3wbiya66/News&Events/NE1.jpeg'
      }
    ])

    // GIF background needs no play logic

    return { heroImages, ikUrl, buildSrcset, currentSlide, goToSlide, mobile, whatsapp, email, heroStats, features, courses, parentTestimonials, pauseMarquee, homeEvents, homeEventsB, pauseNews, pauseCourses, pauseAwards, awards }
  }
}
</script>

<style scoped>
/* ══ HERO ══ */
.hero-section {
  position: relative;
  min-height: 100vh;
  min-height: 100svh; /* avoids the mobile address-bar jump */
  display: flex;
  align-items: center;
  overflow: hidden;
  background: #050505;
}

.video-bg {
  position: absolute;
  inset: 0;
  z-index: 1;
}
.hero-slide {
  position: absolute;
  inset: 0;
  display: block;
  width: 100%; height: 100%;
  opacity: 0;
  transform: scale(1);
  transition: opacity 1.2s ease-in-out, transform 6s ease-out;
  will-change: opacity, transform;
}
.hero-slide.active {
  opacity: 1;
  transform: scale(1.06); /* subtle slow zoom */
}
.video-bg .hero-gif {
  width: 100%; height: 100%;
  object-fit: cover;
  object-position: center;
  display: block;
}

/* ── Tablet ── */
@media (max-width: 1024px) {
  .video-bg .hero-gif { object-position: center 30%; }
}

/* ── Mobile ── */
@media (max-width: 600px) {
  .video-bg .hero-gif { object-position: center top; }
  .hero-slide.active { transform: scale(1.03); } /* lighter zoom on phones */

  /* stronger overlay so text stays readable on small screens */
  .video-overlay { background: rgba(0,0,0,0.6); }

  /* move dots to the center, above the scroll indicator */
  .hero-dots {
    right: auto;
    left: 50%;
    bottom: 5.5rem;
    transform: translateX(-50%);
  }
}

/* ── Very large screens ── */
@media (min-width: 1920px) {
  .video-bg .hero-gif { object-position: center 40%; }
}

/* ── Landscape phones (short screens) ── */
@media (max-height: 500px) and (orientation: landscape) {
  .hero-dots { bottom: 1rem; }
  .scroll-indicator { display: none; }
}

/* ── Respect reduced motion ── */
@media (prefers-reduced-motion: reduce) {
  .hero-slide { transition: opacity 0.6s ease; transform: none !important; }
}

/* Slide dots */
.hero-dots {
  position: absolute;
  bottom: 2rem;
  right: 2rem;
  z-index: 4;
  display: flex;
  gap: 8px;
}
.hero-dot {
  width: 10px; height: 10px;
  border-radius: 50%;
  border: none;
  padding: 0;
  background: rgba(255,255,255,0.35);
  cursor: pointer;
  transition: all 0.3s ease;
}
.hero-dot.active {
  width: 28px;
  border-radius: 999px;
  background: linear-gradient(135deg, #FF5F15, #FBB700);
}
.video-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(94,0,0,0.82) 0%, rgba(0,0,0,0.68) 0%, rgba(0,0,0,0.55) 0%);
}

/* Decorative orbs */
.hero-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  z-index: 2;
  pointer-events: none;
}
.hero-orb-1 {
  width: 500px; height: 500px;
  background: rgba(255, 95, 21, 0.18);
  top: -150px; left: -150px;
}
.hero-orb-2 {
  width: 400px; height: 400px;
  background: rgba(251, 183, 0, 0.12);
  bottom: -100px; right: -100px;
}

.hero-container {
  position: relative;
  z-index: 3;
  display: grid;
  grid-template-columns: 1fr auto;
  align-items: center;
  gap: 4rem;
  padding: 8rem 2rem 5rem;
}

.hero-content { max-width: 680px; }

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: rgba(251,183,0,0.15);
  border: 1px solid rgba(251,183,0,0.35);
  color: #FBB700;
  font-size: 0.8rem;
  font-weight: 600;
  padding: 6px 14px;
  border-radius: 999px;
  margin-bottom: 1.5rem;
  backdrop-filter: blur(8px);
  letter-spacing: 0.5px;
  text-transform: uppercase;
}
.hero-badge i { font-size: 0.75rem; }

.hero-title {
  font-family: 'Poppins', sans-serif;
  font-size: clamp(2.5rem, 5vw, 4rem);
  font-weight: 900;
  color: #fff;
  line-height: 1.1;
  margin-bottom: 1.25rem;
  letter-spacing: -1px;
}

.hero-highlight {
  background: linear-gradient(135deg, #FF5F15 0%, #FBB700 50%, #FFCC00 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-subtitle {
  font-size: 1.1rem;
  color: rgba(255,255,255,0.82);
  line-height: 1.7;
  margin-bottom: 2rem;
  max-width: 560px;
}
.hero-strong { color: #FFCC00; font-weight: 700; }

.hero-buttons {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  margin-bottom: 2.5rem;
}

.btn-hero-primary {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 0.85rem 1.75rem;
  background: linear-gradient(135deg, #FF5F15, #FBB700);
  color: #000; font-size: 1rem; font-weight: 700;
  border-radius: 999px; text-decoration: none;
  box-shadow: 0 8px 32px rgba(255,95,21,0.45);
  transition: all 0.3s cubic-bezier(0.34,1.56,0.64,1);
}
.btn-hero-primary:hover {
  transform: translateY(-3px) scale(1.03);
  box-shadow: 0 14px 40px rgba(255,95,21,0.6);
  text-decoration: none; color: #000;
}

.btn-hero-outline {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 0.85rem 1.75rem;
  background: rgba(255,255,255,0.08); backdrop-filter: blur(8px);
  color: #fff; font-size: 1rem; font-weight: 600;
  border: 1px solid rgba(255,255,255,0.25);
  border-radius: 999px; text-decoration: none;
  transition: all 0.3s ease;
}
.btn-hero-outline:hover {
  background: rgba(255,255,255,0.15);
  transform: translateY(-2px);
  text-decoration: none; color: #fff;
}

/* Hero Stats */
.hero-stats {
  display: flex;
  gap: 2rem;
}
.hero-stat {
  display: flex;
  flex-direction: column;
}
.hero-stat-number {
  font-size: 1.75rem;
  font-weight: 900;
  background: linear-gradient(135deg, #FF5F15, #FFCC00);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  line-height: 1;
}
.hero-stat-label {
  font-size: 0.78rem;
  color: rgba(255,255,255,0.6);
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-top: 4px;
}

/* Hero Visual / floating card */
.hero-visual { display: flex; align-items: center; justify-content: center; }

.hero-float-card {
  width: 220px; height: 220px;
  background: rgba(255,255,255,0.06);
  backdrop-filter: blur(16px);
  border: 1px solid rgba(255,255,255,0.14);
  border-radius: 32px;
  display: flex; align-items: center; justify-content: center;
  animation: float 6s ease-in-out infinite;
  box-shadow: 0 20px 60px rgba(0,0,0,0.4), inset 0 0 40px rgba(255,95,21,0.08);
}

.float-icon-ring {
  width: 130px; height: 130px;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(255,95,21,0.2), rgba(251,183,0,0.2));
  border: 2px solid rgba(251,183,0,0.35);
  display: flex; align-items: center; justify-content: center;
}

.float-icon {
  font-size: 4rem;
  background: linear-gradient(135deg, #FF5F15, #FBB700);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  50% { transform: translateY(-18px) rotate(2deg); }
}

/* Scroll indicator */
.scroll-indicator {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 3;
}
.scroll-dot {
  width: 6px; height: 40px;
  background: rgba(255,255,255,0.15);
  border-radius: 3px;
  position: relative;
  overflow: hidden;
}
.scroll-dot::after {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 50%;
  background: linear-gradient(to bottom, #FF5F15, #FBB700);
  border-radius: 3px;
  animation: scrollAnim 1.8s ease-in-out infinite;
}
@keyframes scrollAnim {
  0%   { top: -50%; }
  100% { top: 100%; }
}

/* ══ FEATURES ══ */
.features-section {
  padding: 6rem 0;
  background: var(--bg-secondary, #fafafa);
}

.section-header {
  text-align: center;
  margin-bottom: 3.5rem;
}
.section-overline {
  display: inline-block;
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: #FF5F15;
  margin-bottom: 0.75rem;
}
.section-title {
  font-family: 'Poppins', sans-serif;
  font-size: clamp(1.8rem, 3.5vw, 2.75rem);
  font-weight: 800;
  color: var(--text-primary, #0f0f0f);
  margin-bottom: 0.75rem;
  line-height: 1.2;
}
.text-grad {
  background: linear-gradient(135deg, #FF5F15, #FBB700);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.section-subtitle {
  color: var(--text-secondary, #6b7280);
  font-size: 1.05rem;
  max-width: 520px;
  margin: 0 auto;
  line-height: 1.6;
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
}

.feature-card {
  position: relative;
  background: var(--card-bg, #fff);
  border-radius: 20px;
  padding: 2.25rem 2rem;
  text-align: center;
  border: 1px solid var(--border-color, #e5e7eb);
  box-shadow: 0 2px 16px rgba(0,0,0,0.05);
  transition: all 0.35s cubic-bezier(0.34,1.56,0.64,1);
  overflow: hidden;
}

.feature-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 50px rgba(255,95,21,0.14);
  border-color: rgba(255,95,21,0.2);
}

.feature-accent {
  position: absolute;
  top: 0; left: 0; right: 0;
  height: 3px;
  background: linear-gradient(90deg, #FF5F15, #FBB700, #FFCC00);
  transform: scaleX(0);
  transform-origin: left;
  border-radius: 3px 3px 0 0;
  transition: transform 0.4s ease;
}
.feature-card:hover .feature-accent { transform: scaleX(1); }

.feature-icon-wrap {
  width: 72px; height: 72px;
  background: linear-gradient(135deg, rgba(255,95,21,0.1), rgba(251,183,0,0.1));
  border: 2px solid rgba(251,183,0,0.25);
  border-radius: 20px;
  display: flex; align-items: center; justify-content: center;
  font-size: 1.8rem;
  color: #FF5F15;
  margin: 0 auto 1.25rem;
  transition: all 0.3s ease;
}

.feature-card:hover .feature-icon-wrap {
  background: linear-gradient(135deg, #FF5F15, #FBB700);
  color: #fff;
  border-color: transparent;
  transform: rotate(5deg) scale(1.05);
}

.feature-title {
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--text-primary, #0f0f0f);
  margin-bottom: 0.75rem;
}
.feature-desc {
  font-size: 0.92rem;
  color: var(--text-secondary, #6b7280);
  line-height: 1.65;
  margin: 0;
}

/* ══ COURSES ══ */
.courses-section {
  padding: 6rem 0;
  background: var(--bg-primary, #fff);
}

.courses-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.75rem;
  margin-bottom: 3rem;
}

/* ── Courses marquee ── */
.courses-marquee-outer {
  position: relative;
  width: 100%;
  overflow: hidden;
  padding: 14px 0 24px;
  margin-bottom: 1.5rem;
  mask-image: linear-gradient(to right, transparent 0%, #000 6%, #000 94%, transparent 100%);
  -webkit-mask-image: linear-gradient(to right, transparent 0%, #000 6%, #000 94%, transparent 100%);
}
.courses-marquee-track {
  display: flex;
  gap: 1.75rem;
  width: max-content;
  animation: courses-scroll-left 40s linear infinite;
}
.courses-marquee-track.paused { animation-play-state: paused; }
.courses-marquee-track .course-card {
  flex-shrink: 0;
  width: 320px;
}
@keyframes courses-scroll-left {
  0%   { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}
@media (max-width: 600px) {
  .courses-marquee-track .course-card { width: 270px; }
}

.course-card {
  background: var(--card-bg, #fff);
  border-radius: 20px;
  border: 1px solid var(--border-color, #e5e7eb);
  overflow: hidden;
  box-shadow: 0 2px 16px rgba(0,0,0,0.05);
  transition: all 0.35s cubic-bezier(0.34,1.56,0.64,1);
}
.course-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 24px 56px rgba(255,95,21,0.14);
  border-color: rgba(255,95,21,0.2);
}

.course-image-wrap {
  position: relative; overflow: hidden;
}
.course-img {
  width: 100%; height: 200px;
  object-fit: cover;
  display: block;
  transition: transform 0.5s ease;
}
.course-card:hover .course-img { transform: scale(1.06); }

.course-badge-overlay {
  position: absolute;
  top: 12px; right: 12px;
  background: linear-gradient(135deg, #FF5F15, #FBB700);
  color: #000;
  font-size: 0.72rem;
  font-weight: 800;
  padding: 4px 12px;
  border-radius: 999px;
  letter-spacing: 0.5px;
  text-transform: uppercase;
}

.course-img-shimmer {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(255,95,21,0.25), transparent 60%);
  opacity: 0;
  transition: opacity 0.3s ease;
}
.course-card:hover .course-img-shimmer { opacity: 1; }

.course-body { padding: 1.5rem; }

.course-title {
  font-size: 1.2rem;
  font-weight: 800;
  color: var(--text-primary, #0f0f0f);
  margin-bottom: 0.4rem;
}
.course-desc {
  font-size: 0.88rem;
  color: var(--text-secondary, #6b7280);
  margin-bottom: 1rem;
}
.course-features {
  list-style: none;
  padding: 0; margin: 0;
  display: flex; flex-direction: column; gap: 0.4rem;
}
.course-features li {
  font-size: 0.875rem;
  color: var(--text-secondary, #6b7280);
  display: flex; align-items: center; gap: 8px;
}
.course-features i {
  color: #FF5F15;
  font-size: 0.8rem;
  flex-shrink: 0;
}

.courses-cta { text-align: center; }
.btn-see-all {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 0.875rem 2rem;
  background: transparent;
  border: 2px solid #FF5F15;
  color: #FF5F15;
  font-weight: 700; font-size: 0.95rem;
  border-radius: 999px;
  text-decoration: none;
  transition: all 0.3s ease;
}
.btn-see-all:hover {
  background: linear-gradient(135deg, #FF5F15, #FBB700);
  border-color: transparent;
  color: #000;
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(255,95,21,0.35);
  text-decoration: none;
}

/* ══ NEWS & EVENTS ══ */
.news-section {
  padding: 6rem 0 4rem;
  background: #ffffff;
  overflow: hidden;
}

/* ── Marquee outer wrapper (edge fade) ── */
.news-marquee-outer {
  position: relative;
  width: 100%;
  overflow: hidden;
  margin-top: 2.5rem;
  mask-image: linear-gradient(to right, transparent 0%, #000 8%, #000 92%, transparent 100%);
  -webkit-mask-image: linear-gradient(to right, transparent 0%, #000 8%, #000 92%, transparent 100%);
}
.news-marquee-outer--reverse { margin-top: 1.25rem; }

/* ── Scrolling tracks ── */
.news-marquee-track {
  display: flex;
  gap: 1.5rem;
  width: max-content;
  animation: news-scroll-left 36s linear infinite;
}
.news-marquee-track--reverse {
  animation: news-scroll-right 36s linear infinite;
}
.news-marquee-track.paused,
.news-marquee-track--reverse.paused {
  animation-play-state: paused;
}

@keyframes news-scroll-left {
  0%   { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}
@keyframes news-scroll-right {
  0%   { transform: translateX(-50%); }
  100% { transform: translateX(0); }
}

/* ── Individual card ── */
.news-card {
  flex-shrink: 0;
  width: 300px;
  background: #fff;
  border-radius: 18px;
  border: 1px solid #e5e7eb;
  box-shadow: 0 2px 12px rgba(0,0,0,0.05);
  overflow: hidden;
  transition: box-shadow 0.3s ease, border-color 0.3s ease, transform 0.3s ease;
  cursor: default;
}
.news-card:hover {
  box-shadow: 0 12px 36px rgba(255,95,21,0.13);
  border-color: rgba(255,95,21,0.25);
  transform: translateY(-4px);
}

/* image */
.news-card-img-wrap {
  position: relative;
  width: 100%;
  height: 175px;
  overflow: hidden;
}
.news-card-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}
.news-card:hover .news-card-img { transform: scale(1.06); }

.news-type-badge {
  position: absolute;
  top: 12px; left: 12px;
  color: #fff;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  padding: 4px 10px;
  border-radius: 50px;
  line-height: 1;
}

/* body */
.news-card-body {
  padding: 1.1rem 1.25rem 1.25rem;
}
.news-card-date {
  font-size: 0.72rem;
  color: #9ca3af;
  margin: 0 0 0.4rem;
  display: flex;
  align-items: center;
  gap: 5px;
}
.news-card-date i { color: #FF5F15; }
.news-card-title {
  font-family: 'Poppins', sans-serif;
  font-size: 0.88rem;
  font-weight: 700;
  color: #111;
  margin: 0 0 0.45rem;
  line-height: 1.35;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.news-card-desc {
  font-size: 0.78rem;
  color: #6b7280;
  line-height: 1.6;
  margin: 0;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

/* CTA */
.news-cta {
  margin-top: 3rem;
  text-align: center;
}

@media (max-width: 600px) {
  .news-card { width: 240px; }
  .news-card-img-wrap { height: 140px; }
}

/* ══ AWARDS & RECOGNITIONS ══ */
.awards-section {
  padding: 6rem 0 5rem;
  background: linear-gradient(180deg, #fff7f0 0%, #ffffff 100%);
  overflow: hidden;
}

.awards-marquee-outer {
  position: relative;
  width: 100%;
  overflow: hidden;
  margin-top: 2.5rem;
  padding: 14px 0 24px;
  mask-image: linear-gradient(to right, transparent 0%, #000 8%, #000 92%, transparent 100%);
  -webkit-mask-image: linear-gradient(to right, transparent 0%, #000 8%, #000 92%, transparent 100%);
}
.awards-marquee-track {
  display: flex;
  gap: 1.5rem;
  width: max-content;
  animation: awards-scroll-left 40s linear infinite;
}
.awards-marquee-track.paused { animation-play-state: paused; }

@keyframes awards-scroll-left {
  0%   { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

.award-card {
  flex-shrink: 0;
  width: 300px;
  background: #fff;
  border-radius: 18px;
  border: 1px solid #f1e3d6;
  box-shadow: 0 2px 12px rgba(0,0,0,0.05);
  overflow: hidden;
  transition: box-shadow 0.3s ease, border-color 0.3s ease, transform 0.3s ease;
  cursor: default;
}
.award-card:hover {
  box-shadow: 0 14px 40px rgba(251,183,0,0.22);
  border-color: rgba(251,183,0,0.5);
  transform: translateY(-6px);
}

.award-img-wrap {
  position: relative;
  width: 100%;
  height: 190px;
  overflow: hidden;
}
.award-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.4s ease;
}
.award-card:hover .award-img { transform: scale(1.06); }

.award-trophy {
  position: absolute;
  top: 12px; left: 12px;
  width: 36px; height: 36px;
  border-radius: 50%;
  background: linear-gradient(135deg, #FF5F15, #FBB700);
  color: #fff;
  display: flex; align-items: center; justify-content: center;
  font-size: 0.9rem;
  box-shadow: 0 4px 14px rgba(255,95,21,0.45);
}
.award-year-badge {
  position: absolute;
  top: 12px; right: 12px;
  background: rgba(0,0,0,0.65);
  backdrop-filter: blur(6px);
  color: #FFCC00;
  font-size: 0.72rem;
  font-weight: 800;
  letter-spacing: 0.06em;
  padding: 5px 11px;
  border-radius: 999px;
  line-height: 1;
}

.award-body { padding: 1.1rem 1.25rem 1.35rem; }
.award-org {
  font-size: 0.72rem;
  font-weight: 700;
  color: #FF5F15;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin: 0 0 0.4rem;
  display: flex; align-items: center; gap: 6px;
}
.award-title {
  font-family: 'Poppins', sans-serif;
  font-size: 0.95rem;
  font-weight: 700;
  color: #111;
  margin: 0 0 0.45rem;
  line-height: 1.35;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.award-desc {
  font-size: 0.8rem;
  color: #6b7280;
  line-height: 1.6;
  margin: 0;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

@media (max-width: 600px) {
  .award-card { width: 250px; }
  .award-img-wrap { height: 150px; }
}

@media (prefers-reduced-motion: reduce) {
  .awards-marquee-track { animation: none; }
}

/* ══ TESTIMONIALS ══ */
.testimonials-section {
  padding: 6rem 0 5rem;
  background: var(--bg-secondary, #fafafa);
  overflow: hidden;
}

/* ── Marquee outer: fade edges ── */
.marquee-outer {
  position: relative;
  width: 100%;
  overflow: hidden;
  margin-top: 3rem;
  /* soft fade masks on both sides */
  mask-image: linear-gradient(
    to right,
    transparent 0%,
    #000 10%,
    #000 90%,
    transparent 100%
  );
  -webkit-mask-image: linear-gradient(
    to right,
    transparent 0%,
    #000 10%,
    #000 90%,
    transparent 100%
  );
}

/* ── Scrolling track ── */
.marquee-track {
  display: flex;
  gap: 1.5rem;
  width: max-content;
  animation: marquee-scroll 32s linear infinite;
}
.marquee-track.paused {
  animation-play-state: paused;
}

@keyframes marquee-scroll {
  0%   { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

/* ── Cards ── */
.testimonial-card {
  position: relative;
  flex-shrink: 0;
  width: 320px;
  background: var(--card-bg, #fff);
  border-radius: 20px;
  padding: 2rem;
  border: 1px solid var(--border-color, #e5e7eb);
  box-shadow: 0 2px 16px rgba(0,0,0,0.05);
  transition: box-shadow 0.3s ease, border-color 0.3s ease;
  overflow: hidden;
  cursor: default;
}
.testimonial-card::before {
  content: '';
  position: absolute;
  bottom: 0; left: 0; right: 0;
  height: 3px;
  background: linear-gradient(90deg, #FF5F15, #FBB700, #FFCC00);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.4s ease;
}
.testimonial-card:hover {
  box-shadow: 0 16px 48px rgba(255,95,21,0.12);
  border-color: rgba(255,95,21,0.2);
}
.testimonial-card:hover::before { transform: scaleX(1); }

.quote-mark {
  font-size: 2.2rem;
  color: rgba(255,95,21,0.12);
  margin-bottom: 0.75rem;
  line-height: 1;
}
.testimonial-text {
  font-size: 0.9rem;
  color: var(--text-secondary, #6b7280);
  line-height: 1.75;
  font-style: italic;
  margin-bottom: 1.5rem;
  display: -webkit-box;
  -webkit-line-clamp: 4;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.testimonial-footer {
  display: flex; align-items: center; gap: 1rem;
}
.testimonial-avatar {
  width: 44px; height: 44px;
  background: linear-gradient(135deg, #FF5F15, #FBB700);
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  color: #fff; font-size: 1.3rem;
  flex-shrink: 0;
}
.testimonial-info { display: flex; flex-direction: column; gap: 1px; }
.testimonial-name  { font-weight: 700; color: var(--text-primary, #0f0f0f); font-size: 0.9rem; }
.testimonial-sub   { font-size: 0.78rem; color: #FF5F15; font-weight: 600; }
.testimonial-course{ font-size: 0.72rem; color: var(--text-muted, #9ca3af); }

@media (max-width: 600px) {
  .testimonial-card { width: 270px; }
}

/* ══ CTA ══ */
.cta-section {
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, #1a0000 0%, #3d0000 40%, #1a0000 100%);
  padding: 6rem 0;
}
.cta-glow-1 {
  position: absolute; width: 500px; height: 500px;
  background: radial-gradient(circle, rgba(255,95,21,0.25) 0%, transparent 70%);
  top: -150px; left: -100px;
  pointer-events: none;
}
.cta-glow-2 {
  position: absolute; width: 400px; height: 400px;
  background: radial-gradient(circle, rgba(251,183,0,0.2) 0%, transparent 70%);
  bottom: -100px; right: -100px;
  pointer-events: none;
}
.cta-container { position: relative; z-index: 1; }
.cta-content { text-align: center; }
.cta-title {
  font-family: 'Poppins', sans-serif;
  font-size: clamp(1.8rem, 3.5vw, 2.8rem);
  font-weight: 800;
  color: #fff;
  margin-bottom: 1rem;
  line-height: 1.2;
}
.cta-highlight {
  background: linear-gradient(135deg, #FF5F15, #FFCC00);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
.cta-subtitle {
  color: rgba(255,255,255,0.7);
  font-size: 1.05rem;
  margin-bottom: 2.5rem;
  max-width: 500px;
  margin-left: auto; margin-right: auto;
}
.cta-buttons {
  display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap;
}
.cta-btn {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 0.875rem 1.75rem;
  font-size: 1rem; font-weight: 700;
  border-radius: 999px;
  text-decoration: none;
  transition: all 0.3s cubic-bezier(0.34,1.56,0.64,1);
}
.cta-btn-primary {
  background: linear-gradient(135deg, #FF5F15, #FBB700);
  color: #000;
  box-shadow: 0 8px 28px rgba(255,95,21,0.45);
}
.cta-btn-primary:hover {
  transform: translateY(-3px); box-shadow: 0 14px 40px rgba(255,95,21,0.6);
  text-decoration: none; color: #000;
}
.cta-btn-whatsapp {
  background: #25d366; color: #fff;
  box-shadow: 0 8px 28px rgba(37,211,102,0.4);
}
.cta-btn-whatsapp:hover {
  transform: translateY(-3px); box-shadow: 0 14px 40px rgba(37,211,102,0.55);
  text-decoration: none; color: #fff;
}
.cta-btn-outline {
  background: rgba(255,255,255,0.08);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255,255,255,0.25);
  color: #fff;
}
.cta-btn-outline:hover {
  background: rgba(255,255,255,0.18);
  transform: translateY(-2px);
  text-decoration: none; color: #fff;
}

/* ══ Container ══ */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

/* ══ Responsive ══ */
@media (max-width: 900px) {
  .hero-container {
    grid-template-columns: 1fr;
    text-align: center;
    padding: 7rem 1.5rem 4rem;
  }
  .hero-content { max-width: 100%; }
  .hero-subtitle { max-width: 100%; }
  .hero-buttons { justify-content: center; }
  .hero-stats { justify-content: center; }
  .hero-visual { display: none; }
}

@media (max-width: 600px) {
  .features-grid,
  .courses-grid { grid-template-columns: 1fr; }

  .cta-buttons { flex-direction: column; align-items: center; }
  .cta-btn { width: 100%; max-width: 300px; justify-content: center; }

  .hero-stats { flex-wrap: wrap; gap: 1.25rem; }
}

@media (prefers-reduced-motion: reduce) {
  .feature-card, .course-card, .testimonial-card,
  .btn-hero-primary, .btn-hero-outline,
  .hero-float-card { transition: none; animation: none; }
}
</style>