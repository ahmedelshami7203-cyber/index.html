
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>For Ahmed ❤️</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  overflow-x: hidden;
  background:
    radial-gradient(ellipse at 50% 15%, #65172b 0%, transparent 42%),
    linear-gradient(160deg,#100208,#350817,#17030b);
  color: #ffe5dc;
  font-family: Tahoma, sans-serif;
  text-align: center;
}

#sky {
  position: fixed;
  inset: 0;
  pointer-events: none;
  background-image:
    radial-gradient(2px 2px at 15% 20%,white 50%,transparent),
    radial-gradient(2px 2px at 80% 25%,#ffb8a2 50%,transparent),
    radial-gradient(2px 2px at 40% 70%,white 50%,transparent),
    radial-gradient(2px 2px at 90% 85%,#ffb8a2 50%,transparent);
  background-size: 170px 170px;
  animation: skyGlow 4s infinite alternate;
}

@keyframes skyGlow {
  from {opacity:.4}
  to {opacity:1}
}

.container {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 600px;
  margin: auto;
  padding: 25px 16px 50px;
}

.moon {
  width: 105px;
  height: 105px;
  margin: 20px auto 25px;
  border-radius: 50%;
  background: radial-gradient(circle at 35% 35%,#fff0d5,#e9ad83);
  box-shadow: 0 0 30px #ff9b76,0 0 85px #b42e48;
}

h1 {
  color: #ffc2a9;
  font-family: Georgia,serif;
  font-size: clamp(34px,8vw,46px);
  direction: ltr;
  text-shadow: 0 0 18px #f45c61;
}

.subtitle {
  color: #f6c8bd;
  font-size: 17px;
  line-height: 2;
  margin: 20px 0 30px;
}

input {
  display: block;
  width: 100%;
  max-width: 380px;
  margin: 20px auto;
  padding: 16px;
  border-radius: 40px;
  border: 1px solid #e99a8d;
  background: #260813;
  color: white;
  text-align: center;
  font-size: 17px;
  outline: none;
}

button {
  cursor: pointer;
  font-family: inherit;
}

.enter {
  padding: 14px 45px;
  border: 1px solid #ffb3a0;
  border-radius: 40px;
  color: white;
  background: linear-gradient(120deg,#9d1737,#510c24);
  font-size: 18px;
  box-shadow: 0 0 22px #b42b48;
}

#error {
  color: #ffaaa5;
}

#starsArea {
  display: none;
  padding-top: 15px;
}

.instructions {
  line-height: 2;
  color: #f3c5b8;
}

#stars {
  display: grid;
  grid-template-columns: repeat(3,minmax(0,1fr));
  gap: 20px 8px;
  max-width: 390px;
  margin: 40px auto 20px;
  direction: ltr;
}

.star {
  min-height: 85px;
  border: none;
  background: transparent;
  color: #ffb69b;
  font-size: 42px;
  text-shadow: 0 0 10px #ff514f,0 0 25px #c42a46;
  animation: starFloat 2.5s ease-in-out infinite alternate;
}

.star:nth-child(3n) {
  color: #ffe0a9;
  font-size: 34px;
  animation-delay: .7s;
}

.star:nth-child(2n) {
  font-size: 49px;
  animation-delay: 1s;
}

.star.opened {
  color: #d7a66d;
  text-shadow: 0 0 15px #e5bd80;
  animation: none;
}

@keyframes starFloat {
  from {transform:translateY(4px) scale(.9);opacity:.65}
  to {transform:translateY(-5px) scale(1.12);opacity:1}
}

#counter {
  color: #e9b9a9;
  font-size: 14px;
  margin-top: 25px;
}

/* نافذة الرسالة */

#modal {
  display: none;
  position: fixed;
  inset: 0;
  z-index: 10;
  width: 100%;
  height: 100%;
  padding: 16px;
  background: rgba(12,2,8,.91);
  align-items: center;
  justify-content: center;
  overflow-y: auto;
}

.messageBox {
  width: 100%;
  max-width: 420px;
  max-height: 85vh;
  overflow-y: auto;
  overflow-wrap: anywhere;
  padding: 28px 20px;
  border: 1px solid #b84c62;
  border-radius: 25px;
  background: linear-gradient(145deg,#501323,#210711);
  box-shadow: 0 0 35px #a52a48;
}

.messageTitle {
  color: #ffb7a2;
  font-size: 28px;
}

#messageText {
  color: #ffe5dc;
  font-size: 18px;
  line-height: 2.1;
  white-space: normal;
  overflow-wrap: anywhere;
  word-break: normal;
  text-align: center;
}

.back {
  padding: 13px 28px;
  margin-top: 15px;
  border: 1px solid #ef9b8e;
  border-radius: 30px;
  background: #801832;
  color: white;
  font-size: 16px;
}

.rose {
  position: fixed;
  bottom: 12px;
  font-size: 48px;
  opacity: .8;
  z-index: 0;
  pointer-events: none;
}

.leftRose {left: 5px}
.rightRose {right: 5px}

#ending {
  display: none;
  padding: 35px 5px;
}

.heart {
  font-size: 100px;
  color: #ff4058;
  text-shadow: 0 0 30px red;
  animation: heartbeat 1.2s infinite;
}

@keyframes heartbeat {
  50% {transform:scale(1.2)}
}

.finalText {
  font-size: 20px;
  line-height: 2;
  color: #ffe0d4;
}

@media(max-width:380px) {
  #stars {gap:12px 4px}
  .star {font-size:35px}
  .messageBox {padding:24px 16px}
}
</style>
</head>

<body>

<div id="sky"></div>

<div class="rose leftRose">🌹</div>
<div class="rose rightRose">🌹</div>

<div class="container">

  <div class="moon"></div>

  <div id="login">
    <h1>For Ahmed ♡</h1>

    <p class="subtitle">
      هناك أشياء جميلة تنتظرك ..
      <br>♥
    </p>

    <input
      id="password"
      type="password"
      placeholder="أدخل كلمة السر ..."
    >

    <button class="enter" onclick="login()">
      ♥ دخول
    </button>

    <p id="error"></p>
  </div>

  <div id="starsArea">

    <h1>For My Favorite Person</h1>

    <p class="instructions">
      كل نجمة وراها رسالة ليك ..
      <br>
      اختار نجمة واكتشف اللي جواها ♥
    </p>

    <div id="stars"></div>

    <p id="counter">فتحت 0 من 11 نجمة</p>

  </div>

  <div id="ending">

    <div class="heart">♥</div>

    <h2>أنا وأنت.. لسه لينا حكايات كتير مستنيانا</h2>

    <p class="finalText">
      يا أحمد، أحلى فصول حكايتنا لسه جاية.
      <br>
      ربنا يخليك ليا ونفضل دايمًا مع بعض ♥️
    </p>

    <div style="font-size:35px">🌹 ✨ 🌹</div>

  </div>

</div>

<div id="modal">

  <div class="messageBox">

    <div class="messageTitle">✦ ♥ ✦</div>

    <p id="messageText"></p>

    <button class="back" onclick="closeMessage()">
      ♥ رجوع للنجوم
    </button>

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

let opened = new Set();

function login() {
  const pass = document.getElementById("password").value;

  if (pass === secretPassword) {
    document.getElementById("login").style.display = "none";
    document.getElementById("starsArea").style.display = "block";
    createStars();
  } else {
    document.getElementById("error").innerText =
      "كلمة السر مش صح، حاول تاني ❤️";
  }
}

function createStars() {
  const area = document.getElementById("stars");

  if (area.children.length) return;

  const shapes = ["✦","✧","✶","✴","⋆","✵","★","✷","✹","✧","✦"];

  loveMessages.forEach((message,index) => {
    const star = document.createElement("button");

    star.className = "star";
    star.innerHTML = shapes[index];
    star.setAttribute("aria-label","الرسالة " + (index + 1));

    star.onclick = () => {
      document.getElementById("messageText").innerText = message;
      document.getElementById("modal").style.display = "flex";

      opened.add(index);
      star.classList.add("opened");

      document.getElementById("counter").innerText =
        "فتحت " + opened.size + " من 11 نجمة";
    };

    area.appendChild(star);
  });
}

function closeMessage() {
  document.getElementById("modal").style.display = "none";

  if (opened.size === loveMessages.length) {
    document.getElementById("starsArea").style.display = "none";
    document.getElementById("ending").style.display = "block";
  }
}

document.getElementById("password").addEventListener("keydown", function(e) {
  if (e.key === "Enter") login();
});

</script>

</body>
</html>
