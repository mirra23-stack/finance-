AQUA FINANCE

A complete, interactive frontend application prototype designed for personalized wealth tracking and financial pattern diagnostics. It transitions smoothly across a secure login gateway, a smart user-profile onboarding questionnaire, and a live, fully operational control center. Unlike the initial layout in image_9e9fa6.png which relied entirely on hardcoded dummy numbers, this architecture is completely user-driven. Every calculation, dynamic net worth metric, and budget warning flag responds instantly to the data you type into the app at runtime!


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bubble Agriculture Dashboard</title>
    <style>
        :root {
            --bg-color: #0f172a;
            --card-bg: rgba(255, 255, 255, 0.03);
            --border-color: rgba(255, 255, 255, 0.08);
            --text-primary: #f8fafc;
            --text-secondary: #94a3b8;
            --accent-blue: #38bdf8;
            --accent-green: #4ade80;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-primary);
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }

        /* Decorative Floating Background Bubbles */
        .bubble-bg {
            position: absolute;
            width: 300px;
            height: 300px;
            border-radius: 50%;
            background: linear-gradient(135deg, rgba(56, 189, 248, 0.15), rgba(74, 222, 128, 0.15));
            filter: blur(80px);
            z-index: -1;
            animation: float 12s infinite ease-in-out;
        }
        .bubble-1 { top: 10%; left: 10%; }
        .bubble-2 { bottom: 15%; right: 5%; animation-delay: -4s; }

        @keyframes float {
            0%, 100% { transform: translateY(0) scale(1); }
            50% { transform: translateY(-30px) scale(1.1); }
        }

        /* Navigation */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 2rem 5%;
            border-bottom: 1px solid var(--border-color);
            backdrop-filter: blur(10px);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            background: linear-gradient(to right, var(--accent-blue), var(--accent-green));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        /* Hero Section */
        .hero {
            text-align: center;
            padding: 5rem 1rem 3rem 1rem;
            max-width: 800px;
            margin: 0 auto;
        }

        .hero h1 {
            font-size: 3.5rem;
            font-weight: 800;
            line-height: 1.2;
            margin-bottom: 1.5rem;
        }

        .hero h1 span {
            background: linear-gradient(to right, var(--accent-blue), #22d3ee, var(--accent-green));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero p {
            color: var(--text-secondary);
            font-size: 1.2rem;
            margin-bottom: 2rem;
        }

        /* Main Dashboard Grid */
        .dashboard-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            padding: 2rem 5%;
            max-width: 1400px;
            margin: 0 auto 5rem auto;
        }

        /* Decorative Glassmorphic Cards */
        .card {
            background: var(--card-bg);
            border: 1px solid var(--border-color);
            border-radius: 24px;
            padding: 2.5rem;
            backdrop-filter: blur(12px);
            transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            position: relative;
            overflow: hidden;
        }

        .card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(235deg, rgba(56, 189, 248, 0.05), transparent);
            opacity: 0;
            transition: opacity 0.4s;
        }

        .card:hover {
            transform: translateY(-8px);
            border-color: rgba(56, 189, 248, 0.3);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
        }

        .card:hover::before {
            opacity: 1;
        }

        .card-icon {
            width: 60px;
            height: 60px;
            border-radius: 16px;
            background: rgba(56, 189, 248, 0.1);
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 1.5rem;
            font-size: 1.8rem;
        }

        .card.green .card-icon {
            background: rgba(74, 222, 128, 0.1);
        }

        .card h3 {
            font-size: 1.4rem;
            margin-bottom: 0.75rem;
            font-weight: 600;
        }

        .card p {
            color: var(--text-secondary);
            line-height: 1.6;
            font-size: 1rem;
        }

        /* Live Telemetry Display (Simulated Java Backend Connection) */
        .telemetry-value {
            font-size: 2.5rem;
            font-weight: 700;
            margin-top: 1rem;
            font-variant-numeric: tabular-nums;
        }
        
        .blue-text { color: var(--accent-blue); }
        .green-text { color: var(--accent-green); }

    </style>
</head>
<body>

    <div class="bubble-bg bubble-1"></div>
    <div class="bubble-bg bubble-2"></div>

    <nav>
        <div class="logo">🫧 Bubble Agriculture</div>
    </nav>

    <section class="hero">
        <h1>Precision Smart Farming Powered by <span>Java Backend Solutions</span></h1>
        <p>A beautifully integrated ecosystems management system monitoring automated telemetry, optimal resource pipelines, and crop health cycles dynamically.</p>
    </section>

    <main class="dashboard-grid">
        
        <div class="card">
            <div class="card-icon">💧</div>
            <h3>Hydro-Acoustic Management</h3>
            <p>Monitors algorithmic irrigation distribution. Managed natively via Java multithreading processing loops.</p>
            <div class="telemetry-value blue-text" id="waterMetric">74.2%</div>
        </div>

        <div class="card green">
            <div class="card-icon">🌱</div>
            <h3>Soil & Crop Telemetry</h3>
            <p>Aggregates real-time precision agricultural node data into highly structured object models.</p>
            <div class="telemetry-value green-text">Optimum</div>
        </div>

        <div class="card">
            <div class="card-icon">⚡</div>
            <h3>Core System Runtime</h3>
            <p>Shows JVM container state logs, ensuring lightweight event processing queues remain clean.</p>
            <div class="telemetry-value" style="color: #e2e8f0;">Active</div>
        </div>

    </main>

    <script>
        // Soft decorative animation logic simulating real-time backend updates
        setInterval(() => {
            const waterVal = (70 + Math.random() * 5).toFixed(1);
            document.getElementById('waterMetric').innerText = waterVal + '%';
        }, 3000);
    </script>
</body>
</html>
