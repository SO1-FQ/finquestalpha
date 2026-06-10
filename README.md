<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FinQuest - Ultimate Stock Market Simulation</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --card-bg: #1e293b;
            --accent-color: #10b981;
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
            font-size: 3rem;
            margin-bottom: 10px;
            color: var(--text-color);
        }

        h1 span {
            color: var(--accent-color);
        }

        p.tagline {
            font-size: 1.2rem;
            color: var(--text-muted);
            margin-bottom: 40px;
        }

        /* The Big Play Button */
        .play-btn {
            display: inline-block;
            background-color: var(--accent-color);
            color: #ffffff;
            font-size: 1.5rem;
            font-weight: bold;
            text-decoration: none;
            padding: 15px 40px;
            border-radius: 50px;
            box-shadow: 0 4px 15px rgba(16, 185, 129, 0.4);
            transition: transform 0.2s, box-shadow 0.2s;
            margin-bottom: 60px;
        }

        .play-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(16, 185, 129, 0.6);
        }

        /* Feedback Form Card */
        .feedback-card {
            background-color: var(--card-bg);
            border-radius: 12px;
            padding: 30px;
            text-align: left;
            box-shadow: 0 10px 25px rgba(0,0,0,0.3);
        }

        .feedback-card h2 {
            margin-top: 0;
            font-size: 1.5rem;
            margin-bottom: 20px;
            border-bottom: 2px solid #334155;
            padding-bottom: 10px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            font-size: 0.9rem;
            color: var(--text-muted);
            margin-bottom: 5px;
        }

        input[type="text"],
        input[type="email"],
        textarea {
            width: 100%;
            box-sizing: border-box;
            background-color: #0f172a;
            border: 1px solid #334155;
            border-radius: 6px;
            padding: 12px;
            color: #ffffff;
            font-size: 1rem;
            font-family: inherit;
        }

        input:focus, textarea:focus {
            outline: none;
            border-color: var(--accent-color);
        }

        .submit-btn {
            background-color: transparent;
            border: 2px solid var(--accent-color);
            color: var(--accent-color);
            width: 100%;
            padding: 12px;
            font-size: 1rem;
            font-weight: bold;
            border-radius: 6px;
            cursor: pointer;
            transition: background-color 0.2s, color 0.2s;
        }

        .submit-btn:hover {
            background-color: var(--accent-color);
            color: #ffffff;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Fin<span>Quest</span></h1>
        <p class="tagline">Master the market. Build your portfolio. Survive the economy.</p>

        <a href="https://yourname.itch.io/finquest" target="_blank" class="play-btn">🕹️ PLAY FINQUEST</a>

        <div class="feedback-card">
            <h2>Player Feedback</h2>
            
            <form action="https://formspree.io/f/YOUR_UNIQUE_ID" method="POST">
                <div class="form-group">
                    <label for="name">In-Game Name (Optional)</label>
                    <input type="text" id="name" name="name" placeholder="WallStreetWolf">
                </div>

                <div class="form-group">
                    <label for="email">Your Email (If you want a reply)</label>
                    <input type="email" id="email" name="_replyto" placeholder="player@email.com">
                </div>

                <div class="form-group">
                    <label for="message">Feedback, Bugs, or Feature Requests</label>
                    <textarea id="message" name="message" rows="4" required placeholder="Tell me what you think, or if a stock split bugged out!"></textarea>
                </div>

                <button type="submit" class="submit-btn">Send Feedback</button>
            </form>
        </div>
    </div>

</body>
</html>