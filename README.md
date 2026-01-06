<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dbreezy Photo Studio</title>
  <meta name="description" content="Dbreezy Photo Studio – Professional photography for portraits, lifestyle, events and creative shoots." />
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    *{box-sizing:border-box}
    body{margin:0;font-family:'Montserrat',sans-serif;background:#0b0b0b;color:#f5f5f5;line-height:1.6}
    a{text-decoration:none;color:#f5f5f5}
    img{max-width:100%;display:block}header{position:fixed;top:0;width:100%;background:rgba(0,0,0,.85);backdrop-filter:blur(6px);padding:20px 40px;display:flex;justify-content:space-between;align-items:center;z-index:1000}
nav a{margin-left:20px;font-size:14px;opacity:.85}
nav a:hover{opacity:1}

.hero{min-height:100vh;display:flex;align-items:center;padding:120px 40px 60px;background:linear-gradient(rgba(0,0,0,.65),rgba(0,0,0,.65)),url('https://images.unsplash.com/photo-1529626455594-4ff0802cfb7e');background-size:cover;background-position:center}
.hero h1{font-size:52px;max-width:700px}
.hero p{color:#ccc;margin-top:15px}

.btn{display:inline-block;margin-top:30px;padding:14px 32px;border:1px solid #fff;font-size:14px;transition:.3s}
.btn:hover{background:#fff;color:#000}

section{padding:90px 40px}
h2{font-size:32px;margin-bottom:40px}

.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:30px}
.card{background:#111;padding:30px;border:1px solid #222}

.portfolio img{height:300px;object-fit:cover}

.about{max-width:900px}

.booking{max-width:700px}
form input,form textarea{width:100%;padding:14px;margin-bottom:15px;background:#111;border:1px solid #222;color:#fff;font-family:'Montserrat'}
form button{width:100%;padding:16px;background:#fff;color:#000;border:none;font-weight:600;cursor:pointer}

footer{text-align:center;padding:50px 20px;border-top:1px solid #222;color:#aaa}

@media(max-width:768px){
  .hero h1{font-size:38px}
  header{padding:15px 20px}
}

  </style>
</head>
<body><header>
  <strong>Dbreezy Photo Studio</strong>
  <nav>
    <a href="#home">Home</a>
    <a href="#portfolio">Portfolio</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#book">Book</a>
    <a href="#contact">Contact</a>
  </nav>
</header><section class="hero" id="home">
  <div>
    <h1>I capture moments that tell real stories.</h1>
    <p>Portraits • Lifestyle • Events • Creative Shoots</p>
    <a class="btn" href="#portfolio">View Portfolio</a>
    <a class="btn" href="#book">Book a Shoot</a>
  </div>
</section><section id="services">
  <h2>Why Choose Me</h2>
  <div class="grid">
    <div class="card">Creative & professional delivery</div>
    <div class="card">Clean, high-quality edits</div>
    <div class="card">Comfortable shooting experience</div>
    <div class="card">Fast turnaround time</div>
  </div>
</section><section id="portfolio">
  <h2>Portfolio</h2>
  <div class="grid portfolio">
    <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e" alt="Portrait">
    <img src="https://images.unsplash.com/photo-1492562080023-ab3db95bfbce" alt="Lifestyle">
    <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee" alt="Event">
    <img src="https://images.unsplash.com/photo-1526170375885-4d8ecf77b99f" alt="Creative">
  </div>
</section><section id="about">
  <h2>About Me</h2>
  <div class="about">
    <p>I’m Dbreezy, a professional photographer passionate about capturing moments in their most natural and creative form.</p>
    <p>My style focuses on storytelling, clean compositions, and bringing out real emotions in every frame. Whether it’s a personal portrait, a brand shoot, or a special event, I make sure every session feels comfortable and every image feels intentional.</p>
  </div>
</section><section id="book">
  <h2>Book a Shoot</h2>
  <div class="booking">
    <form onsubmit="sendWhatsApp();return false;">
      <input type="text" id="name" placeholder="Full Name" required>
      <input type="text" id="shoot" placeholder="Type of Shoot" required>
      <input type="date" id="date" required>
      <input type="text" id="location" placeholder="Location" required>
      <textarea id="details" placeholder="Extra details"></textarea>
      <button type="submit">Send Booking Request</button>
    </form>
  </div>
</section><section id="contact">
  <h2>Contact</h2>
  <p>Instagram: <a href="https://instagram.com/dbree_zy___" target="_blank">@dbree_zy___</a></p>
  <p>WhatsApp available for bookings</p>
</section><footer>
  © Dbreezy Photo Studio<br>
  Capturing moments. Creating memories.
</footer><script>
  function sendWhatsApp(){
    const name=document.getElementById('name').value;
    const shoot=document.getElementById('shoot').value;
    const date=document.getElementById('date').value;
    const location=document.getElementById('location').value;
    const details=document.getElementById('details').value;

    const text=`Hello Dbreezy Photo Studio 👋🏽%0A%0AMy name is ${name}.%0AI'd like to book a ${shoot} shoot.%0APreferred date: ${date}%0ALocation: ${location}%0A%0A${details}`;
    window.open(`https://wa.me/234XXXXXXXXXX?text=${text}`,'_blank');
  }
</script></body>
</html>
