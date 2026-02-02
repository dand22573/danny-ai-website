<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Danny AI - Your Intelligent Companion</title>
    <style>
        :root {
            --primary: #6366f1;
            --secondary: #8b5cf6;
            --dark: #1e1b4b;
            --light: #f8fafc;
        }
        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--dark);
            color: var(--light);
            margin: 0;
            padding: 0;
        }
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 2rem;
            background-color: rgba(0, 0, 0, 0.5);
        }
        .logo {
            display: flex;
            align-items: center;
            font-size: 1.5rem;
            font-weight: bold;
        }
        .logo img {
            width: 40px;
            margin-right: 10px;
        }
        nav a {
            color: var(--light);
            text-decoration: none;
            margin-left: 1.5rem;
        }
        .hero {
            text-align: center;
            padding: 5rem 2rem;
        }
        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
        }
        .cta-button {
            background-color: var(--primary);
            color: white;
            padding: 0.8rem 2rem;
            border: none;
            border-radius: 8px;
            font-size: 1.1rem;
            cursor: pointer;
            text-decoration: none;
            display: inline-block;
        }
        .features {
            display: flex;
            justify-content: center;
            padding: 3rem 2rem;
            flex-wrap: wrap;
        }
        .feature-card {
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            padding: 2rem;
            margin: 1rem;
            max-width: 300px;
            text-align: center;
        }
        .feature-card h3 {
            color: var(--primary);
            margin-bottom: 1rem;
        }
        footer {
            text-align: center;
            padding: 2rem;
            background-color: rgba(0, 0, 0, 0.5);
        }
        footer a {
            color: var(--light);
            text-decoration: none;
            margin: 0 1rem;
        }
    </style>
</head>
<body>
    <header>
        <div class="logo">
            <img src="your-logo.png" alt="Danny AI Logo">
            <span>Danny AI</span>
        </div>
        <nav>
            <a href="#features">Features</a>
            <a href="/about">About</a>
            <a href="/contact">Contact</a>
        </nav>
    </header>

    <section class="hero">
        <h1>Your Intelligent Companion</h1>
        <p>Danny AI provides real-time, intelligent responses for learning, problem-solving, and everyday assistance.</p>
        <a href="/chat" class="cta-button">Start Chatting</a>
    </section>

    <section class="features" id="features">
        <div class="feature-card">
            <h3>Instant Responses</h3>
            <p>Get answers in real-time, powered by advanced AI.</p>
        </div>
        <div class="feature-card">
            <h3>Multi-Platform Support</h3>
            <p>Access Danny AI on web and mobile.</p>
        </div>
        <div class="feature-card">
            <h3>Secure Conversations</h3>
            <p>Your privacy and data are always protected.</p>
        </div>
    </section>

    <footer>
        <a href="/privacy">Privacy Policy</a>
        <a href="/terms">Terms of Service</a>
        <p>Contact: dand22573@gmail.com</p>
    </footer>
</body>
</html>
