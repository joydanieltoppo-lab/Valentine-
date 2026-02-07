<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Valentine 💖</title>

<style>
body {
    margin: 0;
    font-family: 'Arial', sans-serif;
    text-align: center;
    overflow: hidden;
    background: #ffebf0;
}

/* Floating hearts */
.heart {
    position: fixed;
    color: pink;
    font-size: 20px;
    animation: float 6s linear infinite;
}

@keyframes float {
    0% { transform: translateY(100vh); opacity: 1; }
    100% { transform: translateY(-10vh); opacity: 0; }
}

/* Pages */
.page {
    display: none;
    padding: 20px;
    height: 100vh;
    box-sizing: border-box;
}

.page.active {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}

h1, h2 {
    font-weight: bold;
}

button {
    padding: 12px 25px;
    font-size: 18px;
    margin: 10px;
    border: none;
    border-radius: 25px;
    cursor: pointer;
}

.yes {
    background: #ff4d6d;
    color: white;
}

.no {
    background: #aaa;
    color: white;
}

.next {
    background: red;
    color: white;
    margin-top: 20px;
}

img {
    max-width: 80%;
    border-radius: 15px;
    margin-top: 15px;
}

/* Letter */
.letter {
    background: white;
    padding: 20px;
    border-radius: 15px;
    max-width: 90%;
    font-size: 16px;
    line-height: 1.6;
}
</style>
</head>

<body>

<!-- PAGE 1 -->
<div class="page active" id="page1">
    <h1>💖 EVITA WILL YOU BE MY VALENTINE? 💖</h1>
    <div>
        <button class="yes" onclick="yesClick()">Yes</button>
        <button class="no" onclick="noClick()">No</button>
    </div>
    <div id="response"></div>
    <button class="next" id="next1" style="display:none" onclick="showPage(2)">Next Page</button>
</div>

<!-- PAGE 2 -->
<div class="page" id="page2">
    <div class="letter">
        <p><strong>To my love</strong></p>
        <p>
        The first time I saw you, I fell in love with you deeply.  
        Slowly, I found that I will be happy with you when you are happy,
        and I will be sad with you when you are sad.
        </p>
        <p>
        Later, we finally got together and had a perfect and happy college life.
        I always feel that meeting you is my luck.
        </p>
        <p>
        I am grateful to God for giving us many happy memories.
        I will regard these as my most precious gifts.
        </p>
        <p>
        I hope that we will continue to be in touch with each other in the future
        and create a better life together.
        </p>
        <p><strong>Your Forever Love ❤️</strong></p>
    </div>
    <button class="next" onclick="showPage(3)">Next Page</button>
</div>

<!-- PAGE 3 -->
<div class="page" id="page3" style="background:white">
    <h2>🌸 Just for You 🌸</h2>
    <img src="https://media.giphy.com/media/3oriO0OEd9QIDdllqo/giphy.gif" alt="flowers">
    <img src="https://media.giphy.com/media/3o6ZtaO9BZHcOjmErm/giphy.gif" alt="chocolate">
</div>

<script>
/* Floating hearts */
setInterval(() => {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "❤️";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = Math.random() * 20 + 15 + "px";
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 6000);
}, 300);

/* Button actions */
function yesClick() {
    document.getElementById("response").innerHTML = `
        <h2><b>I KNEW YOU LOVED ME!</b></h2>
        <img src="https://media.giphy.com/media/l0MYt5jPR6QX5pnqM/giphy.gif">
    `;
    document.getElementById("next1").style.display = "block";
}

function noClick() {
    document.getElementById("response").innerHTML = `
        <h2><b>I AM SAD</b></h2>
        <img src="https://media.giphy.com/media/JER2en0ZRiGUE/giphy.gif">
    `;
    document.getElementById("next1").style.display = "block";
}

/* Page switch */
function showPage(n) {
    document.querySelectorAll(".page").forEach(p => p.classList.remove("active"));
    document.getElementById("page" + n).classList.add("active");
}
</script>

</body>
</html>
