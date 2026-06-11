<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FinQuest - Ultimate Stock Market Simulation</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --accent-color: #10b981; /* Green for Play */
            --feedback-color: #3b82f6; /* Blue for Feedback */
            --text-color: #f8fafc;
            --text-muted: #94a3b8;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
        }

        .container {
            max-width: 600px;
            width: 90%;
            text-align: center;
            padding: 40px 20px;
        }

        h1 {
            font-size: 3.5rem;
            margin-bottom: 10px;
            color: var(--text-color);
        }

        h1 span {
            color: var(--accent-color);
        }

        p.tagline {
            font-size: 1.2rem;
            color: var(--text-muted);
            margin-bottom: 50px;
        }

        /* Button Grid Layout */
        .button-group {
            display: flex;
            gap: 20px;
            justify-content: center;
            flex-wrap: wrap;
        }

        /* Master Button Style */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            color: #ffffff;
            font-size: 1.2rem;
            font-weight: bold;
            text-decoration: none;
            padding: 15px 35px;
            border-radius: 50px;
            transition: transform 0.2s, box-shadow 0.2s;
            min-width: 200px;
        }

        .btn:hover {
            transform: translateY(-3px);
        }

        /* Green Play Button */
        .play-btn {
            background-color: var(--accent-color);
            box-shadow: 0 4px 15px rgba(16, 185, 129, 0.3);
        }

        .play-btn:hover {
            box-shadow: 0 6px 20px rgba(16, 185, 129, 0.5);
        }

        /* Blue Feedback Button */
        .feedback-btn {
            background-color: var(--feedback-color);
            box-shadow: 0 4px 15px rgba(59, 130, 246, 0.3);
        }

        .feedback-btn:hover {
            box-shadow: 0 6px 20px rgba(59, 130, 246, 0.5);
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Fin<span>Quest</span></h1>
        <p class="tagline">Master the market. Build your portfolio. Survive the economy.</p>

        <div class="button-group">
            
            <a href="https://finquestalpha.itch.io/1" target="_blank" class="btn play-btn">
                🕹️ PLAY FINQUEST
            </a>

            <a href="https://forms.gle/uwhTS5qrbn966gFu6" target="_blank" class="btn feedback-btn">
                📝 GIVE FEEDBACK
            </a>

        </div>
    </div>

</body>
</html>
