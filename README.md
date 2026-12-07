<!DOCTYPE html>
<html lang="en">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Happy Birthday Ganesh ❤️</title>

<style>

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 15px;
    min-height: 100vh;
    font-family: 'Trebuchet MS', sans-serif;
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    display: flex;
    align-items: center;
    justify-content: center;
    overflow-x: hidden;
}

/* MAIN CARD */

.card {
    background: white;
    width: 100%;
    max-width: 600px;
    padding: 45px 25px;
    border-radius: 30px;
    text-align: center;
    box-shadow: 0 12px 35px rgba(0,0,0,0.12);
    position: relative;
    z-index: 2;
    animation: appear 0.7s ease;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(20px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.icon {
    font-size: 55px;
    margin-bottom: 20px;
}

h1 {
    color: #fa4b58;
    font-size: 30px;
    margin-bottom: 25px;
}

h2 {
    color: #fa4b58;
    font-size: 25px;
}

p {
    color: #555;
    font-size: 19px;
    line-height: 1.6;
}

/* INPUT */

input {
    width: 90%;
    padding: 18px;
    margin-top: 20px;
    border: 3px solid #ff9da9;
    border-radius: 50px;
    text-align: center;
    font-size: 19px;
    outline: none;
    font-family: inherit;
}

input:focus {
    border-color: #fa4b58;
}

/* BUTTON */

button {
    background: #fa4b58;
    color: white;
    border: none;
    padding: 16px 35px;
    border-radius: 50px;
    font-size: 20px;
    cursor: pointer;
    margin-top: 30px;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.06);
    background: #ed3547;
}

.hint {
    color: #e65c5c;
    font-size: 17px;
    margin-top: 12px;
}

.page {
    display: none;
}

.page.active {
    display: block;
}

/* FINAL PAGE */

#finalPage {
    max-width: 750px;
    padding: 35px 25px;
}

#finalPage h1 {
    font-size: 35px;
}

.message {
    text-align: left;
    background: rgba(255, 240, 245, 0.75);
    border-left: 6px solid #fa4b58;
    border-radius: 15px;
    padding: 20px;
    margin-top: 25px;
}

.message p {
    font-size: 17px;
    line-height: 1.9;
    color: #444;
}

.final-icon {
    font-size: 45px;
}

/* CONFETTI CANVAS */

#confettiCanvas {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 5;
}

/* CONTINUOUS CELEBRATION BUTTON */

#celebrateBtn {
    margin-top: 25px;
    position: relative;
    z-index: 10;
}

/* MOBILE RESPONSIVE */

@media(max-width: 480px) {

    body {
        padding: 10px;
    }

    .card {
        padding: 35px 15px;
    }

    h1 {
        font-size: 25px;
    }

    h2 {
        font-size: 22px;
    }

    p {
        font-size: 17px;
    }

    input {
        width: 100%;
        font-size: 17px;
    }

    button {
        font-size: 18px;
    }

    #finalPage h1 {
        font-size: 27px;
    }

    .message {
        padding: 15px;
    }

    .message p {
        font-size: 15px;
        line-height: 1.8;
    }
}

</style>
</head>

<body>

<canvas id="confettiCanvas"></canvas>


<!-- PAGE 1 -->

<div class="card page active" id="page1">

    <div class="icon">✨🌸✨</div>

    <h1>Hey there! Let's play a tiny game.</h1>

    <p>
        Tell me, what's the name of the
        handsome birthday boy today? 💗
    </p>

    <input
        type="text"
        id="answer1"
        placeholder="Type his sweet name..."
    >

    <br>

    <button onclick="checkAnswer(1)">
        Next ➡️
    </button>

</div>


<!-- PAGE 2 -->

<div class="card page" id="page2">

    <div class="icon">💌🧸💌</div>

    <h1>Awesome! Next question...</h1>

    <p>
        Who is the lucky person that sent you
        this little digital surprise? 🤫
    </p>

    <input
        type="text"
        id="answer2"
        placeholder="Guess who..."
    >

    <div class="hint">
        Hint: It starts with 'Vai' and ends with 'vi'! 🐒
    </div>

    <button onclick="checkAnswer(2)">
        Next ➡️
    </button>

</div>


<!-- PAGE 3 -->

<div class="card page" id="page3">

    <div class="icon">⭐💫⭐</div>

    <h1>Almost at the surprise!</h1>

    <p>
        If you had to rate our crazy, wonderful
        friendship out of this world, what rating
        do you give us? 🚀
    </p>

    <input
        type="number"
        id="answer3"
        placeholder="Enter your rating..."
    >

    <div class="hint">
        Only the highest score will do!
        Type '100' 💯
    </div>

    <button onclick="checkAnswer(3)">
        Reveal Gift! 🎉
    </button>

</div>


<!-- PAGE 4 -->

<div class="card page" id="finalPage">

    <div class="final-icon">
        🎉🎂🎈
    </div>

    <h1>Happy Birthday, Ganesh! ❤️</h1>

    <p>
        You unlocked the special surprise! 🥳✨
    </p>

    <div class="message">

        <p>
        Happiest Birthday Mazya Yeda Golaaaaa!!!!💋💋🧿
        </p>

        <p>
        Ok ... Apart from our lovey dovey part...
        Honestly I'll tell you what I feel about you
        apart from loving you.
        </p>

        <p>
        You remember how nervous you get before
        starting something new.. And yet how
        successful how you have become today!!!!🧿✨🌹
        </p>

        <p>
        I just can't accept the fact ..the bravery
        you always show despite all your shortcomings
        and fear... I can't just help but find you
        really really a lot inspiring!!!!!!🌻✨
        </p>

        <p>
        You know your like sunshine in people's life
        that enable them to think more than they could
        possibly imagine.
        </p>

        <p>
        Moreover.. each time I see you I admire the
        way you speak 🌬️, the way you carry your
        self🌟 and the fun you carry within yourself
        and create🌺 happiness around you.
        </p>

        <p>
        You made your whole life journey so aspiring 💫
        I can't think how you turn your limitations
        into a start of something new. 🌃
        </p>

        <p>
        This is it! ✨
        </p>

        <p>
        I love you!♥️ More than for being for me ...
        The person you are! 💫♥️🌹✨
        </p>

        <p>
        Plss never ever lose the kid in you,
        which is the source of hope for everyone✨🌬️🌺
        </p>

        <p>
        Love you 3000 times!!!🌟🌻
        </p>

        <p>
        Yeduuuu💕✨
        </p>

    </div>

    <button id="celebrateBtn" onclick="toggleCelebration()">
        🎉 Start the Celebration!
    </button>

</div>


<script>

/* PAGE NAVIGATION */

function showPage(pageNumber) {

    document.querySelectorAll('.page').forEach(page => {
        page.classList.remove('active');
    });

    if (pageNumber === 4) {
        document.getElementById('finalPage').classList.add('active');
    } else {
        document.getElementById('page' + pageNumber)
        .classList.add('active');
    }

    window.scrollTo(0, 0);
}


/* ANSWER VALIDATION */

function checkAnswer(number) {

    let answer = document.getElementById(
        'answer' + number
    ).value.trim().toLowerCase();

    if (number === 1) {

        if (answer === 'ganesh') {
            showPage(2);
        } else {
            alert("Oops! Try again! Hint: It's the birthday boy! ❤️");
        }

    }

    else if (number === 2) {

        if (answer === 'vaishnavi') {
            showPage(3);
        } else {
            alert("Not quite! Think about who's sending you this surprise! 💌");
        }

    }

    else if (number === 3) {

        if (answer === '100') {
            showPage(4);
            burstConfetti(250);
        } else {
            alert("Wrong answer! Our friendship deserves 100/100! 💯");
        }

    }

}


/* ENTER KEY SUPPORT */

document.querySelectorAll('input').forEach((input, index) => {

    input.addEventListener('keypress', function(event) {

        if (event.key === 'Enter') {
            checkAnswer(index + 1);
        }

    });

});


/* CONFETTI ANIMATION */

const canvas = document.getElementById("confettiCanvas");
const ctx = canvas.getContext("2d");

let confetti = [];
let celebrating = false;
let animationFrame;

function resizeCanvas() {

    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

}

resizeCanvas();

window.addEventListener('resize', resizeCanvas);


const colors = [
    '#ff4d6d',
    '#ffd166',
    '#06d6a0',
    '#118ab2',
    '#c77dff',
    '#ff85a1',
    '#ffffff',
    '#ff9f1c'
];


function createConfetti(x, y, amount) {

    for (let i = 0; i < amount; i++) {

        confetti.push({

            x: x,
            y: y,

            size: Math.random() * 9 + 4,

            color: colors[
                Math.floor(Math.random() * colors.length)
            ],

            speedX: (Math.random() - 0.5) * 12,

            speedY: Math.random() * -12 - 3,

            gravity: 0.18 + Math.random() * 0.12,

            rotation: Math.random() * 360,

            rotationSpeed: Math.random() * 10 - 5,

            life: 180

        });

    }

}


/* BURST FROM SCREEN CENTER */

function burstConfetti(amount = 150) {

    const x = Math.random() * canvas.width;
    const y = Math.random() * canvas.height * 0.55;

    createConfetti(x, y, amount);

}


/* ANIMATION LOOP */

function animateConfetti() {

    ctx.clearRect(0, 0, canvas.width, canvas.height);

    if (celebrating && Math.random() < 0.12) {

        burstConfetti(30);

    }

    for (let i = confetti.length - 1; i >= 0; i--) {

        let c = confetti[i];

        c.x += c.speedX;
        c.y += c.speedY;

        c.speedY += c.gravity;

        c.rotation += c.rotationSpeed;

        c.life--;

        ctx.save();

        ctx.translate(c.x, c.y);

        ctx.rotate(c.rotation * Math.PI / 180);

        ctx.fillStyle = c.color;

        ctx.fillRect(
            -c.size / 2,
            -c.size / 2,
            c.size,
            c.size * 0.65
        );

        ctx.restore();

        if (
            c.life <= 0 ||
            c.y > canvas.height + 50
        ) {

            confetti.splice(i, 1);

        }

    }

    animationFrame = requestAnimationFrame(animateConfetti);

}

animateConfetti();


/* CELEBRATION BUTTON */

function toggleCelebration() {

    celebrating = !celebrating;

    const button = document.getElementById('celebrateBtn');

    if (celebrating) {

        button.innerHTML = "💖 Stop Celebration";

        // Initial big burst
        burstConfetti(300);

    } else {

        button.innerHTML = "🎉 Start the Celebration!";

    }

}

</script>

</body>
</html>
