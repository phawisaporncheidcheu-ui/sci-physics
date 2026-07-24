<!DOCTYPE html><html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0"><title>Will You Be My Valentine? :3</title>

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
        font-family: Arial, sans-serif;
        background: linear-gradient(135deg, #ffd6e7, #fff0f5);
        overflow: hidden;
    }

    /* White Card */
    .card {
        width: 90%;
        max-width: 520px;
        min-height: 600px;
        padding: 50px 30px;

        background: white;
        border-radius: 35px;

        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;

        text-align: center;

        box-shadow:
            0 15px 40px
            rgba(0, 0, 0, 0.12);
    }

    /* Dog and Heart */
    .cute-icon {
        font-size: 70px;
        margin-bottom: 20px;
        letter-spacing: 8px;
    }

    /* Main Title */
    h1 {
        color: #ff6f91;
        font-size: 30px;
        margin: 10px 0 20px;
    }

    /* Love Message */
    .message {
        color: #444;
        font-size: 19px;
        line-height: 1.8;
        margin-bottom: 30px;
    }

    /* Buttons */
    .buttons {
        display: flex;
        justify-content: center;
        align-items: center;
        gap: 15px;
        width: 100%;
        min-height: 100px;
    }

    button {
        border: none;
        border-radius: 50px;
        padding: 14px 28px;
        font-size: 18px;
        font-weight: bold;
        cursor: pointer;
        transition: all 0.3s ease;
    }

    /* YES Button */
    #yes {
        background: #ff6f91;
        color: white;
    }

    #yes:hover {
        transform: scale(1.08);
    }

    /* NO Button */
    #no {
        background: #eeeeee;
        color: #555;
    }

    #no:hover {
        background: #dddddd;
    }

    /* Success Page */
    #success {
        display: none;
    }

    /* Success Icon */
    .success-icon {
        font-size: 80px;
        margin-bottom: 20px;
    }

    /* Success Message */
    .success-message {
        color: #444;
        font-size: 20px;
        line-height: 1.8;
        margin-bottom: 20px;
    }

    /* Time Box */
    .time-box {
        background: #fff0f4;
        padding: 15px 20px;
        border-radius: 20px;
        color: #555;
        font-size: 16px;
        line-height: 1.7;
        margin-top: 10px;
    }

    /* Floating Hearts */
    .heart {
        position: fixed;
        bottom: -30px;
        font-size: 25px;
        pointer-events: none;
        animation: floatUp 4s linear forwards;
        z-index: 999;
    }

    @keyframes floatUp {
        0% {
            transform: translateY(0) rotate(0deg);
            opacity: 1;
        }

        100% {
            transform: translateY(-110vh) rotate(360deg);
            opacity: 0;
        }
    }
</style>

</head><body><!-- QUESTION PAGE -->
<div class="card" id="question">

    <!-- Dog and Heart -->
    <div class="cute-icon">
        ♥️🐶
    </div>

    <!-- Main Title -->
    <h1>
        Will You Be My Valentine? :3
    </h1>

    <!-- Love Message -->
    <div class="message">
        เค้ารักเธอนะ<br>
        ดีใจที่มีเธออยู่ด้วยกัน<br>
        อยากมีเธอตลอดไปเลย 🩷
    </div>

    <!-- Buttons -->
    <div class="buttons">

        <button
            id="yes"
            onclick="sayYes()"
        >
            YES ♥️
        </button>

        <button
            id="no"
            onclick="sayNo()"
        >
            NO
        </button>

    </div>

</div>


<!-- SUCCESS PAGE -->
<div class="card" id="success">

    <!-- Dog and Heart -->
    <div class="success-icon">
        ♥️🐶
    </div>

    <!-- Success Title -->
    <h1>
        You're My Valentine! ♥️
    </h1>

    <!-- Success Message -->
    <div class="success-message">
        ขอบคุณที่ตกลงเป็นแฟนเค้านะ<br>
        อยู่ด้วยกันตลอดไปเลยนะที่รัก 👉🏻🐽👈🏻
    </div>

    <!-- Time Box -->
    <div class="time-box">
        ♥️ We became a couple on:<br>
        <strong id="startDate"></strong>
    </div>

</div>


<script>

    /* =========================
       NO BUTTON TEXTS
    ========================= */

    let noCount = 0;

    const noTexts = [
        "NO",
        "Are you sure?",
        "Really?",
        "Think again!",
        "Are you REALLY sure?",
        "Please? 🥺",
        "Don't do this to me 😭",
        "You're so mean :(",
        "Just say YES! ♥️",
        "One more chance? 🥺",
        "Please be my Valentine! ♥️"
    ];


    /* =========================
       WHEN NO IS CLICKED
    ========================= */

    function sayNo() {

        noCount++;

        // Change NO button text
        const noButton =
            document.getElementById("no");

        if (noCount < noTexts.length) {

            noButton.i
