<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>River North Chicago</title>
  
  
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
  
  body {
      font-family: "Poppins", sans-serif;
      background-color: #f0f4f7;
      color: #333;
      scroll-behavior: smooth;
    }
   
   nav {
      background-color: #1f2a44;
      color: white;
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1rem 2rem;
      position: sticky;
      top: 0;
      z-index: 100;
    }
 
   nav h1 {
      font-size: 1.5rem;
    }
  
   nav a {
      color: white;
      margin-left: 20px;
      text-decoration: none;
      font-weight: bold;
      transition: color 0.3s;
    }
  
   nav a:hover {
      color: #a3c4f3;
    }
   
    section {
      min-height: 100vh;
      padding: 3rem 2rem;
    }
   
    footer {
      background-color: #1f2a44;
      color: white;
      text-align: center;
      padding: 1rem;
      font-size: 0.9rem;
    }
    
    /* Home Section */
    
    #home {
      background: linear-gradient(rgba(0,0,0,0.45), rgba(0,0,0,0.45)),
        url('https://images.unsplash.com/photo-1544197150-b99a580bb7a8?auto=format&fit=crop&w=1600&q=80')
        center/cover no-repeat;
      color: white;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
    }
   
   #home h2 {
      font-size: 3rem;
      margin-bottom: 1rem;
    }
  
  #home p {
      max-width: 600px;
      line-height: 1.6;
    }
  
  #home button {
      background: #a3c4f3;
      color: #1f2a44;
      border: none;
      padding: 12px 25px;
      font-size: 1rem;
      border-radius: 5px;
      margin-top: 20px;
      cursor: pointer;
      transition: 0.3s;
    }
  
  #home button:hover {
      background-color: #8fb7ee;
    }
  
  /* Classification Section */
    #classification {
      background: #e9f1fa;
    }
  
  #classification h2 {
      text-align: center;
      color: #1f2a44;
      margin-bottom: 2rem;
    }
    
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.5rem;
      margin-top: 1rem;
    }
    
    .card {
      background: white;
      border-radius: 12px;
      box-shadow: 0 3px 6px rgba(0,0,0,0.15);
      overflow: hidden;
      text-align: center;
      transition: transform 0.3s;
    }
    
    .card:hover {
      transform: scale(1.03);
    }
    
    .card img {
      width: 100%;
      height: 220px;
      object-fit: cover;
    }
    
    .card h3 {
      margin: 0.5rem 0 0;
      color: #1f2a44;
    }
    
    .card p {
      padding: 0 1rem 1rem;
      color: #555;
    }
   
   /* About Section */
    #about {
      background: #fff;
    }

   #about h2 {
      text-align: center;
      color: #1f2a44;
      margin-bottom: 1rem;
    }

    .about-content {
      max-width: 800px;
      margin: auto;
      line-height: 1.6;
      text-align: center;
      color: #444;
    }

    .contact {
      margin-top: 2rem;
      text-align: center;
    }
    
    .contact p {
      margin: 0.3rem 0;
    }
  </style>
</head>
<body>

  <!-- HOME PAGE -->
  <section id="home">
    <nav>
      <h1>River North Chicago</h1>
      <div>
        <a href="#home">Home</a>
        <a href="#classification">Highlights</a>
        <a href="#about">About</a>
      </div>
    </nav>
    <div>
      <h2>Welcome to River North</h2>
      <p>Explore one of Chicago’s most vibrant neighborhoods — known for its art galleries, nightlife, restaurants, and stunning architecture.</p>
      <button onclick="document.querySelector('#classification').scrollIntoView({behavior:'smooth'})">Explore River North</button>
    </div>

   <footer>
      <p>© 2025 River North Chicago | All Rights Reserved</p>
    </footer>
  </section>

  <!-- HIGHLIGHTS PAGE -->
  <section id="classification">
    <nav>
      <h1>River North Chicago</h1>
      <div>
        <a href="#home">Home</a>
        <a href="#classification">Highlights</a>
        <a href="#about">About</a>
      </div>
    </nav>

   <h2>Neighborhood Highlights</h2>
    <div class="grid">

   <div class="card">
        <img src="https://s3-media0.fl.yelpcdn.com/bphoto/utjJpcoK8_XqZ1ihBJT8pg/o.jpg" alt="Art Galleries">
        <h3>Art Galleries</h3>
        <p>River North is Chicago’s art hub, home to dozens of contemporary galleries displaying local and international talent.</p>
      </div>

   <div class="card">
        <img src="https://images.unsplash.com/photo-1556740749-887f6717d7e4?auto=format&fit=crop&w=800&q=80" alt="Nightlife">
        <h3>Nightlife & Lounges</h3>
        <p>From rooftop views to underground lounges, River North has some of the most exciting nightlife in the city.</p>
      </div>

   <div class="card">
        <img src="https://nomsmagazine.com/wp-content/uploads/2023/02/The-Smith-interior-thesmithrestaurant-1-800x472.jpg" alt="Restaurants">
        <h3>Top-Tier Restaurants</h3>
        <p>Experience world-class dining ranging from luxury steakhouses to stylish global cuisine spots.</p>
      </div>

   </div>
  </section>

  <!-- ABOUT SECTION -->
  <section id="about">
    <nav>
      <h1>River North Chicago</h1>
      <div>
        <a href="#home">Home</a>
        <a href="#classification">Highlights</a>
        <a href="#about">About</a>
      </div>
    </nav>

   <h2>About River North</h2>
    <div class="about-content">
      <p>River North is a bustling Chicago neighborhood known for its artistic energy, luxury living, rich history, and vibrant urban culture. With its mix of creativity, architecture, and social life, it stands as one of the city’s most iconic districts.</p>

   <div class="contact">
        <p>Contact: rivernorth-info@example.com</p>
        <p>Follow for updates, photos, and city highlights.</p>
      </div>
    </div>
  </section>

  <footer>
    <p>© 2025 River North Chicago | All Rights Reserved</p>
  </footer>

</body>
</html>