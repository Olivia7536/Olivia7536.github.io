<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>ExpertJourneys | Elevating Travel Through Expertise</title>
  <link rel="stylesheet" href="styles.css"/>
</head>

<body>

  <!-- HEADER -->
  <header>
    <div class="logo">ExpertJourneys</div>
    <nav>
      <a href="#home">Home</a>
      <a href="#explore">Explore Experts</a>
      <a href="#how">How It Works</a>
      <a href="#destinations">Destinations</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- HERO -->
  <section id="home" class="hero">
    <h1>Elevating Travel Through Expertise 🌍</h1>
    <p>Connect with trusted tour guides, chefs, safari polers, travel agents, artisans & hospitality professionals.</p>

    <div class="search-bar">
      <input type="text" placeholder="Search experts..."/>
      <button>Search</button>
    </div>

    <div class="cta-buttons">
      <button class="primary">Explore Experts</button>
      <button class="secondary">Join as Expert</button>
    </div>
  </section>

  <!-- EXPLORE -->
  <section id="explore">
    <h2>Explore Experts</h2>
    <div class="cards">
      <div class="card">Tour Guides</div>
      <div class="card">Chefs</div>
      <div class="card">Travel Agents</div>
      <div class="card">Safari Polers</div>
      <div class="card">Local Artisans</div>
    </div>
  </section>

  <!-- HOW IT WORKS -->
  <section id="how">
    <h2>How It Works</h2>
    <div class="steps">
      <div>1. Create Profile</div>
      <div>2. Get Verified</div>
      <div>3. Get Discovered</div>
      <div>4. Get Booked</div>
    </div>
  </section>

  <!-- DESTINATIONS -->
  <section id="destinations">
    <h2>Destinations</h2>
    <p>Botswana 🇧🇼 | South Africa 🇿🇦 | Kenya 🇰🇪 | Global 🌍</p>
  </section>

  <!-- ABOUT -->
  <section id="about">
    <h2>About Us</h2>
    <p>
      ExpertJourneys connects travelers with verified tourism professionals to create
      meaningful, safe, and personalized travel experiences.
    </p>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <h2>Contact & Support</h2>

    <p>📞 +267 752 61282 / 718 68310</p>
    <p>📧 expertjourneys@gmail.com</p>
    <p>📍 Thamaga – Sau Boseja Ward, Botswana</p>

    <p>📱 Socials: Instagram | Facebook | TikTok → @exprtjourneys</p>
  </section>

  <!-- FOOTER -->
  <footer>
    <p>© 2026 ExpertJourneys. All rights reserved.</p>
  </footer>

</body>
</html>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f6f1eb;
  color: #3b2a1a;
}

/* HEADER */
header {
  background: #4b2e1e;
  color: white;
  display: flex;
  justify-content: space-between;
  padding: 15px 30px;
  align-items: center;
}

.logo {
  font-size: 20px;
  font-weight: bold;
}

nav a {
  color: white;
  margin: 0 10px;
  text-decoration: none;
}

/* HERO */
.hero {
  text-align: center;
  padding: 80px 20px;
  background: #6b3f2a;
  color: white;
}

.search-bar {
  margin-top: 20px;
}

.search-bar input {
  padding: 10px;
  width: 250px;
  border: none;
}

.search-bar button {
  padding: 10px;
  background: #3b2a1a;
  color: white;
  border: none;
}

.cta-buttons {
  margin-top: 20px;
}

button.primary {
  background: #3b2a1a;
  color: white;
  padding: 10px 15px;
  border: none;
}

button.secondary {
  background: white;
  color: #3b2a1a;
  padding: 10px 15px;
  border: none;
}

/* SECTIONS */
section {
  padding: 60px 20px;
  text-align: center;
}

h2 {
  color: #4b2e1e;
}

/* CARDS */
.cards {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 15px;
}

.card {
  background: white;
  padding: 20px;
  width: 150px;
  border-left: 5px solid #6b3f2a;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

/* STEPS */
.steps div {
  margin: 10px;
  padding: 10px;
  background: #fff;
  display: inline-block;
}

/* FOOTER */
footer {
  background: #3b2a1a;
  color: white;
  text-align: center;
  padding: 15px;
