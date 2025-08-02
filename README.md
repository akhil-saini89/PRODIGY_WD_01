# PRODIGY_WD_01
Hi team! 👋  This is my first task submission as a Web Development Intern at Prodigy InfoTech. I’ve implemented a responsive navigation menu using HTML, CSS, and JavaScri
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Interactive Navigation Menu - ProDigy Infotech</title>
  <style>
    body, html {
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', sans-serif;
      scroll-behavior: smooth;
    }

    /* Fixed Navigation Menu */
    .navbar {
      position: fixed;
      top: 0;
      width: 100%;
      background: linear-gradient(to right, #007BFF, #00BFFF); /* Blue Gradient */
      padding: 15px 30px;
      color: white;
      display: flex;
      justify-content: space-between;
      align-items: center;
      z-index: 999;
      transition: background-color 0.3s ease, box-shadow 0.3s ease;
    }

    .navbar.scrolled {
      background-color: #003f7f; /* Darker blue when scrolled */
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
    }

    .navbar h1 {
      margin: 0;
      font-size: 1.5em;
    }

    .nav-links {
      list-style: none;
      display: flex;
      gap: 20px;
    }

    .nav-links li {
      display: inline;
    }

    .nav-links a {
      color: white;
      text-decoration: none;
      font-weight: 500;
      padding: 5px 10px;
      border-radius: 5px;
      transition: background 0.3s ease, color 0.3s ease;
    }

    .nav-links a:hover {
      background: white;
      color: #007BFF;
    }

    /* Dummy content to scroll */
    section {
      padding: 100px 20px;
      margin-top: 80px;
    }

    .circle {
      width: 100px;
      height: 100px;
      background: radial-gradient(circle, #00BFFF, #007BFF);
      border-radius: 50%;
      margin: 20px auto;
    }

    .square {
      width: 100px;
      height: 100px;
      background: linear-gradient(to bottom right, #007BFF, #00BFFF);
      margin: 20px auto;
    }
  </style>
</head>
<body>

  <!-- Navigation Bar -->
  <nav class="navbar" id="navbar">
    <h1>ProDigy Infotech</h1>
    <ul class="nav-links">
      <li><a href="#task">Task</a></li>
      <li><a href="#design">Design</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <!-- Page Content -->
  <section id="task">
    <h2>Task-01: Responsive Landing Page</h2>
    <p>Scroll down to see color change on navbar.</p>
    <div class="square"></div>
    <div class="circle"></div>
    <div class="square"></div>
    <div class="circle"></div>
  </section>

  <section id="design">
    <h2>Design Samples</h2>
    <div class="square"></div>
    <div class="circle"></div>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <p>Email: support@prodigyinfotech.com</p>
  </section>

  <!-- JavaScript for Scroll Interaction -->
  <script>
    const navbar = document.getElementById('navbar');
    window.addEventListener('scroll', () => {
      if (window.scrollY > 50) {
        navbar.classList.add('scrolled');
      } else {
        navbar.classList.remove('scrolled');
      }
    });
  </script>

</body>
</html>
