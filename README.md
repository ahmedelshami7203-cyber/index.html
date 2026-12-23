
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Ahmed ♥</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: Tahoma, Arial, sans-serif;
  background: radial-gradient(circle at top, #501326, #190914 55%, #08050c);
  color: #fff1e8;
  min-height: 100vh;
  overflow-x: hidden;
  text-align: center;
}

.screen {
  min-height: 100vh;
  width: 100%;
  display: none;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 25px 16px;
  position: relative;
  text-align: center;
}

.screen.active {
  display: flex;
}

.content {
  position: relative;
  z-index: 2;
  width: 100%;
  max-width: 550px;
  margin: auto;
  text-align: center;
}

h1 {
  color: #f5d6a5;
  font-size: 34px;
  margin: 15px 0;
  text-shadow: 0 0 20px #ffb45c;
  text-align: center;
}

p {
  line-height: 2;
  font-size: 19px;
  text-align: center;
}

button {
  border: 1px solid #e8b978;
  background: linear-gradient(135deg, #8b1e39, #4b1028);
  color: white;
  border-radius: 30px;
  padding: 13px 30px;
  font-size: 17px;
  cursor: pointer;
  margin-top: 20px;
  box-shadow: 0 0 18px #b94a65;
}

input {
  background: #fff8f2;
  border: 1px solid #e9bd86;
  border-radius: 25px;
  padding: 13px;
  text-align: center;
  font-size: 17px;
  width: 230px;
  margin-top: 20px;
  outline: none;
}

.rose {
  font-size: 40px;
  margin: 15px;
  filter: drop-shadow(0 0 12px #ff496c);
}

.moon {
  font-size: 75px;
  filter: drop-shadow(0 0 25px #ffe3a1);
  margin: 15px;
}

.stars-bg {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}

.twinkle {
  position: absolute;
  color: #ffe5a6;
  animation: twinkle 2s infinite alternate;
  text-shadow: 0 0 12px #fff, 0 0 25px #ffbd62;
}

@keyframes twinkle {
  from { opacity: .25; transform: scale(.7); }
  to { opacity: 1; transform: scale(1.3); }
}

/* النجوم والكوكب */

.orbit-area {
  width: min(90vw, 390px);
  height: min(90vw, 390px);
  position: relative;
  margin: 15px auto 25px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.planet {
  width: 125px;
  height: 125px;
  border-radius: 50%;
  background: radial-gradient(circle at 30% 25%, #f9c3a0, #a63d58 40%, #421329 75%);
  box-shadow: 0 0 25px #ff9a9a, 0 0 65px #b52e59;
  position: relative;
  z-index: 2;
}

.planet::after {
  content: "";
  position: absolute;
  width: 175px;
  height: 48px;
  border: 3px solid #f2c77d;
  border-radius: 50%;
  left: -28px;
  top: 39px;
  transform: rotate(-25deg);
  box-shadow: 0 0 15px #ffcb78;
}

.orbit {
  position: absolute;
  width: 260px;
  height: 260px;
  border: 1px solid rgba(255, 210, 145, .4);
  border-radius: 50%;
  animation: rotate 18s linear infinite;
}

.orbit.two {
  width: 340px;
  height: 340px;
  animation-duration: 27s;
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.star {
  position: absolute;
  width: 48px;
  height: 48px;
  border: 1px solid #ffe2a2;
  border-radius: 50%;
  background: radial-gradient(circle, #fff5ce, #d9a74e 55%, #783044);
  color: #451326;
  font-size: 23px;
  font-weight: bold;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  box-shadow: 0 0 12px #ffdf91, 0 0 28px #f5a94f;
  animation: starGlow 2s infinite alternate;
  z-index: 4;
}

.star.opened {
  background: linear-gradient(135deg, #f6d9a0, #fff);
  box-shadow: 0 0 20px white, 0 0 35px #ffce78;
}

@keyframes starGlow {
  from { filter: brightness(.8); }
  to { filter: brightness(1.5); }
}

/* نافذة الرسائل */

.modal {
  position: fixed;
  inset: 0;
  background: rgba(5, 2, 8, .88);
  display: none;
  align-items: center;
  justify-content: center;
  padding: 18px;
  z-index: 10;
}

.modal.show {
  display: flex;
}

.message-box {
  background: linear-gradient(145deg, #5c1932, #220d1b);
  border: 1px solid #e8bb7b;
  border-radius: 25px;
  padding: 30px 22px;
  width: 100%;
  max-width: 420px;
  max-height: 85vh;
  overflow-y: auto;
  box-shadow: 0 0 35px #bd536d;
  margin: auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  direction: rtl;
}

.message-box h2 {
  color: #ffdb9f;
  margin-bottom: 18px;
  font-size: 25px;
  text-align: center;
  width: 100%;
}

#messageText {
  display: block;
  width: 100%;
  font-size: 20px;
  line-height: 2.2;
  text-align: center !important;
  direction: rtl;
  unicode-bidi: plaintext;
  margin: 0 auto;
  padding: 0;
  overflow-wrap: break-word;
}
/* فيديو النهاية */

#finalPhoto {
  display: block;
  width: 85%;
  max-width: 290px;
  max-height: 32vh;
  height: auto;
  object-fit: contain;
  border-radius: 20px;
  border: 2px solid #e9bd86;
  box-shadow: 0 0 25px #e9a2a7, 0 0 50px #a72b50;
  margin: 18px auto;
  background: #08050c;
}

/* رسالة النهاية */

#ending .content {
  max-width: 480px;
  text-align: center;
}

.final-message {
  width: 100%;
  background: rgba(92, 25, 50, .65);
  border: 1px solid rgba(255, 218, 167, .5);
  border-radius: 22px;
  padding: 25px 20px;
  line-height: 2.3;
  font-size: 20px;
  margin: 18px auto;
  text-align: center !important;
  direction: rtl;
  box-shadow: 0 0 20px rgba(189, 83, 109, .3);
  overflow-wrap: anywhere;
}

.final-message strong {
  color: #ffdb9f;
  font-size: 24px;
}

.heart {
  font-size: 45px;
  animation: heartbeat 1.2s infinite;
  margin-top: 8px;
}

@keyframes heartbeat {
  50% { transform: scale(1.2); }
}

.small {
  color: #f2c9bc;
  font-size: 15px;
  margin-top: 12px;
  text-align: center;
}

@media (max-width: 400px) {
  h1 { font-size: 29px; }
  .message-box p { font-size: 19px; }
  .final-message { font-size: 18px; }
  #finalPhoto { max-width: 250px; }
}
</style>
</head>

<body>

<div class="stars-bg" id="backgroundStars"></div>

<!-- شاشة البداية -->

<section class="screen active" id="welcome">
  <div class="content">
    <div class="rose">🌹</div>
    <div class="moon">🌙</div>
    <h1>For Ahmed</h1>
    <p>هناك أشياء جميلة تنتظرك ..</p>
    <p>وهناك قلب يحبك أكثر مما تتخيل ♥</p>
    <input type="password" id="password" placeholder="اكتب كلمة السر">
    <br>
    <button onclick="login()">افتح رسالتك ♥</button>
    <p id="error" class="small"></p>
  </div>
</section>

<!-- شاشة النجوم -->

<section class="screen" id="universe">
  <div class="content">
    <h1>عالمي أنت ♥</h1>
    <p>كل نجمة هنا جواها رسالة ليك ..</p>
    <p class="small">افتح كل النجوم واكتشف المفاجأة ✨</p>

    <div class="orbit-area" id="orbitArea">
      <div class="orbit"></div>
      <div class="orbit two"></div>
      <div class="planet"></div>
    </div>

    <p id="progress">فتحت 0 من 11 نجمة ✨</p>

    <button id="endingButton" style="display:none" onclick="showEnding()">
      افتح آخر مفاجأة ♥
    </button>
  </div>
</section>

<!-- شاشة النهاية: فيديو واحد فقط -->

<section class="screen" id="ending">
  <div class="content">

    <h1>Our Forever ♥</h1>

    <video id="finalPhoto" controls playsinline preload="metadata">
      <source src="bcbe3591ca6035376d3735a4d81c4c4e.mp4" type="video/mp4">
      متصفحك لا يدعم تشغيل الفيديو.
    </video>

    <p>وأخيرًا وصلت لآخر نجمة ..</p>

    <div class="final-message">
      نفسي لما تبص للنجوم دي وتقرأ اللي فيها تعرف أنا قد إيه بحبك وهتفضل أنت دايمًا اختياري الأول والأخير.

      <br><br>

      وفي آخر الحكاية مش عايزة غير إننا نكون وصلنا سوا وإيدينا في إيد بعض 🫂

      <br><br>

      <strong>بعشقك ♥️</strong>
    </div>

    <div class="heart">♥️</div>
    <p>Forever & Always</p>

  </div>
</section>

<!-- نافذة الرسائل -->

<div class="modal" id="messageModal">
  <div class="message-box">
    <h2 id="messageTitle">رسالة ليك ♥</h2>
    <p id="messageText"></p>
    <button onclick="closeMessage()">رجوع للنجوم ✨</button>
  </div>
</div>

<script>

const secretPassword = "بحبك ♥️";

const loveMessages = [
"عارفة إني مش بقولك كده على طول، ويمكن باجي عليك كتير، بس أنا شايفة قد إيه بتتعب وبتحاول رغم كل الضغوطات، وفخورة بيك جدًا ♥️",

"عايزاك تبقى عارف إنك مش مضطر تشيل كل حاجة لوحدك، أنا معاك وجنبك عشان تسند عليا وأتسند عليك، وأنا معاك في الحلوة والمرة ♥️",

"واثقة فيك أوي وعارفة إنك قدها وقدود يا روح قلبي، ولسه شايفة فيك المعافرة اللي بتعافرها عشاني من أول يوم عرفتني فيه، وعمري ما هنسى أبدًا كل حاجة بتعملها عشاني ♥️",

"نفسي ترتاح وتاخد نفسك، مش كل حاجة لازم النهارده، واحدة واحدة، وصدقني ربنا مفيش أكرم منه، وبكرة هتقول روضة كانت بتقولي ♥️",

"نفسي أقدر أخفف عنك وأشيل لو جزء صغير من كل اللي شايله جواك ♥️",

"مهما الدنيا ضغطت عليك افتكر إني بدعيلك في كل لحظة وكل ثانية ♥️",

"أنا فخورة بيك أوي، مش عشان اللي بتعمله، فخورة إن معايا شخص صبور وبيعافر ويحاول كل يوم عشانا ♥️",

"نفسي ييجي اليوم اللي نبص فيه ورا ونفتكر كل التعب ده ونقول الحمد لله إننا عديناه ووصلنا سوا ♥️",

"مستنية اليوم اللي ترجع فيه من يوم طويل وأكون أنا بيتك وراحتك، ونفضل الأمان والسند لبعض ♥️",

"أنا مش مستنية منك تبقى مثالي، أنا بحبك زي ما أنت، في قوتك وتعبك وأيامك الحلوة والصعبة. بتمنى من كل قلبي ربنا يقويك، وما يغيرش قلبك ولا جدعنتك، ويحبب فيك خلقه، ونفضل دايمًا مع بعض ♥️",

"لما تتعب من الدنيا افتكر إن فيه حد نفسه يكون سبب في راحتك وابتسامتك، مش سبب في تعبك، بس بحبك ♥️"
];

const openedStars = new Set();

function login() {
  const value = document.getElementById("password").value;

  if (value === secretPassword) {
    showScreen("universe");
  } else {
    document.getElementById("error").innerText =
      "الكلمة مش صح، جرب تاني يا حبيبي ♥";
  }
}

function showScreen(id) {
  document.querySelectorAll(".screen").forEach(s => {
    s.classList.remove("active");
  });

  document.getElementById(id).classList.add("active");

  window.scrollTo(0, 0);
}

function createStars() {
  const area = document.getElementById("orbitArea");

  const positions = [
    [50, 1], [82, 10], [93, 43], [83, 79],
    [50, 91], [14, 79], [2, 44], [15, 10],
    [34, 23], [70, 25], [69, 67]
  ];

  const symbols = ["✦", "✧", "✶", "✴", "⋆", "✵", "★", "✷", "✹", "✧", "✦"];

  positions.forEach((pos, i) => {
    const star = document.createElement("button");

    star.className = "star";
    star.innerText = symbols[i];
    star.style.left = pos[0] + "%";
    star.style.top = pos[1] + "%";
    star.style.transform = "translate(-50%, -50%)";
    star.style.animationDelay = (i * .2) + "s";

    star.onclick = () => openMessage(i, star);

    area.appendChild(star);
  });
}

function openMessage(index, star) {
  document.getElementById("messageTitle").innerText =
    "النجمة رقم " + (index + 1) + " ♥";

  document.getElementById("messageText").innerText =
    loveMessages[index];

  document.getElementById("messageModal").classList.add("show");

  openedStars.add(index);
  star.classList.add("opened");

  document.getElementById("progress").innerText =
    "فتحت " + openedStars.size + " من 11 نجمة ✨";

  if (openedStars.size === 11) {
    document.getElementById("endingButton").style.display = "inline-block";
  }
}

function closeMessage() {
  document.getElementById("messageModal").classList.remove("show");
}

function showEnding() {
  showScreen("ending");
}

function createBackgroundStars() {
  const bg = document.getElementById("backgroundStars");

  for (let i = 0; i < 65; i++) {
    const star = document.createElement("span");

    star.className = "twinkle";
    star.innerText = ["✦", "·", "✧", "⋆"][i % 4];
    star.style.left = Math.random() * 100 + "%";
    star.style.top = Math.random() * 100 + "%";
    star.style.fontSize = (8 + Math.random() * 14) + "px";
    star.style.animationDelay = Math.random() * 3 + "s";

    bg.appendChild(star);
  }
}

createStars();
createBackgroundStars();

</script>

</body>
</html>
