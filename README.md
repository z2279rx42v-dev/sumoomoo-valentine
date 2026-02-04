<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>For Summiah ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <style>
    body {
      margin: 0;
      font-family: "Comic Sans MS", "Segoe UI", sans-serif;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      overflow: hidden;
      display: flex;
      align-items: center;
      justify-content: center;
      height: 100vh;
      text-align: center;
    }

    .card {
      background: white;
      padding: 30px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      max-width: 360px;
      width: 90%;
      animation: popIn 0.6s ease;
      z-index: 2;
    }

    h1 { color: #ff4d6d; }
    p { font-size: 1.1rem; }

    button {
      border: none;
      padding: 12px 20px;
      border-radius: 30px;
      font-size: 1rem;
      cursor: pointer;
      margin: 10px;
      transition: transform 0.2s;
    }

    button:hover { transform: scale(1.08); }

    .yes { background: #ff4d6d; color: white; }
    .no { background: #ccc; color: #333; position: relative; }
    .hidden { display: none; }

    @keyframes popIn {
      from { transform: scale(0.8); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }

    /* Floating hearts */
    .heart {
      position: absolute;
      bottom: -20px;
      font-size: 20px;
      animation: floatUp 6s linear infinite;
    }

    @keyframes floatUp {
      from { transform: translateY(0); opacity: 1; }
      to { transform: translateY(-110vh); opacity: 0; }
    }

    /* Confetti + kisses */
    .confetti, .kiss {
      position: absolute;
      font-size: 22px;
      animation: explode 2s ease-out forwards;
      pointer-events: none;
    }

    @keyframes explode {
      from { transform: translate(0,0) scale(1); opacity: 1; }
      to {
        transform: translate(var(--x), var(--y)) scale(1.5);
        opacity: 0;
      }
    }

    /* Hidden YouTube player */
    #player {
      position: absolute;
      width: 1px;
      height: 1px;
      opacity: 0;
      pointer-events: none;
    }
  </style>
</head>

<body>

  <!-- YouTube Player -->
  <div id="player"></div>

  <div class="card" id="step1">
    <h1>Hey Summiah ❤️</h1>
    <p>I have a very important question for you…</p>
    <button class="yes" onclick="goToStep2()">Continue</button>
  </div>

  <div class="card hidden" id="step2">
    <h1>Summiah, will you be my Valentine? 💘</h1>
    <button class="yes" onclick="goToStep3()">Yes 💖</button>
    <button class="no" id="noBtn">No 🙃</button>
  </div>

  <div class="card hidden" id="step3">
    <h1>Are you sure?? 😳</h1>
    <p>This decision is VERY important.</p>
    <button class="yes" onclick="finalYes()">Yes, I’m sure 💕</button>
  </div>

  <div class="card hidden" id="final">
    <h1>YAY SUMMIAH!!! 🎉💖</h1>
    <p>
      You’re officially my Valentine 🥰<br>
      I can’t wait to spend it with you ❤️
    </p>
  </div>

  <script>
    let player;
    let currentVolume = 0;

    // Load YouTube API
    const tag = document.createElement('script');
    tag.src = "https://www.youtube.com/iframe_api";
    document.body.appendChild(tag);

    function onYouTubeIframeAPIReady() {
      player = new YT.Player('player', {
        height: '1',
        width: '1',
        videoId: 'F6S3xZ9XqzY', // Cyanide – Daniel Caesar
        playerVars: {
          autoplay: 0,
          controls: 0,
          loop: 1,
          playlist: 'F6S3xZ9XqzY'
        },
        events: {
          onReady: (e) => e.target.setVolume(0)
        }
      });
    }

    function fadeInMusic() {
      player.playVideo();
      const fade = setInterval(() => {
        if (currentVolume < 40) {
          currentVolume += 2;
          player.setVolume(currentVolume);
        } else {
          clearInterval(fade);
        }
      }, 200);
    }

    function step(hide, show) {
      document.getElementById(hide).classList.add("hidden");
      document.getElementById(show).classList.remove("hidden");
    }

    function goToStep2() {
      step("step1", "step2");
      fadeInMusic();
    }

    function goToStep3() {
      step("step2", "step3");
    }

    function finalYes() {
      step("step3", "final");
      launchConfetti();
      launchKisses();
    }

    // NO button dodge
    const noBtn = document.getElementById("noBtn");
    noBtn.addEventListener("mouseover", () => {
      noBtn.style.transform =
        `translate(${Math.random()*250-125}px, ${Math.random()*200-100}px)`;
    });

    // Floating hearts
    setInterval(() => {
      const heart = document.createElement("div");
      heart.className = "heart";
      heart.textContent = "❤️";
      heart.style.left = Math.random() * 100 + "vw";
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }, 400);

    function launchConfetti() {
      for (let i = 0; i < 40; i++) {
        const el = document.createElement("div");
        el.className = "confetti";
        el.textContent = "🎉";
        el.style.left = "50vw";
        el.style.top = "50vh";
        el.style.setProperty("--x", Math.random()*400-200+"px");
        el.style.setProperty("--y", Math.random()*400-200+"px");
        document.body.appendChild(el);
        setTimeout(() => el.remove(), 2000);
      }
    }

    function launchKisses() {
      for (let i = 0; i < 25; i++) {
        const el = document.createElement("div");
        el.className = "kiss";
        el.textContent = "😘";
        el.style.left = "50vw";
        el.style.top = "50vh";
        el.style.setProperty("--x", Math.random()*300-150+"px");
        el.style.setProperty("--y", Math.random()*300-150+"px");
        document.body.appendChild(el);
        setTimeout(() => el.remove(), 2000);
      }
    }
  </script>

</body>
</html>
