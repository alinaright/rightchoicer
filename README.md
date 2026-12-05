<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>RightChoicer — Talent & Creative Management</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: #0b0f19;
      color: #f8fafc;
      line-height: 1.6;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }
    header {
      max-width: 1000px;
      width: 100%;
      margin: 0 auto;
      padding: 32px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .logo { font-size: 1.3rem; font-weight: 700; letter-spacing: -0.5px; }
    .logo span { color: #38bdf8; }
    main {
      max-width: 820px;
      margin: auto;
      padding: 60px 24px;
      text-align: center;
    }
    h1 {
      font-size: clamp(2.2rem, 5vw, 3.5rem);
      font-weight: 800;
      letter-spacing: -1px;
      margin-bottom: 20px;
      line-height: 1.15;
    }
    p.subtitle {
      font-size: 1.15rem;
      color: #94a3b8;
      max-width: 600px;
      margin: 0 auto 36px;
    }
    .btn {
      display: inline-block;
      background: #38bdf8;
      color: #0b0f19;
      font-weight: 600;
      padding: 14px 32px;
      border-radius: 8px;
      text-decoration: none;
      transition: opacity 0.2s;
    }
    .btn:hover { opacity: 0.9; }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
      margin-top: 64px;
      text-align: left;
    }
    .card {
      background: #131a2a;
      border: 1px solid #1e293b;
      padding: 24px;
      border-radius: 12px;
    }
    .card h3 { font-size: 1.05rem; margin-bottom: 8px; color: #f1f5f9; }
    .card p { font-size: 0.92rem; color: #94a3b8; }
    footer {
      text-align: center;
      padding: 28px;
      font-size: 0.85rem;
      color: #64748b;
      border-top: 1px solid #1e293b;
    }
  </style>
</head>
<body>
  <header>
    <div class="logo">Right<span>Choicer</span></div>
    <a href="mailto:alina@rightchoicer.com" style="color:#94a3b8;text-decoration:none;font-size:0.95rem;">Contact</a>
  </header>

  <main>
    <h1>Strategic Talent &amp; Digital Growth Partners</h1>
    <p class="subtitle">We connect high-performing creators, digital specialists, and management teams to scale global brands efficiently.</p>
    <a href="mailto:alina@rightchoicer.com" class="btn">Get in Touch</a>

    <div class="grid">
      <div class="card">
        <h3>Talent Acquisition</h3>
        <p>Sourcing and vetting dedicated content specialists, managers, and communication teams.</p>
      </div>
      <div class="card">
        <h3>Brand Management</h3>
        <p>End-to-end operational support, content strategy, and audience retention systems.</p>
      </div>
      <div class="card">
        <h3>Global Partnerships</h3>
        <p>Building long-term collaborations with studios, agencies, and independent creators.</p>
      </div>
    </div>
  </main>

  <footer>
    &copy; 2026 RightChoicer. All rights reserved. &bull; alina@rightchoicer.com
  </footer>
</body>
</html>
