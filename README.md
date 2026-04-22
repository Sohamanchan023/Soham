<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>My Website</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <!-- NAVIGATION -->
  <nav>
    <div class="nav-logo">MyWebsite</div>
    <ul class="nav-links">
      <li><a href="#about">About</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <!-- HERO SECTION -->
  <section class="hero">
    <h1>Hi, I'm <span class="highlight">Your Name</span> 👋</h1>
    <p>Welcome to my website. I build cool things on the internet.</p>
    <a href="#contact" class="btn">Get in Touch</a>
  </section>

  <!-- ABOUT SECTION -->
  <section id="about" class="section">
    <h2>About Me</h2>
    <p>
      I'm a passionate developer/creator based in [Your City]. 
      I love building websites, learning new skills, and sharing 
      what I know with the world.
    </p>
  </section>

  <!-- PROJECTS SECTION -->
  <section id="projects" class="section dark-bg">
    <h2>My Projects</h2>
    <div class="cards">

      <div class="card">
        <h3>Project One</h3>
        <p>A short description of what this project does and what you built it with.</p>
        <a href="#" class="btn-small">View Project</a>
      </div>

      <div class="card">
        <h3>Project Two</h3>
        <p>A short description of what this project does and what you built it with.</p>
        <a href="#" class="btn-small">View Project</a>
      </div>

      <div class="card">
        <h3>Project Three</h3>
        <p>A short description of what this project does and what you built it with.</p>
        <a href="#" class="btn-small">View Project</a>
      </div>

    </div>
  </section>

  <!-- CONTACT SECTION -->
  <section id="contact" class="section">
    <h2>Contact Me</h2>
    <p>Have a question or want to work together? Reach out!</p>
    <p>📧 <a href="mailto:your@email.com">your@email.com</a></p>
  </section>

  <!-- FOOTER -->
  <footer>
    <p>Built with ❤️ and hosted on GitHub Pages</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
