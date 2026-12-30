
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <meta name="description" content="Trent Taylor Farm & Lawn LLC provides professional lawn mowing, landscaping, skid loader services, driveway grading and dirt work in Savannah, Missouri and surrounding areas.">

  <meta name="theme-color" content="#173b29">

  <title>Trent Taylor Farm & Lawn LLC | Savannah, MO</title>

  <style>
    :root {
      --green: #173b29;
      --dark: #10271c;
      --gold: #d6ae58;
      --cream: #f7f7f0;
      --text: #26342b;
      --muted: #69756b;
      --white: #ffffff;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, Helvetica, sans-serif;
      color: var(--text);
      line-height: 1.65;
    }

    a {
      text-decoration: none;
    }

    .container {
      width: min(1120px, 90%);
      margin: auto;
    }

    header {
      background: var(--dark);
      color: white;
      position: sticky;
      top: 0;
      z-index: 10;
    }

    .navigation {
      min-height: 82px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
    }

    .brand {
      color: white;
      font-weight: 800;
      font-size: 19px;
      line-height: 1.25;
    }

    .brand span {
      display: block;
      color: var(--gold);
      font-size: 12px;
      letter-spacing: 2px;
      margin-top: 5px;
    }

    nav {
      display: flex;
      gap: 24px;
      align-items: center;
    }

    nav a {
      color: white;
      font-size: 14px;
      font-weight: bold;
    }

    nav a:hover {
      color: var(--gold);
    }

    .menu-toggle {
      display: none;
      color: white;
      background: transparent;
      border: 1px solid #718276;
      border-radius: 6px;
      padding: 8px 12px;
      font-size: 20px;
      cursor: pointer;
    }

    .hero {
      min-height: 570px;
      background:
        linear-gradient(90deg, rgba(12,35,23,.92), rgba(12,35,23,.43)),
        url("https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=1800&q=85")
        center/cover;
      color: white;
      display: flex;
      align-items: center;
    }

    .hero-content {
      max-width: 720px;
      padding: 90px 0;
    }

    .eyebrow {
      color: var(--gold);
      text-transform: uppercase;
      font-size: 13px;
      font-weight: bold;
      letter-spacing: 3px;
    }

    h1 {
      font-size: clamp(38px, 6vw, 65px);
      line-height: 1.1;
      margin: 18px 0;
    }

    .hero p {
      color: #e0e9e1;
      font-size: 18px;
      max-width: 590px;
      margin-bottom: 30px;
    }

    .button {
      display: inline-block;
      background: var(--gold);
      color: #17271b;
      padding: 14px 24px;
      border-radius: 5px;
      font-weight: bold;
      border: none;
      cursor: pointer;
      font-size: 15px;
    }

    .button:hover {
      background: #e8c875;
    }

    .button-outline {
      border: 1px solid white;
      color: white;
      padding: 13px 23px;
      border-radius: 5px;
      display: inline-block;
      margin-left: 10px;
    }

    section {
      padding: 85px 0;
    }

    .section-heading {
      text-align: center;
      max-width: 650px;
      margin: 0 auto 40px;
    }

    .section-heading h2 {
      color: var(--green);
      font-size: clamp(28px, 4vw, 39px);
      margin: 10px 0;
    }

    .section-heading p {
      color: var(--muted);
    }

    .services {
      background: var(--cream);
    }

    .service-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
    }

    .service-card {
      background: white;
      border-radius: 9px;
      overflow: hidden;
      box-shadow: 0 5px 20px rgba(0,0,0,.06);
    }

    .service-card img {
      width: 100%;
      height: 210px;
      object-fit: cover;
      display: block;
    }

    .service-info {
      padding: 23px;
    }

    .service-info h3 {
      color: var(--green);
      font-size: 21px;
      margin-bottom: 8px;
    }

    .service-info p {
      color: var(--muted);
      font-size: 15px;
    }

    .about {
      background: white;
    }

    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 55px;
      align-items: center;
    }

    .about-image {
      width: 100%;
      height: 390px;
      object-fit: cover;
      border-radius: 10px;
    }

    .about-copy h2 {
      color: var(--green);
      font-size: 36px;
      margin: 12px 0;
    }

    .about-copy p {
      color: var(--muted);
      margin-bottom: 16px;
    }

    .service-area {
      background: var(--green);
      color: white;
      text-align: center;
    }

    .service-area h2 {
      font-size: 35px;
      margin: 10px 0;
    }

    .service-area p {
      color: #d9e5db;
      max-width: 650px;
      margin: 0 auto;
    }

    .contact {
      background: var(--cream);
    }

    .contact-layout {
      display: grid;
      grid-template-columns: .8fr 1.2fr;
      gap: 50px;
      align-items: start;
    }

    .contact-copy h2 {
      font-size: 35px;
      color: var(--green);
      margin: 10px 0;
    }

    .contact-copy p {
      color: var(--muted);
    }

    .contact-form {
      background: white;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 5px 20px rgba(0,0,0,.05);
      display: grid;
      gap: 15px;
    }

    .contact-form label {
      font-weight: bold;
      font-size: 14px;
    }

    .contact-form input,
    .contact-form textarea,
    .contact-form select {
      display: block;
      width: 100%;
      margin-top: 6px;
      padding: 13px;
      border: 1px solid #d5ddd5;
      border-radius: 5px;
      font: inherit;
      background: white;
    }

    .contact-form textarea {
      min-height: 125px;
      resize: vertical;
    }

    .contact-form button {
      width: 100%;
    }

    .form-note {
      font-size: 12px;
      color: var(--muted);
    }

    footer {
      background: var(--dark);
      color: white;
      padding: 35px 0;
      text-align: center;
    }

    footer p {
      color: #c4d1c6;
      font-size: 14px;
      margin-top: 8px;
    }

    @media (max-width: 800px) {
      .menu-toggle {
        display: block;
      }

      nav {
        display: none;
        position: absolute;
        top: 82px;
        left: 0;
        right: 0;
        background: var(--dark);
        padding: 20px;
        flex-direction: column;
      }

      nav.open {
        display: flex;
      }

      .service-grid {
        grid-template-columns: repeat(2, 1fr);
      }

      .about-grid,
      .contact-layout {
        grid-template-columns: 1fr;
      }

      .about-image {
        height: 280px;
      }
    }

    @media (max-width: 520px) {
      .service-grid {
        grid-template-columns: 1fr;
      }

      .hero {
        min-height: 510px;
      }

      .button-outline {
        margin: 12px 0 0;
      }

      section {
        padding: 60px 0;
      }

      .contact-form {
        padding: 20px;
      }
    }
  </style>
</head>

<body>

<header>
  <div class="container navigation">

    <a href="#home" class="brand">
      TRENT TAYLOR
      <span>FARM & LAWN LLC</span>
    </a>

    <button class="menu-toggle"
      aria-label="Open navigation menu"
      aria-expanded="false"
      onclick="toggleMenu()">☰</button>

    <nav id="navigation">
      <a href="#home" onclick="closeMenu()">Home</a>
      <a href="#services" onclick="closeMenu()">Services</a>
      <a href="#about" onclick="closeMenu()">About</a>
      <a href="#contact" onclick="closeMenu()">Contact</a>
    </nav>

  </div>
</header>

<main>

  <section class="hero" id="home">
    <div class="container">
      <div class="hero-content">

        <div class="eyebrow">Savannah, Missouri & Surrounding Areas</div>

        <h1>Taking Care of Your Property, From the Ground Up.</h1>

        <p>
          From keeping your lawn looking its best to tackling
          bigger property projects, Trent Taylor Farm & Lawn LLC
          is here to help.
        </p>

        <a href="#contact" class="button">Request a Quote</a>
        <a href="#services" class="button-outline">Our Services</a>

      </div>
    </div>
  </section>

  <section class="services" id="services">

    <div class="container">

      <div class="section-heading">
        <div class="eyebrow">What We Do</div>
        <h2>Our Services</h2>
        <p>
          Reliable outdoor property services to help keep
          your land looking great and working for you.
        </p>
      </div>

      <div class="service-grid">

        <article class="service-card">
          <img
            src="https://images.unsplash.com/photo-1558904541-efa843a96f01?auto=format&fit=crop&w=900&q=80"
            alt="Freshly mowed green lawn">
          <div class="service-info">
            <h3>Lawn Mowing</h3>
            <p>
              Keep your lawn neat, clean and maintained
              with professional mowing services.
            </p>
          </div>
        </article>

        <article class="service-card">
          <img
            src="https://images.unsplash.com/photo-1416879595882-3373a0480b5b?auto=format&fit=crop&w=900&q=80"
            alt="Beautiful landscaped garden">
          <div class="service-info">
            <h3>Landscaping</h3>
            <p>
              Improve the appearance of your outdoor
              spaces with landscaping services.
            </p>
          </div>
        </article>

        <article class="service-card">
          <img
            src="https://images.unsplash.com/photo-1580901368919-7738efb0f87e?auto=format&fit=crop&w=900&q=80"
            alt="Construction and equipment work">
          <div class="service-info">
            <h3>Skid Loader Services</h3>
            <p>
              Equipment services for property projects,
              material handling and site work.
            </p>
          </div>
        </article>

        <article class="service-card">
          <img
            src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&w=900&q=80"
            alt="Outdoor grading and construction work">
          <div class="service-info">
            <h3>Driveway Grading</h3>
            <p>
              Help improve driveway surfaces and
              address uneven areas with grading work.
            </p>
          </div>
        </article>

        <article class="service-card">
          <img
            src="https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=900&q=80"
            alt="Open land and property">
          <div class="service-info">
            <h3>Dirt Work</h3>
            <p>
              Property improvement and ground work
              for projects big and small.
            </p>
          </div>
        </article>

      </div>
    </div>
  </section>

  <section class="about" id="about">

    <div class="container about-grid">

      <img class="about-image"
        src="https://images.unsplash.com/photo-1500382017468-9049fed747ef?auto=format&fit=crop&w=1200&q=85"
        alt="Beautiful green outdoor property">

      <div class="about-copy">

        <div class="eyebrow">About Our Business</div>

        <h2>Hard Work. Quality Results.</h2>

        <p>
          Trent Taylor Farm & Lawn LLC provides outdoor
          property services in Savannah, Missouri and
          surrounding areas.
        </p>

        <p>
          Whether you need regular lawn mowing,
          landscaping, skid loader services, driveway
          grading or dirt work, we're ready to hear
          about your project.
        </p>

        <a href="#contact" class="button">Let's Talk About Your Project</a>

      </div>
    </div>
  </section>

  <section class="service-area">

    <div class="container">

      <div class="eyebrow">Proudly Serving</div>

      <h2>Savannah, Missouri</h2>

      <p>
        Providing lawn mowing, landscaping and property
        improvement services in Savannah and surrounding
        areas. Contact us to discuss your location and project.
      </p>

    </div>
  </section>

  <section class="contact" id="contact">

    <div class="container contact-layout">

      <div class="contact-copy">

        <div class="eyebrow">Get In Touch</div>

        <h2>Let's Get Your Project Started.</h2>

        <p>
          Looking for lawn mowing, landscaping, skid loader
          services, driveway grading or dirt work?
        </p>

        <p style="margin-top:15px;">
          Fill out the form and tell us a little about
          what you need. We'll be glad to hear from you.
        </p>

        <p style="margin-top:20px;">
          <strong>Service area:</strong><br>
          Savannah, Missouri and surrounding areas
        </p>

      </div>

      <form class="contact-form"
        action="https://formspree.io/f/YOUR_FORM_ID"
        method="POST">

        <label>
          Your Name
          <input type="text" name="name"
            placeholder="Enter your name" required>
        </label>

        <label>
          Email Address
          <input type="email" name="email"
            placeholder="Enter your email" required>
        </label>

        <label>
          Phone Number
          <input type="tel" name="phone"
            placeholder="Enter your phone number">
        </label>

        <label>
          Service Needed
          <select name="service" required>
            <option value="">Choose a service</option>
            <option>Lawn Mowing</option>
            <option>Landscaping</option>
            <option>Skid Loader Services</option>
            <option>Driveway Grading</option>
            <option>Dirt Work</option>
            <option>Other / Multiple Services</option>
          </select>
        </label>

        <label>
          Tell Us About Your Project
          <textarea name="message"
            placeholder="Describe what you need..."
            required></textarea>
        </label>

        <button class="button" type="submit">
          Send Quote Request
        </button>

        <p class="form-note">
          Your information will be used to respond
          to your project inquiry.
        </p>

      </form>

    </div>
  </section>

</main>

<footer>
  <div class="container">
    <h3>TRENT TAYLOR FARM & LAWN LLC</h3>
    <p>
      Lawn Mowing | Landscaping | Skid Loader Services
    </p>
    <p>
      Savannah, Missouri and Surrounding Areas
    </p>
    <p>
      © <span id="year">2026</span>
      Trent Taylor Farm & Lawn LLC. All Rights Reserved.
    </p>
  </div>
</footer>

<script>
  function toggleMenu() {
    const nav = document.getElementById("navigation");
    const button = document.querySelector(".menu-toggle");
    const open = nav.classList.toggle("open");

    button.setAttribute("aria-expanded", open);
    button.setAttribute(
      "aria-label",
      open ? "Close navigation menu" : "Open navigation menu"
    );
  }

  function closeMenu() {
    document.getElementById("navigation").classList.remove("open");
    document.querySelector(".menu-toggle")
      .setAttribute("aria-expanded", "false");
  }

  document.getElementById("year").textContent =
    new Date().getFullYear();
</script>

</body>
</html>
