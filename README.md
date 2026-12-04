# tnpsc-tamil-academy

<!DOCTYPE html>
<html lang="ta">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>TNPSC Tamil Academy | கல்வி உங்கள் வெற்றி</title>

<style>
* {
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f7fc;
  color: #172554;
}

header {
  background: #102b58;
  color: white;
  padding: 18px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 15px;
}

.logo {
  font-size: 21px;
  font-weight: bold;
}

nav {
  display: flex;
  flex-wrap: wrap;
  gap: 18px;
}

nav a {
  color: white;
  text-decoration: none;
  font-size: 14px;
}

nav a:hover {
  color: #ffd166;
}

.hero {
  padding: 75px 20px;
  text-align: center;
  background: linear-gradient(135deg,#102b58,#2464a8);
  color: white;
}

.hero h1 {
  font-size: clamp(28px,5vw,44px);
}

.hero p {
  font-size: 17px;
  line-height: 1.7;
}

.btn {
  display: inline-block;
  background: #f6bd45;
  color: #14294c;
  padding: 13px 22px;
  border: none;
  border-radius: 8px;
  text-decoration: none;
  font-weight: bold;
  cursor: pointer;
  margin-top: 12px;
}

.container {
  max-width: 1100px;
  margin: auto;
  padding: 45px 20px;
}

.heading {
  text-align: center;
  margin-bottom: 30px;
}

.heading h2 {
  font-size: 28px;
}

.cards {
  display: grid;
  grid-template-columns:
  repeat(auto-fit,minmax(220px,1fr));
  gap: 20px;
}

.card {
  background: white;
  border-radius: 14px;
  padding: 25px;
  box-shadow: 0 4px 15px #dce3ef;
  transition: .2s;
}

.card:hover {
  transform: translateY(-5px);
}

.card h3 {
  color: #174c91;
}

.card p {
  line-height: 1.7;
  color: #53627b;
}

.search {
  display: block;
  width: 100%;
  max-width: 500px;
  margin: 0 auto 25px;
  padding: 14px;
  border: 1px solid #ccd5e4;
  border-radius: 9px;
  font-size: 16px;
}

.quiz {
  max-width: 650px;
  margin: auto;
  text-align: center;
}

.quiz button {
  display: block;
  width: 100%;
  padding: 13px;
  margin: 10px 0;
  border: 1px solid #d2dbea;
  border-radius: 8px;
  background: white;
  cursor: pointer;
  font-size: 16px;
}

.quiz button:hover {
  background: #e7f0ff;
}

footer {
  background: #102b58;
  color: white;
  text-align: center;
  padding: 30px 15px;
}

.dark {
  background: #101827;
  color: white;
}

.dark .card,
.dark .quiz button {
  background: #202e43;
  color: white;
}

.dark .card p {
  color: #d0d9e8;
}

.dark .heading h2 {
  color: white;
}

@media(max-width:600px) {
  header {
    justify-content: center;
    text-align: center;
  }

  nav {
    justify-content: center;
    gap: 12px;
  }

  .hero {
    padding: 50px 15px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">🎓 TNPSC தமிழ் அகாடமி</div>

  <nav>
    <a href="#home">முகப்பு</a>
    <a href="#courses">பாடங்கள்</a>
    <a href="#quiz">Quiz</a>
    <a href="#about">எங்களைப் பற்றி</a>
  </nav>

  <button class="btn" onclick="toggleTheme()">
    🌙 Theme
  </button>
</header>

<section class="hero" id="home">
  <h1>உங்கள் வெற்றிப் பயணம் இங்கே தொடங்குகிறது!</h1>

  <p>
    TNPSC தேர்வுக்கான பாடங்கள்,
    பொது அறிவு மற்றும் தினசரி வினாடி வினா.
  </p>

  <a href="#courses" class="btn">
    பாடங்களைப் படிக்க தொடங்குங்கள்
  </a>
</section>

<section class="container" id="courses">

  <div class="heading">
    <h2>📚 நமது பாடப்பிரிவுகள்</h2>
    <p>உங்கள் தேர்வுக்குத் தேவையான அடிப்படைப் பாடங்கள்</p>
  </div>

  <input
    class="search"
    id="search"
    placeholder="பாடத்தைத் தேடுங்கள்..."
    oninput="searchCourses()"
  >

  <div class="cards" id="courseCards">

    <div class="card">
      <h3>🏛️ வரலாறு</h3>
      <p>இந்திய மற்றும் தமிழ்நாடு வரலாறு.</p>
    </div>

    <div class="card">
      <h3>🔬 அறிவியல்</h3>
      <p>இயற்பியல், வேதியியல், உயிரியல்.</p>
    </div>

    <div class="card">
      <h3>🌍 புவியியல்</h3>
      <p>இந்திய மற்றும் உலக புவியியல்.</p>
    </div>

    <div class="card">
      <h3>⚖️ அரசியல்</h3>
      <p>இந்திய அரசியலமைப்பு மற்றும் குடிமையியல்.</p>
    </div>

    <div class="card">
      <h3>📖 தமிழ்</h3>
      <p>தமிழ் இலக்கணம் மற்றும் இலக்கியம்.</p>
    </div>

    <div class="card">
      <h3>🧠 பொது அறிவு</h3>
      <p>முக்கிய பொது அறிவுத் தகவல்கள்.</p>
    </div>

    <div class="card">
      <h3>📝 Group 4</h3>
      <p>TNPSC Group 4 தேர்வுக்கான தயாரிப்பு.</p>
    </div>

    <div class="card">
      <h3>📚 Group 2</h3>
      <p>TNPSC Group 2 தேர்வுக்கான தயாரிப்பு.</p>
    </div>

  </div>
</section>

<section class="container" id="quiz">

  <div class="heading">
    <h2>🧠 தினசரி Quiz</h2>
    <p>உங்கள் அறிவை நீங்களே சோதித்துப் பாருங்கள்!</p>
  </div>

  <div class="card quiz">
    <h3 id="question"></h3>
    <div id="options"></div>
    <p id="result"></p>
    <p id="score"></p>

    <button class="btn" id="next"
      onclick="nextQuestion()" hidden>
      அடுத்த கேள்வி
    </button>
  </div>

</section>

<section class="container" id="about">
  <div class="card">
    <h2>எங்களைப் பற்றி</h2>
    <p>
      TNPSC தமிழ் அகாடமி என்பது
      மாணவர்களின் கல்வி மற்றும்
      தேர்வுத் தயாரிப்புக்கு உதவும்
      நோக்கத்துடன் உருவாக்கப்பட்ட
      கல்வி Website ஆகும்.
    </p>
  </div>
</section>

<footer>
  <h3>🎓 TNPSC தமிழ் அகாடமி</h3>
  <p>கல்வியே சிறந்த செல்வம்</p>
  <p>© 2026 TNPSC Tamil Academy</p>
</footer>

<script>

function toggleTheme() {
  document.body.classList.toggle("dark");
}

function searchCourses() {
  const value =
    document.getElementById("search").value.toLowerCase();

  document.querySelectorAll("#courseCards .card")
    .forEach(card => {
      card.style.display =
        card.innerText.toLowerCase().includes(value)
        ? "block" : "none";
    });
}

const questions = [
  {
    q: "இந்திய அரசியலமைப்பு எப்போது அமலுக்கு வந்தது?",
    a: ["1947", "1950", "1952", "1949"],
    c: 1
  },
  {
    q: "தமிழ்நாட்டின் தலைநகரம் எது?",
    a: ["மதுரை", "கோவை", "சென்னை", "திருச்சி"],
    c: 2
  },
  {
    q: "இந்தியாவின் தேசிய விலங்கு எது?",
    a: ["புலி", "சிங்கம்", "யானை", "மான்"],
    c: 0
  },
  {
    q: "தாவரங்கள் உணவு தயாரிக்கும் முறை எது?",
    a: ["சுவாசம்", "ஒளிச்சேர்க்கை", "ஆவியாதல்", "வடிகட்டுதல்"],
    c: 1
  },
  {
    q: "இந்தியாவின் முதல் குடியரசுத் தலைவர் யார்?",
    a: ["நேரு", "ராஜேந்திர பிரசாத்", "காந்தி", "அப்துல் கலாம்"],
    c: 1
  }
];

let current = 0;
let marks = 0;
let answered = false;

function showQuestion() {
  answered = false;

  const q = questions[current];

  document.getElementById("question").innerText =
    (current + 1) + ". " + q.q;

  document.getElementById("result").innerText = "";
  document.getElementById("score").innerText = "";

  document.getElementById("next").hidden = true;

  const options = document.getElementById("options");
  options.replaceChildren();

  q.a.forEach((answer, index) => {
    const btn = document.createElement("button");
    btn.innerText = answer;
    btn.onclick = () => checkAnswer(index);
    options.appendChild(btn);
  });
}

function checkAnswer(index) {
  if (answered) return;

  answered = true;

  if (index === questions[current].c) {
    marks++;
    document.getElementById("result").innerText =
      "சரியான பதில்! 🎉";
  } else {
    document.getElementById("result").innerText =
      "தவறான பதில். சரியான பதில்: " +
      questions[current].a[questions[current].c];
  }

  document.querySelectorAll("#options button")
    .forEach(btn => btn.disabled = true);

  document.getElementById("next").hidden = false;
}

function nextQuestion() {
  current++;

  if (current < questions.length) {
    showQuestion();
  } else {
    document.getElementById("question").innerText =
      "Quiz முடிந்தது!";

    document.getElementById("options").replaceChildren();

    document.getElementById("result").innerText =
      "உங்கள் மதிப்பெண்: " + marks + " / " +
      questions.length;

    const next = document.getElementById("next");
    next.innerText = "மீண்டும் முயற்சி";
    next.onclick = () => {
      current = 0;
      marks = 0;
      next.innerText = "அடுத்த கேள்வி";
      next.onclick = nextQuestion;
      showQuestion();
    };
  }
}

showQuestion();

</script>

</body>
</html>
