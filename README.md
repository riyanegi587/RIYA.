<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>5-Minute Trap Detector</title>

    <!-- jQuery CDN -->
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #121212;
            color: white;
        }

        h1 {
            margin-top: 30px;
        }

        #timer {
            font-size: 50px;
            margin: 20px;
        }

        button {
            padding: 10px 20px;
            margin: 10px;
            font-size: 16px;
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }

        .start { background: green; color: white; }
        .extend { background: orange; color: white; }
        .reset { background: red; color: white; }

        #warning {
            display: none;
            margin-top: 20px;
            font-size: 20px;
            color: red;
            font-weight: bold;
        }

        #log {
            margin-top: 20px;
            font-size: 14px;
            color: #ccc;
        }
    </style>
</head>

<body>

    <h1>🧠 5-Minute Trap Detector</h1>

    <div id="timer">05:00</div>

    <button class="start">Start</button>
    <button class="extend">+5 Min</button>
    <button class="reset">Reset</button>

    <div id="warning"></div>
    <div id="log"></div>

    <script>
        let totalSeconds = 300; // 5 minutes
        let interval;
        let extensions = 0;
        let originalTime = 300;

        function updateTimer() {
            let minutes = Math.floor(totalSeconds / 60);
            let seconds = totalSeconds % 60;

            $("#timer").text(
                (minutes < 10 ? "0" : "") + minutes + ":" +
                (seconds < 10 ? "0" : "") + seconds
            );
        }

        function startTimer() {
            if (interval) return;

            interval = setInterval(function () {
                if (totalSeconds > 0) {
                    totalSeconds--;
                    updateTimer();
                } else {
                    clearInterval(interval);
                    interval = null;
                }
            }, 1000);
        }

        function detectTrap() {
            let spentTime = originalTime + (extensions * 300);

            if (extensions >= 3) {
                $("#warning").fadeIn().text(
                    "⚠️ You planned 5 minutes, but spent " + (spentTime / 60) + " minutes. This is the 5-Minute Trap!"
                );
            }
        }

        $(".start").click(function () {
            startTimer();
            $("#warning").hide();
        });

        $(".extend").click(function () {
            totalSeconds += 300;
            extensions++;

            $("#log").append("<p>Extended time +" + extensions + "</p>");

            detectTrap();
        });

        $(".reset").click(function () {
            clearInterval(interval);
            interval = null;

            totalSeconds = 300;
            extensions = 0;

            updateTimer();
            $("#warning").hide();
            $("#log").html("");
        });

        updateTimer();
    </script>

</body>
</html>
