# Behind the Code: Features and Lessons Learned

This JavaScript code snippet organizes interactive and UI-enhancing features for a modern, responsive book website. Here’s a breakdown of each component and the concepts you can learn from studying or adapting this code:

## 1. Search and Login Modal Controls

**Functionality:** Adds and removes CSS classes to show or hide the search and login modals upon button clicks.

**Learning Points:**
- Efficient DOM selection with `getElementById`.
- Event-driven UI toggle logic.
- Accessibility consideration by letting users close overlays easily.

## 2. Shadow Header on Scroll

**Functionality:** Toggles a shadow class on the header when the page scrolls past a set point, enhancing the navigation’s visibility.

**Learning Points:**
- Window scroll events for visual feedback.
- Dynamic class management via JavaScript for real-time UI effects.

## 3. Swiper.js Carousels

**Home, Featured, New, and Testimonial Swipers:** Feature-rich carousels/sliders for displaying book highlights, featured content, new arrivals, and testimonials.

**Learning Points:**
- Integrating and configuring third-party libraries (Swiper.js):
  - Looping, autoplay, responsive breakpoints, navigation controls, center-slide options.
- Responsive design through widget configuration.

## 4. Scroll-Activated UI Features

- **Show Scroll Up Button:** Displays a "scroll to top" button after scrolling a certain distance.
- **Scroll Sections Active Link:** Highlights navigation menu links according to the current section in view (single-page navigation).

**Learning Points:**
- Using scroll position to trigger UI updates.
- Improving navigation context on single-page sites.
- Working with DOM APIs and `querySelectorAll` for section-based navigation.

## 5. Dark/Light Theme Toggle with Persistence

**Functionality:** Allows users to switch between dark and light themes, saving preferences to `localStorage`.

**Learning Points:**
- Theme toggling using `classList` and custom icons.
- Saving and retrieving user preferences for persistent state across sessions.
- Using `localStorage` for front-end feature persistence.

## 6. ScrollReveal Animations

**Functionality:** Animates sections into view as the user scrolls, making the site feel more dynamic and engaging.

**Learning Points:**
- Integrating and customizing ScrollReveal for entrance animations.
- Animating different UI elements with delay, origin, distance, and staggered intervals for better visual storytelling.

## 7. Clean, Structured, and Maintainable Code

- **Modular Approach:** Features are grouped logically and separated by clear comments.
- **Progressive Enhancement:** Visual and interactive upgrades work on a baseline experience and enhance it without breaking core functionality if JavaScript is disabled.

---

## What You Can Learn

| Feature                 | Concepts & Skills Gained                                   |
|-------------------------|-----------------------------------------------------------|
| Modals & Dynamic Visibility | Event listeners, toggling classes, modal UX patterns      |
| Scroll-Based Effects     | Window events, visual cues, class logic                    |
| Carousels with Swiper.js | Third-party library use, responsive UI, configuration     |
| Navigation Highlighting  | Single-page navigation context, DOM API proficiency        |
| Theming & Persistence    | Theme switching logic, localStorage, user preference save  |
| Animated Reveals        | ScrollReveal basics, enhancing interactivity/engagement    |
| Code Organization       | Readability, maintainability, feature segmentation         |

---

**By exploring this code, you’ll strengthen your understanding of modern JavaScript UI patterns, integration of popular libraries, and how to craft engaging, responsive, and user-friendly single-page interfaces.**

Full JavaScript Code Snippet:

```
/*=============== SEARCH ===============*/
const searchButton = document.getElementById('search-button'),
      searchClose = document.getElementById('search-close'),
      searchContent = document.getElementById('search-content')

if(searchButton){
    searchButton.addEventListener('click', () => {
        searchContent.classList.add('show-search')
    })
}

if(searchClose){
    searchClose.addEventListener('click', () => {
        searchContent.classList.remove('show-search')
    })
}

/*=============== LOGIN ===============*/
const loginButton = document.getElementById('login-button'),
      loginClose = document.getElementById('login-close'),
      loginContent = document.getElementById('login-content')

if(loginButton){
    loginButton.addEventListener('click', () => {
        loginContent.classList.add('show-login')
    })
}

if(loginClose){
    loginClose.addEventListener('click', () => {
        loginContent.classList.remove('show-login')
    })
}

/*=============== ADD SHADOW HEADER ===============*/
const shadowHeader = () => {
    const header = document.getElementById('header')

    this.scrollY >= 50 
        ? header.classList.add('shadow-header') 
        : header.classList.remove('shadow-header')
}
window.addEventListener('scroll', shadowHeader)

/*=============== HOME SWIPER ===============*/
let swiperHome = new Swiper('.home__swiper', {
    loop: true,
    spaceBetween: -24,
    grabCursor: true,
    slidesPerView: 'auto',
    centeredSlides: true,

    autoplay: {
        delay: 3000,
        disableOnInteraction: false,
    },

    breakpoints: {
        1220: {
            spaceBetween: -32,
        },
    },
})

/*=============== FEATURED SWIPER ===============*/
let swiperFeatured = new Swiper(".featured__swiper", {
    slidesPerView: 1,
    spaceBetween: 20,
    loop: true,
    navigation: {
      nextEl: ".swiper-button-next",
      prevEl: ".swiper-button-prev",
    },
    breakpoints: {
      450: {
        slidesPerView: 2,
      },
      768: {
        slidesPerView: 3,
      },
      1024: {
        slidesPerView: 4,
      },
    },
})

/*=============== NEW SWIPER ===============*/
let swiperNew = new Swiper('.new__swiper', {
    loop: true,
    spaceBetween: 16,
    slidesPerView: 'auto',

    breakpoints: {
        1150: {
            slidesPerView: 3,
        }
    }
})

/*=============== TESTIMONIAL SWIPER ===============*/
let swipertestimonial = new Swiper('.testimonial__swiper', {
    loop: true,
    spaceBetween: 16,
    grabCursor: true,
    slidesPerView: 'auto',
    centeredSlides: 'auto',
    breakpoints: {
       1150: {
          slidesPerView: 3,
          centeredSlides: false,
       }
    }
})

/*=============== SHOW SCROLL UP ===============*/ 
const scrollup = () => {
    const scrollUp = document.getElementById('scroll-up')
    this.scrollY >= 350 
        ? scrollUp.classList.add('show-scroll') 
        : scrollUp.classList.remove('show-scroll')
}
window.addEventListener('scroll', scrollup)

/*=============== SCROLL SECTIONS ACTIVE LINK ===============*/
const sections = document.querySelectorAll('section[id]')

const scrollActive = () =>{
    const scrollDown = window.pageYOffset;

    sections.forEach(current =>{
        const sectionHeight = current.offsetHeight,
              sectionTop = current.offsetTop - 58,
              sectionId = current.getAttribute('id'),
              sectionsClass = document.querySelector('.nav__menu a[href*=' + sectionId + ']')

        if(scrollDown > sectionTop && scrollDown <= sectionTop + sectionHeight){
            sectionsClass.classList.add('active-link')
        } else {
            sectionsClass.classList.remove('active-link')
        }
    })
} 
window.addEventListener('scroll', scrollActive)

/*=============== DARK LIGHT THEME ===============*/ 
const themeButton = document.getElementById('theme-button')
const darkTheme = 'dark-theme'
const iconTheme = 'ri-sun-line'

const selectedTheme = localStorage.getItem('selected-theme')
const selectedIcon = localStorage.getItem('selected-icon')

const getCurrentTheme = () => document.body.classList.contains(darkTheme) ? 'dark' : 'light'
const getCurrentIcon = () => themeButton.classList.contains(iconTheme) ? 'ri-moon-line' : 'bx bx-sun'

if (selectedTheme) {
    document.body.classList[selectedTheme === 'dark' ? 'add' : 'remove'](darkTheme)
    themeButton.classList[selectedIcon === 'ri-moon-line' ? 'add' : 'remove'](iconTheme)
}

themeButton.addEventListener('click', () => {
    document.body.classList.toggle(darkTheme)
    themeButton.classList.toggle(iconTheme)
    localStorage.setItem('selected-theme', getCurrentTheme())
    localStorage.setItem('selected-icon', getCurrentIcon())
})

/*=============== SCROLL REVEAL ANIMATION ===============*/
const sr = ScrollReveal({  
    origin: 'top',
    distance: '60px',
    duration: 2800,
    delay: 400,
    // reset: true
})

sr.reveal(`.home__data , .featured__container, .new__container, .join__data, .testimonial__container, .footer__container`)
sr.reveal(`.home__images`, {delay:600})
sr.reveal(`.services__card`, {interval: 100})
sr.reveal(`.discount__data`, {origin: 'left'})
sr.reveal(`.discount__images`, {origin: 'right'})
```