# dprengineering
DPR Engineering – Manufacturer of LT &amp; HT Busduct Systems
[companyyy.html](https://github.com/user-attachments/files/24210906/companyyy.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>DPR Engineering | LT & HT Busduct Systems</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
*{box-sizing:border-box;}

body{
  margin:0;
  font-family:"Segoe UI", Arial, sans-serif;
  background:#f4f8fb;
  color:#1a1a1a;
}

/* HERO */
.hero{
  height:100vh;
  background:
    linear-gradient(to right, rgba(2,55,104,0.9), rgba(2,55,104,0.6)),
    url("https://images.unsplash.com/photo-1581092160562-40aa08e78837");
  background-size:cover;
  background-position:center;
  display:flex;
  align-items:center;
  padding:0 8%;
  color:white;
}

.hero h1{
  font-size:56px;
  margin-bottom:10px;
}

.hero h3{
  font-weight:400;
  margin-bottom:20px;
}

.hero p{
  font-size:20px;
  max-width:600px;
  line-height:1.6;
}

.hero a{
  display:inline-block;
  margin-top:30px;
  padding:14px 34px;
  background:#1ea0ff;
  color:white;
  text-decoration:none;
  font-weight:bold;
  border-radius:4px;
}

/* SECTION */
section{
  padding:80px 8%;
}

h2{
  font-size:38px;
  color:#023768;
  margin-bottom:25px;
}

/* ABOUT */
.about{
  display:flex;
  flex-wrap:wrap;
  gap:40px;
  align-items:center;
}

.about img{
  width:100%;
  max-width:520px;
  border-radius:10px;
}

.about-text{
  font-size:18px;
  line-height:1.7;
}

/* SERVICES */
.services{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:30px;
}

.card{
  background:white;
  border-radius:10px;
  overflow:hidden;
  box-shadow:0 10px 25px rgba(0,0,0,0.08);
}

.card img{
  width:100%;
  height:190px;
  object-fit:cover;
}

.card div{
  padding:22px;
}

.card h3{
  color:#023768;
}

/* WHY US */
.why{
  background:#023768;
  color:white;
}

.why-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:25px;
}

.why-box{
  background:rgba(255,255,255,0.12);
  padding:28px;
  border-radius:8px;
}

/* CONTACT */
.contact{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:30px;
}

.contact-box{
  background:white;
  padding:28px;
  border-radius:10px;
  box-shadow:0 8px 18px rgba(0,0,0,0.1);
}

.contact-box h3{
  color:#023768;
}

/* FOOTER */
footer{
  background:#01294d;
  color:#cfd8e3;
  text-align:center;
  padding:25px;
  font-size:14px;
}

/* WHATSAPP */
.whatsapp{
  position:fixed;
  bottom:20px;
  right:20px;
  background:#25D366;
  color:white;
  font-size:26px;
  padding:14px 18px;
  border-radius:50%;
  text-decoration:none;
  box-shadow:0 6px 18px rgba(0,0,0,0.3);
  z-index:999;
}
.whatsapp:hover{
  background:#1ebe5d;
}
</style>
</head>

<body>

<!-- HERO -->
<div class="hero">
  <div>
    <h1>DPR Engineering</h1>
    <h3>Manufacturer of LT & HT Busduct Systems</h3>
    <p>
      Delivering safe, efficient, and high-performance electrical power
      distribution solutions for industrial and commercial applications.
    </p>
    <a href="#contact">Contact Us</a>
  </div>
</div>

<!-- ABOUT -->
<section>
  <h2>About DPR Engineering</h2>
  <div class="about">
    <img src="https://images.unsplash.com/photo-1581092334554-8f6c6c25d8e5">
    <div class="about-text">
      DPR Engineering is a Chennai-based electrical engineering company
      specializing in LT & HT Busduct Systems.
      <br><br>
      We focus on quality-driven manufacturing, safety compliance,
      and reliable power distribution for factories, commercial buildings,
      and infrastructure projects.
    </div>
  </div>
</section>

<!-- SERVICES -->
<section style="background:#eaf3fb">
  <h2>Our Services</h2>
  <div class="services">

    <div class="card">
      <img src="https://images.unsplash.com/photo-1581090700227-1e37b190418e">
      <div>
        <h3>LT Busduct Systems</h3>
        <p>High-efficiency low tension busducts designed for safe power distribution.</p>
      </div>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1600607687071-0ac6d4b7a4db">
      <div>
        <h3>HT Busduct Systems</h3>
        <p>Robust high tension busduct systems for demanding industrial environments.</p>
      </div>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1600880292089-90a7e086ee0c">
      <div>
        <h3>Installation & Commissioning</h3>
        <p>End-to-end installation, testing, and commissioning services.</p>
      </div>
    </div>

    <div class="card">
      <img src="https://images.unsplash.com/photo-1581093588401-12f9b1f3b9c6">
      <div>
        <h3>Maintenance & Support</h3>
        <p>Reliable after-sales maintenance ensuring long-term performance.</p>
      </div>
    </div>

  </div>
</section>

<!-- WHY US -->
<section class="why">
  <h2>Why Choose Us</h2>
  <div class="why-grid">
    <div class="why-box">✔ ISO-standard manufacturing</div>
    <div class="why-box">✔ Experienced engineering team</div>
    <div class="why-box">✔ High safety & quality compliance</div>
    <div class="why-box">✔ On-time project delivery</div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <h2>Contact Details</h2>
  <div class="contact">

    <div class="contact-box">
      <h3>Email</h3>
      <p>dprengineering22@gmail.com</p>
    </div>

    <div class="contact-box">
      <h3>Phone</h3>
      <p>+91 90808 28108</p>
    </div>

    <div class="contact-box">
      <h3>Address</h3>
      <p>
        Plot No.257, Arch Anthoniyar Nagar,<br>
        Kollumedu, Vellanur, Avadi,<br>
        Chennai – 600062, Tamil Nadu
      </p>
    </div>

    <div class="contact-box">
      <h3>Location</h3>
      <iframe
        src="https://www.google.com/maps?q=Avadi,Chennai&output=embed"
        width="100%"
        height="230"
        style="border:0;border-radius:8px;"
        loading="lazy">
      </iframe>
    </div>

  </div>
</section>

<footer>
© 2025 DPR Engineering | Powered by Trust & Technology
</footer>

<!-- WHATSAPP -->
<a href="https://wa.me/919080828108" target="_blank" class="whatsapp">💬</a>

</body>
</html>
