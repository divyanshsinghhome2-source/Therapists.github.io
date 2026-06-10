<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Therapists — Professional Mental Health Care</title>
  <link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Inter:wght@400;500;600&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --sage: #4A7C6F;
      --sage-light: #EAF3EF;
      --sage-dark: #2E5248;
      --warm: #F7F4EF;
      --accent: #C97D4E;
      --accent-light: #FAEDE2;
      --text: #1C2320;
      --muted: #5A6660;
      --border: #D8E2DE;
      --white: #FFFFFF;
      --radius: 12px;
    }

    body {
      font-family: 'Inter', sans-serif;
      background: var(--warm);
      color: var(--text);
      line-height: 1.7;
    }

    /* NAV */
    nav {
      position: sticky; top: 0; z-index: 100;
      background: rgba(247,244,239,0.92);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
      padding: 0 2rem;
      display: flex; align-items: center; justify-content: space-between;
      height: 64px;
    }
    .logo {
      font-family: 'DM Serif Display', serif;
      font-size: 22px; color: var(--sage-dark);
      letter-spacing: -0.3px;
    }
    .nav-links { display: flex; gap: 2rem; list-style: none; }
    .nav-links a {
      font-size: 14px; color: var(--muted); text-decoration: none;
      transition: color 0.2s;
    }
    .nav-links a:hover { color: var(--sage); }
    .nav-cta {
      background: var(--sage); color: white;
      border: none; padding: 9px 20px; border-radius: 8px;
      font-size: 14px; font-weight: 500; cursor: pointer;
      transition: background 0.2s;
    }
    .nav-cta:hover { background: var(--sage-dark); }

    /* HERO / SECTION BASE */
    section { padding: 5rem 2rem; }
    .container { max-width: 860px; margin: 0 auto; }

    .eyebrow {
      display: inline-block;
      font-size: 12px; font-weight: 600; letter-spacing: 1.5px;
      text-transform: uppercase; color: var(--sage);
      background: var(--sage-light); padding: 5px 14px;
      border-radius: 20px; margin-bottom: 1.25rem;
    }

    h1, h2 {
      font-family: 'DM Serif Display', serif;
      letter-spacing: -0.5px; line-height: 1.2;
    }
    h1 { font-size: clamp(32px, 5vw, 48px); color: var(--sage-dark); }
    h2 { font-size: clamp(26px, 4vw, 36px); color: var(--sage-dark); }

    /* INTRO SECTION */
    #introduction {
      background: var(--sage-light);
      border-bottom: 1px solid var(--border);
    }
    #introduction p {
      font-size: 17px; color: var(--muted); max-width: 680px;
      margin-top: 1.25rem; line-height: 1.8;
    }
    .intro-cards {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 16px; margin-top: 2.5rem;
    }
    .intro-card {
      background: white; border-radius: var(--radius);
      border: 1px solid var(--border); padding: 1.25rem 1.5rem;
    }
    .intro-card .icon {
      font-size: 24px; margin-bottom: 0.5rem;
    }
    .intro-card h3 { font-size: 15px; font-weight: 600; color: var(--text); margin-bottom: 0.3rem; }
    .intro-card p { font-size: 13px; color: var(--muted); line-height: 1.6; }

    /* DIVIDER */
    .divider {
      border: none; border-top: 1px solid var(--border);
      margin: 0;
    }

    /* BOOK A DEMO */
    #book-demo { background: var(--white); }
    .demo-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px; margin-top: 2.5rem;
    }
    .demo-card {
      border-radius: var(--radius); padding: 2rem;
      border: 1px solid var(--border); position: relative;
      transition: transform 0.18s, box-shadow 0.18s;
    }
    .demo-card:hover { transform: translateY(-4px); box-shadow: 0 8px 24px rgba(74,124,111,0.12); }
    .demo-card.premium {
      background: var(--sage-dark); border-color: var(--sage-dark); color: white;
    }
    .demo-card.normal { background: var(--warm); }
    .demo-card .badge {
      display: inline-block; font-size: 11px; font-weight: 600;
      letter-spacing: 1px; text-transform: uppercase;
      padding: 4px 12px; border-radius: 20px; margin-bottom: 1rem;
    }
    .demo-card.premium .badge { background: var(--accent); color: white; }
    .demo-card.normal .badge { background: var(--sage-light); color: var(--sage-dark); }
    .demo-card h3 { font-family: 'DM Serif Display', serif; font-size: 22px; margin-bottom: 0.5rem; }
    .demo-card.premium h3 { color: white; }
    .demo-card.normal h3 { color: var(--sage-dark); }
    .demo-card p { font-size: 14px; line-height: 1.6; margin-bottom: 1.5rem; }
    .demo-card.premium p { color: #a8c4bc; }
    .demo-card.normal p { color: var(--muted); }
    .btn {
      display: inline-block; padding: 11px 24px;
      border-radius: 8px; font-size: 14px; font-weight: 500;
      border: none; cursor: pointer; transition: all 0.18s; text-decoration: none;
    }
    .btn-white { background: white; color: var(--sage-dark); }
    .btn-white:hover { background: var(--sage-light); }
    .btn-sage { background: var(--sage); color: white; }
    .btn-sage:hover { background: var(--sage-dark); }

    /* MEMBERSHIPS */
    #memberships { background: var(--warm); }
    .membership-grid {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px; margin-top: 2.5rem;
    }
    .membership-card {
      background: white; border-radius: var(--radius);
      border: 1px solid var(--border); padding: 2rem 2rem 2.5rem;
      text-align: center; transition: transform 0.18s, box-shadow 0.18s;
    }
    .membership-card:hover { transform: translateY(-4px); box-shadow: 0 8px 24px rgba(74,124,111,0.1); }
    .membership-card.featured {
      border: 2px solid var(--sage); background: var(--sage-light);
    }
    .membership-card .price {
      font-family: 'DM Serif Display', serif;
      font-size: 42px; color: var(--sage-dark);
      margin: 0.75rem 0 0.25rem;
    }
    .membership-card .price span { font-size: 20px; }
    .membership-card .plan-name {
      font-size: 16px; font-weight: 600; color: var(--text); margin-bottom: 0.4rem;
    }
    .membership-card .plan-desc { font-size: 13px; color: var(--muted); margin-bottom: 1.5rem; }
    .membership-card ul {
      list-style: none; text-align: left; margin-bottom: 1.75rem;
    }
    .membership-card ul li {
      font-size: 14px; color: var(--muted); padding: 5px 0;
      border-bottom: 1px solid var(--border);
      display: flex; align-items: center; gap: 8px;
    }
    .membership-card ul li::before { content: '✓'; color: var(--sage); font-weight: 600; }

    /* INTERACT / FORM */
    #interact { background: var(--sage-dark); }
    #interact h2 { color: white; }
    #interact .eyebrow { background: rgba(255,255,255,0.12); color: #9ed4c6; }
    #interact .lead {
      color: #a8c4bc; font-size: 16px; margin-top: 1rem; margin-bottom: 2.5rem;
      max-width: 560px;
    }
    .form-card {
      background: white; border-radius: var(--radius);
      padding: 2.5rem; max-width: 600px;
    }
    .form-group { margin-bottom: 1.5rem; }
    .form-group label {
      display: block; font-size: 14px; font-weight: 500;
      color: var(--text); margin-bottom: 0.5rem;
    }
    .form-group input,
    .form-group textarea {
      width: 100%; padding: 11px 14px;
      border: 1px solid var(--border); border-radius: 8px;
      font-size: 15px; font-family: 'Inter', sans-serif;
      color: var(--text); background: var(--warm);
      transition: border-color 0.18s, box-shadow 0.18s;
      outline: none;
    }
    .form-group input:focus,
    .form-group textarea:focus {
      border-color: var(--sage);
      box-shadow: 0 0 0 3px rgba(74,124,111,0.12);
    }
    .form-group textarea { resize: vertical; min-height: 130px; }
    .form-submit {
      width: 100%; padding: 14px;
      background: var(--sage); color: white;
      border: none; border-radius: 8px;
      font-size: 15px; font-weight: 500; cursor: pointer;
      transition: background 0.2s;
    }
    .form-submit:hover { background: var(--sage-dark); }
    .form-note {
      font-size: 12px; color: var(--muted);
      margin-top: 0.75rem; text-align: center;
    }

    /* SUCCESS MSG */
    .success-msg {
      display: none; background: var(--sage-light);
      border: 1px solid var(--sage); border-radius: 8px;
      padding: 1rem 1.25rem; font-size: 14px; color: var(--sage-dark);
      margin-top: 1rem; text-align: center;
    }

    /* FOOTER */
    footer {
      background: var(--text); color: #a0ada9;
      text-align: center; padding: 2rem;
      font-size: 13px;
    }
    footer a { color: #a0ada9; }

    @media (max-width: 600px) {
      nav { padding: 0 1rem; }
      .nav-links { display: none; }
      section { padding: 3.5rem 1.25rem; }
    }
  </style>
</head>
<body>

<!-- NAV -->
<nav>
  <div class="logo">Therapists</div>
  <ul class="nav-links">
    <li><a href="#introduction">About</a></li>
    <li><a href="#book-demo">Book Demo</a></li>
    <li><a href="#memberships">Memberships</a></li>
    <li><a href="#interact">Contact</a></li>
  </ul>
  <button class="nav-cta" onclick="document.getElementById('interact').scrollIntoView({behavior:'smooth'})">Book a session</button>
</nav>

<!-- INTRODUCTION -->
<section id="introduction">
  <div class="container">
    <span class="eyebrow">Mental health care</span>
    <h1>Introduction to Therapists</h1>
    <p>A therapist is a licensed mental health professional who helps individuals, couples, and families navigate emotional difficulties, behavioral patterns, and life transitions. They use evidence-based talk therapy rather than medication to foster personal insight, develop coping strategies, and improve overall well-being.</p>
    <div class="intro-cards">
      <div class="intro-card">
        <div class="icon">🧠</div>
        <h3>Evidence-based care</h3>
        <p>Therapists use proven methods like CBT, DBT, and mindfulness-based approaches.</p>
      </div>
      <div class="intro-card">
        <div class="icon">🤝</div>
        <h3>Licensed professionals</h3>
        <p>All our therapists are fully licensed and accredited mental health professionals.</p>
      </div>
      <div class="intro-card">
        <div class="icon">💬</div>
        <h3>Talk therapy</h3>
        <p>We focus on conversation and insight, not medication, to help you grow.</p>
      </div>
    </div>
  </div>
</section>

<hr class="divider"/>

<!-- BOOK A DEMO -->
<section id="book-demo">
  <div class="container">
    <span class="eyebrow">Try before you commit</span>
    <h2>Book a Demo Session</h2>
    <div class="demo-grid">
      <div class="demo-card premium">
        <span class="badge">Premium</span>
        <h3>Book a premium demo</h3>
        <p>A full 60-minute session with one of our senior therapists. Includes a personalized care plan outline.</p>
        <button class="btn btn-white" onclick="document.getElementById('interact').scrollIntoView({behavior:'smooth'})">Book premium demo</button>
      </div>
      <div class="demo-card normal">
        <span class="badge">Standard</span>
        <h3>Book a normal demo</h3>
        <p>A 30-minute introductory session to meet your therapist and explore your goals together.</p>
        <button class="btn btn-sage" onclick="document.getElementById('interact').scrollIntoView({behavior:'smooth'})">Book normal demo</button>
      </div>
    </div>
  </div>
</section>

<hr class="divider"/>

<!-- MEMBERSHIPS -->
<section id="memberships">
  <div class="container">
    <span class="eyebrow">Simple pricing</span>
    <h2>Memberships</h2>
    <div class="membership-grid">
      <div class="membership-card featured">
        <div class="plan-name">Premium</div>
        <div class="price"><span>$</span>10</div>
        <div class="plan-desc">per month — full access</div>
        <ul>
          <li>Unlimited session bookings</li>
          <li>Priority therapist matching</li>
          <li>Personalized care plan</li>
          <li>24/7 support chat</li>
        </ul>
        <button class="btn btn-sage" onclick="document.getElementById('interact').scrollIntoView({behavior:'smooth'})">Get started</button>
      </div>
      <div class="membership-card">
        <div class="plan-name">Free</div>
        <div class="price"><span>$</span>0</div>
        <div class="plan-desc">forever — always free</div>
        <ul>
          <li>1 demo session per month</li>
          <li>Access to resources library</li>
          <li>Community forum access</li>
          <li>Email support</li>
        </ul>
        <button class="btn btn-sage" onclick="document.getElementById('interact').scrollIntoView({behavior:'smooth'})">Get started</button>
      </div>
    </div>
  </div>
</section>

<hr class="divider"/>

<!-- INTERACT / FORM -->
<section id="interact">
  <div class="container">
    <span class="eyebrow">Get in touch</span>
    <h2>Interact</h2>
    <p class="lead">Book a premium real-life session with our therapists. Please enter your phone number and medical problems in the form below.</p>
    <div class="form-card">
      <div class="form-group">
        <label for="phone">Phone number</label>
        <input type="tel" id="phone" placeholder="+1 (555) 000-0000" />
      </div>
      <div class="form-group">
        <label for="problems">Medical problems / concerns</label>
        <textarea id="problems" placeholder="Briefly describe what you're experiencing or what you'd like help with..."></textarea>
      </div>
      <button class="form-submit" onclick="handleSubmit()">Book a real-life session</button>
      <p class="form-note">🔒 Your information is private and will only be shared with your assigned therapist.</p>
      <div class="success-msg" id="success-msg">
        ✅ Your session request has been received! We'll reach out to you within 24 hours.
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <p>© 2026 Therapists · Professional mental health care · <a href="mailto:hello@therapists.com">hello@therapists.com</a></p>
</footer>

<script>
  function handleSubmit() {
    const phone = document.getElementById('phone').value.trim();
    const problems = document.getElementById('problems').value.trim();
    if (!phone || !problems) {
      alert('Please fill in both your phone number and medical concerns before submitting.');
      return;
    }
    document.getElementById('success-msg').style.display = 'block';
    document.getElementById('phone').value = '';
    document.getElementById('problems').value = '';
    document.getElementById('success-msg').scrollIntoView({behavior: 'smooth', block: 'nearest'});
  }
</script>
</body>
</html>
