
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>For Althea 💗</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #b8f5c5, #ffb6d5);
}

.container {
    background: rgba(255,255,255,0.95);
    padding: 30px 22px;
    border-radius: 25px;
    text-align: center;
    width: 100%;
    max-width: 450px;
    box-shadow: 0 10px 30px #0002;
}

h1, h2, h3 {
    color: #e75480;
}

p {
    color: #467b55;
    line-height: 1.6;
}

.heart {
    font-size: 60px;
    animation: beat 1s infinite;
}

@keyframes beat {
    50% { transform: scale(1.2); }
}

button {
    border: none;
    padding: 13px 25px;
    border-radius: 20px;
    font-size: 16px;
    cursor: pointer;
    margin: 8px;
    transition: 0.2s;
}

button:hover {
    transform: scale(1.07);
}

#yes, .next {
    background: #ff69a6;
    color: white;
}

#no {
    background: #72c987;
    color: white;
}

input, select {
    width: 100%;
    padding: 12px;
    margin: 8px 0 18px;
    border: 2px solid #ffc1d8;
    border-radius: 12px;
    font-size: 15px;
}

label {
    display: block;
    text-align: left;
    color: #e75480;
    font-weight: bold;
}

.hidden {
    display: none !important;
}

.letter {
    background: #fff0f6;
    padding: 22px;
    border-radius: 18px;
    margin-top: 20px;
    color: #b34372;
    line-height: 1.9;
    text-align: left;
}

.letter h3 {
    text-align: center;
}

#message {
    color: #e75480;
    font-weight: bold;
}

#confirmation {
    color: #319b58;
    font-weight: bold;
}

.small {
    font-size: 13px;
    color: #999;
}

.slide {
    animation: appear 0.6s ease;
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

.final-heart {
    font-size: 45px;
}
</style>
</head>

<body>

<div class="container">

    <!-- SLIDE 1: INVITATION -->

    <section id="slide1" class="slide">

        <div class="heart">💗</div>

        <h1>Hi, Althea! 🌷</h1>

        <p>
            I made something special just for you.
            There's something I've been wanting to ask...
        </p>

        <h2>Althea, will you go on a date with me? 🥺</h2>

        <p>
            I would really love to spend some time
            with you and make beautiful memories together.
        </p>

        <button id="yes" onclick="sayYes()">
            YES 💗
        </button>

        <button id="no" onclick="sayNo()">
            NO 💔
        </button>

        <p id="message"></p>

    </section>


    <!-- SLIDE 2: DATE PLANNER -->

    <section id="slide2" class="hidden slide">

        <div class="heart">💕</div>

        <h1>YAYYYY, ALTHEA!!</h1>

        <p>
            You just made Shin the happiest person!
            Let's plan our little date. 🥰
        </p>

        <label>📅 When are you free?</label>

        <input type="date" id="date">

        <label>⏰ What time are you available?</label>

        <input type="time" id="time">

        <label>📍 Where would you like to go?</label>

        <select id="place">
            <option value="">Choose our date place</option>
            <option>SM BF</option>
            <option>Jollibee</option>
            <option>McDonald's</option>
            <option>SM Sucat</option>
        </select>

        <button class="next" onclick="confirmDate()">
            CONFIRM OUR DATE 💗
        </button>

        <p id="error" style="color:#e75480;"></p>

    </section>


    <!-- SLIDE 3: LOVE LETTER -->

    <section id="slide3" class="hidden slide">

        <div class="final-heart">💌</div>

        <h1>One Last Thing, Althea...</h1>

        <p>
            Before you go, I have something
            special I want you to read.
        </p>

        <div class="letter">

            <h3>💗 A Letter For Althea</h3>

            Dear Althea,

            <br><br>

            First of all, thank you for saying yes.
            You honestly don't know how happy
            that makes me.

            <br><br>

            I don't know how to make this invitation
            perfect, but I know that spending time
            with you would make my day special.

            <br><br>

            I don't need an expensive place
            or a fancy date. Your presence
            is already enough.

            <br><br>

            I just want to make memories,
            laugh with you, talk about random things,
            and get to know you even more.

            <br><br>

            Maybe this is just a simple date,
            but I hope it becomes one of those
            memories that we'll both remember
            with a smile.

            <br><br>

            Thank you for giving me this chance.
            I'm really looking forward to seeing you.

            <br><br>

            Always remember that someone
            is excited to spend time with you.

            <br><br>

            With love, 💗

            <h3>— Shin</h3>

        </div>

        <h2>See you soon, Althea! 🥹💗</h2>

        <p>Made with love, especially for you.</p>

        <div id="finalDetails" class="letter"></div>

        <button class="next" onclick="restart()">
            READ AGAIN 💕
        </button>

    </section>

</div>


<script>

let noCount = 0;

let chosenDate = "";
let chosenTime = "";
let chosenPlace = "";

function showSlide(slideId) {

    document.getElementById("slide1")
        .classList.add("hidden");

    document.getElementById("slide2")
        .classList.add("hidden");

    document.getElementById("slide3")
        .classList.add("hidden");

    const selected = document.getElementById(slideId);

    selected.classList.remove("hidden");

    // Replay the slide animation
    selected.classList.remove("slide");
    void selected.offsetWidth;
    selected.classList.add("slide");

    window.scrollTo({
        top: 0,
        behavior: "smooth"
    });
}


// YES BUTTON

function sayYes() {

    showSlide("slide2");

}


// NO BUTTON

function sayNo() {

    noCount++;

    const messages = [
        "Are you sure, Althea? 🥺",
        "Please think about it again! 💗",
        "Shin is still hoping for a YES! 😭",
        "One more chance, Althea? 🌷",
        "Pretty please? 🥹💕"
    ];

    document.getElementById("message").innerHTML =
        messages[(noCount - 1) % messages.length];

    document.getElementById("no").innerHTML =
        "NO 😭 (" + noCount + ")";

}


// CONFIRM DATE

function confirmDate() {

    const date = document.getElementById("date").value;
    const time = document.getElementById("time").value;
    const place = document.getElementById("place").value;

    if (!date || !time || !place) {

        document.getElementById("error").innerHTML =
            "Please complete everything first, Althea! 💗";

        return;
    }

    chosenDate = new Date(date + "T12:00:00")
        .toLocaleDateString("en-PH", {
            year: "numeric",
            month: "long",
            day: "numeric"
        });

    chosenTime = new Date("2000-01-01T" + time)
        .toLocaleTimeString("en-PH", {
            hour: "numeric",
            minute: "2-digit"
        });

    chosenPlace = place;

    // Show selected date details on the final slide
    document.getElementById("finalDetails").innerHTML =
        "<h3>💕 Our Date Details</h3>" +
        "📅 Date: " + chosenDate + "<br>" +
        "⏰ Time: " + chosenTime + "<br>" +
        "📍 Place: " + chosenPlace;

    // Move to love letter slide
    showSlide("slide3");

}


// RESTART

function restart() {

    noCount = 0;

    document.getElementById("date").value = "";
    document.getElementById("time").value = "";
    document.getElementById("place").value = "";

    document.getElementById("message").innerHTML = "";
    document.getElementById("error").innerHTML = "";

    document.getElementById("no").innerHTML = "NO 💔";

    showSlide("slide1");

}

</script>

</body>
</html>
