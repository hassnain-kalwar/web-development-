<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Educators | Shaping Future Leaders</title>
    <link rel="stylesheet" href="style.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<style>
    :root {
    --primary: #2c3e50;
    --accent: #3498db;
    --soft-bg: #f8f9fa;
    --text: #333;
    --white: #ffffff;
    --transition: all 0.3s ease;
}

* { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Roboto, sans-serif; }

body { background: var(--soft-bg); color: var(--text); line-height: 1.6; }

/* Sticky Navbar */

#navbar {
    backdrop-filter: blur(10px);
   
    background: linear-gradient(rgb(161 56 56 / 50%), rgb(87 68 192 / 50%)), url(https://images.unsplash.com/photo-1523050854058-8df90110c9f1?auto=format&fit=crop&w=1350&q=80);
    border-bottom: 1px solid rgba(255, 255, 255, 0.2);
    padding: 1rem 2rem;
    position: sticky;
    top: 0;
    z-index: 1000;
}

.navbar-container {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.nav-links {
    display: flex;
    list-style: none;
    gap: 2rem;
}

.nav-links a {
    color: black;
    text-decoration: none;
    font-weight: 500;
    transition: color 0.3s ease;
}

.nav-links a:hover {
    color: lightgray;
}

.logo { font-size: 1.5rem; font-weight: 800; color: var(--primary); }
.logo span { color: var(--accent); }

/* .nav-links { display: flex; list-style: none; }
.nav-links li a { 
    text-decoration: none; 
    color: var(--primary); 
    margin-left: 2rem; 
    font-weight: 500;
    transition: var(--transition);
}
.nav-links li a:hover { color: var(--accent); } */

/* Hero Section */
.hero {
   height: 45vh;
   
      background: linear-gradient(rgb(76 64 64 / 50%), rgb(152 144 196 / 50%)), url(https://images.unsplash.com/photo-1523050854058-8df90110c9f1?auto=format&fit=crop&w=1350&q=80);
    background-size: cover;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: white;
}

.hero h1 { font-size: 3.5rem; margin-bottom: 1rem; }

/* Responsive Form */
.modern-form {
    max-width: 800px;
    margin: 0 auto;
    background: white;
    padding: 2rem;
    border-radius: 12px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.05);
}

.form-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 15px;
    margin-bottom: 15px;
}

input, select, textarea {
    width: 100%;
    padding: 12px;
    border: 1px solid #ddd;
    border-radius: 6px;
    outline: none;
}

/* Mobile Adjustments */
@media (max-width: 768px) {

 body {
        font-size: 14px;
    }

    nav {
        padding: 0.75rem 1rem;
    }

    .navbar-container {
        flex-direction: column;
        gap: 1rem;
    }

    .nav-links {
        gap: 1rem;
        /* font-size: 0.9rem; */
    }

   p{
        padding-bottom: 33px;
   }
    .form-grid { grid-template-columns: 1fr; }
        .hero h1 {
        font-size: 26px;
}

}

</style>
<body>
    <nav id="navbar">
        <div class="nav-container">
            <div class="logo">The <span>Educators</span></div>
            <div id="nav-links">
            <ul class="nav-links" >
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#academics">Academics</a></li>
                <li><a href="#facilities">Facilities</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            </div>
           
        </div>
    </nav>

    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Excellence in Education</h1>
            <p>Empowering students to achieve their full potential through innovation and values.</p>
            <div class="hero-btns">
                <a href="#contact" class="btn-primary">Admissions Open</a>
                <a href="#about" class="btn-secondary">Learn More</a>
            </div>
        </div>
    </section>

    <section id="admission-form" class="section">
        <div class="container">
            <h2 class="section-title">Inquiry Form</h2>
            <form id="inquiryForm" class="modern-form">
                <div class="form-grid">
                    <input type="text" id="fullName" placeholder="Student Full Name" required>
                    <input type="text" id="parentName" placeholder="Parent/Guardian Name" required>
                    <input type="email" id="email" placeholder="Email Address" required>
                    <input type="tel" id="phone" placeholder="Phone Number" required>
                    <select id="classLevel">
                        <option value="">Select Class Applying For</option>
                        <option value="primary">Primary</option>
                        <option value="secondary">Secondary</option>
                        <option value="higher">Higher Secondary</option>
                    </select>
                </div>
                <textarea id="message" rows="5" placeholder="Your Message"></textarea>
                <button type="submit" class="btn-submit">Submit Inquiry</button>
            </form>
            <div id="form-success" class="hidden">Thank you! Your inquiry has been sent to our team.</div>
        </div>
    </section>

    <footer>
        <div class="footer-content">
            <p>&copy; 2026 The Educators. All Rights Reserved.</p>
            <div class="socials">
                <a href="https://instagram.com/hvssnain_"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fab fa-facebook"></i></a>
                <a href="#"><i class="fab fa-linkedin"></i></a>
            </div>
        </div>
    </footer>

    <script src="script.js">
     

    </script>
</body>
</html>
