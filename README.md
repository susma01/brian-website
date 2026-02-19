<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Discover Kenya</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #f4f6f9;
      color: #333;
      line-height: 1.6;
    }

    /* Navigation */
    nav {
      background: #003049;
      padding: 15px 50px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    nav h2 {
      color: white;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 20px;
      font-weight: 500;
    }

    nav a:hover {
      color: #fcbf49;
    }

    /* Hero Section */
    .hero {
      text-align: center;
      padding: 60px 20px;
      background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), 
                  url("kabiyet landscape.png") center/cover;
      color: white;
    }

    .hero h1 {
      font-size: 48px;
      margin-bottom: 15px;
    }

    .hero p {
      font-size: 20px;
    }

    /* Main Content */
    .container {
      padding: 50px;
      text-align: center;
    }

    .places {
      display: flex;
      justify-content: center;
      gap: 30px;
      margin-top: 30px;
      flex-wrap: wrap;
    }

    .card {
      background: white;
      padding: 25px;
      width: 250px;
      border-radius: 10px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
      transition: 0.3s;
    }

    .card:hover {
      transform: translateY(-10px);
    }

    .card h3 {
      margin-bottom: 10px;
      color: #003049;
    }

    /* Button */
    .btn {
      display: inline-block;
      margin-top: 20px;
      padding: 10px 20px;
      background: #f77f00;
      color: white;
      text-decoration: none;
      border-radius: 5px;
      font-weight: bold;
    }

    .btn:hover {
      background: #d62828;
    }

    /* Footer */
    footer {
      background: #003049;
      color: white;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }

    footer a {
      color: #fcbf49;
      text-decoration: none;
    }

  </style>
</head>

<body>

  <nav>
    <h2>Susma Travels</h2>
    <div>
      <a href="#">Home</a>
      <a href="#">Places</a>
      <a href="#">Contact</a>
    </div>
  </nav>

  <section class="hero">
    <h1>Explore the Beauty of Kenya</h1>
    <p>Experience nature, culture, and adventure like never before.</p>
    <a href="https://www.susmat.com" class="btn">Visit Our Website</a>
  </section>

  <section class="container">
    <h2>Top Places to Visit</h2>

    <div class="places">
      <div class="card">
        <h3>Plaza</h3>
        <p>A vibrant place full of life and culture.</p>
      </div>

      <div class="card">
        <h3>Lobo Village</h3>
        <p>Experience authentic village life and traditions.</p>
      </div>

      <div class="card">
        <h3>Tuisuswa Resort</h3>
        <p>Relax and enjoy breathtaking landscapes.</p>
      </div>
    </div>
  </section>

  <footer>
    <p>Contact us: <a href="mailto:info@briansusma.com">info@briansusma.com</a></p>
    <p>&copy; 2026 Susma Travels. All rights reserved.</p>
  </footer>

</body>
</html>
