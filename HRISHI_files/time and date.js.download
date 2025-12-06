// CLOCK
function updateClock() {
  const n = new Date();

  const days = ["Sunday","Monday","Tuesday","Wednesday","Thursday","Friday","Saturday"];
  const day = days[n.getDay()];
  const date = n.toLocaleDateString();

  let hours = n.getHours() % 12;
  if (hours === 0) hours = 12;

  let minutes = String(n.getMinutes()).padStart(2, "0");
  let seconds = String(n.getSeconds()).padStart(2, "0");

  const clockEl = document.getElementById("clock");
  if (clockEl) {
    clockEl.textContent = `${day} | ${date} | ${hours}:${minutes}:${seconds}`;
  }
}

setInterval(updateClock, 1000);
updateClock();

// FOOTER YEAR
const yearSpan = document.getElementById("year");
if (yearSpan) {
  yearSpan.textContent = new Date().getFullYear();
}

// FADE-IN ON SCROLL
const revealEls = document.querySelectorAll(".reveal");

if ("IntersectionObserver" in window) {
  const observer = new IntersectionObserver(
    entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add("visible");
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.2 }
  );

  revealEls.forEach(el => observer.observe(el));
} else {
  revealEls.forEach(el => el.classList.add("visible"));
}

// LOADER HIDE ON LOAD
window.addEventListener("load", () => {
  const loader = document.getElementById("loader");
  if (loader) {
    setTimeout(() => loader.classList.add("hide"), 700);
  }
});

// HOVER SOUND
const hoverSound = document.getElementById("hover-sound");

function playHoverSound() {
  if (!hoverSound) return;
  hoverSound.currentTime = 0;
  hoverSound.play().catch(() => {
    // ignore autoplay errors
  });
}

// add hover sound to nav links and icons
const hoverTargets = document.querySelectorAll(
  ".nav-link, .social-icons a, .details-btn"
);

hoverTargets.forEach(el => {
  el.addEventListener("mouseenter", playHoverSound);
});

// WORKOUT MODAL
const modal = document.getElementById("workout-modal");
const modalTitle = document.getElementById("modal-title");
const modalText = document.getElementById("modal-text");
const modalClose = document.getElementById("modal-close");

if (modal && modalTitle && modalText && modalClose) {
  document.querySelectorAll(".details-btn").forEach(btn => {
    btn.addEventListener("click", e => {
      const card = e.target.closest(".workout-item");
      if (!card) return;
      const title = card.getAttribute("data-modal-title") || "Workout";
      const text =
        card.getAttribute("data-modal-text") ||
        "Focus on good form, breathing, and controlled movement.";
      modalTitle.textContent = title;
      modalText.textContent = text;
      modal.classList.add("show");
    });
  });

  modalClose.addEventListener("click", () => {
    modal.classList.remove("show");
  });

  modal.addEventListener("click", e => {
    if (e.target === modal) {
      modal.classList.remove("show");
    }
  });
}

// WORKOUT TIMER
let timerSeconds = 0;
let timerInterval = null;

const timerDisplay = document.getElementById("timer-display");
const timerToggle = document.getElementById("timer-toggle");
const timerReset = document.getElementById("timer-reset");

function renderTimer() {
  if (!timerDisplay) return;
  const mins = String(Math.floor(timerSeconds / 60)).padStart(2, "0");
  const secs = String(timerSeconds % 60).padStart(2, "0");
  timerDisplay.textContent = `${mins}:${secs}`;
}

if (timerToggle && timerReset) {
  timerToggle.addEventListener("click", () => {
    if (timerInterval) {
      // pause
      clearInterval(timerInterval);
      timerInterval = null;
      timerToggle.textContent = "Start";
    } else {
      // start
      timerInterval = setInterval(() => {
        timerSeconds++;
        renderTimer();
      }, 1000);
      timerToggle.textContent = "Pause";
    }
  });

  timerReset.addEventListener("click", () => {
    timerSeconds = 0;
    renderTimer();
    if (timerInterval) {
      clearInterval(timerInterval);
      timerInterval = null;
      timerToggle.textContent = "Start";
    }
  });

  renderTimer();
}

// BMI CALCULATOR
const bmiBtn = document.getElementById("bmi-calc");
const bmiWeight = document.getElementById("bmi-weight");
const bmiHeight = document.getElementById("bmi-height");
const bmiResult = document.getElementById("bmi-result");

if (bmiBtn && bmiWeight && bmiHeight && bmiResult) {
  bmiBtn.addEventListener("click", () => {
    const w = parseFloat(bmiWeight.value);
    const hCm = parseFloat(bmiHeight.value);

    if (!w || !hCm || w <= 0 || hCm <= 0) {
      bmiResult.textContent = "Please enter a valid weight and height.";
      return;
    }

    const hM = hCm / 100;
    const bmi = w / (hM * hM);
    const rounded = bmi.toFixed(1);

    let category = "";
    if (bmi < 18.5) category = "Underweight";
    else if (bmi < 25) category = "Normal weight";
    else if (bmi < 30) category = "Overweight";
    else category = "Obese";

    bmiResult.textContent = `BMI: ${rounded} — ${category}`;
  });
}
