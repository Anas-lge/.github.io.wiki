Welcome to the .github.io wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sanaya Establishment | We Build Differently</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #00539B;
            --secondary: #0083B0;
            --accent: #FFA500;
            --dark: #1A2A36;
            --light: #F8F9FA;
            --gray: #6C757D;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
            overflow-x: hidden;
        }
        
        html {
            scroll-behavior: smooth;
            scroll-padding-top: 80px;
        }
        
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header Styles */
        header {
            background-color: white;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
        }
        
        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
            position: relative;
        }
        
        .logo {
            display: flex;
            align-items: center;
        }
        
        .logo h1 {
            font-size: 1.8rem;
            color: var(--primary);
            font-weight: 700;
        }
        
        .logo span {
            color: var(--accent);
            font-weight: 600;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 30px;
        }
        
        nav ul li a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            font-size: 1rem;
            transition: color 0.3s;
            position: relative;
        }
        
        nav ul li a:hover {
            color: var(--primary);
        }
        
        nav ul li a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background-color: var(--primary);
            transition: width 0.3s;
        }
        
        nav ul li a:hover::after {
            width: 100%;
        }
        
        .mobile-toggle {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--primary);
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0, 83, 155, 0.9), rgba(0, 131, 176, 0.8)), url('https://images.unsplash.com/photo-1504307651254-35680f356dfd?ixlib=rb-4.0.3&auto=format&fit=crop&w=1920&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 120px 20px;
            position: relative;
        }
        
        .hero-content {
            max-width: 800px;
            margin: 0 auto;
            position: relative;
            z-index: 2;
        }
        
        .hero h2 {
            font-size: 3.5rem;
            margin-bottom: 20px;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 2px;
            text-shadow: 0 2px 4px rgba(0,0,0,0.3);
        }
        
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
            text-shadow: 0 1px 2px rgba(0,0,0,0.3);
        }
        
        .btn {
            display: inline-block;
            padding: 12px 30px;
            background-color: var(--accent);
            color: white;
            text-decoration: none;
            border-radius: 4px;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }
        
        .btn:hover {
            background-color: #e69500;
            transform: translateY(-3px);
            box-shadow: 0 7px 15px rgba(0,0,0,0.2);
        }
        
        /* About Section */
        .about {
            padding: 100px 0;
            background-color: white;
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 50px;
        }
        
        .section-title h2 {
            font-size: 2.5rem;
            color: var(--primary);
            position: relative;
            display: inline-block;
            padding-bottom: 15px;
        }
        
        .section-title h2::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100px;
            height: 3px;
            background-color: var(--accent);
        }
        
        .about-content {
            display: flex;
            align-items: center;
            gap: 50px;
        }
        
        .about-text {
            flex: 1;
        }
        
        .about-text p {
            margin-bottom: 20px;
            font-size: 1.1rem;
            line-height: 1.8;
        }
        
        .about-image {
            flex: 1;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }
        
        .about-image img {
            width: 100%;
            height: auto;
            display: block;
            transition: transform 0.5s ease;
        }
        
        .about-image:hover img {
            transform: scale(1.05);
        }
        
        /* Specializations */
        .specializations {
            padding: 100px 0;
            background-color: var(--light);
        }
        
        .spec-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }
        
        .spec-card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            transition: all 0.3s ease;
        }
        
        .spec-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }
        
        .spec-icon {
            background-color: var(--primary);
            color: white;
            font-size: 2.5rem;
            padding: 25px;
            text-align: center;
        }
        
        .spec-content {
            padding: 25px;
        }
        
        .spec-content h3 {
            color: var(--primary);
            margin-bottom: 15px;
            font-size: 1.5rem;
        }
        
        .spec-content ul {
            list-style-type: none;
            margin-top: 15px;
        }
        
        .spec-content ul li {
            margin-bottom: 10px;
            position: relative;
            padding-left: 25px;
            line-height: 1.7;
        }
        
        .spec-content ul li::before {
            content: "✓";
            color: var(--accent);
            font-weight: bold;
            position: absolute;
            left: 0;
        }
        
        /* Projects */
        .projects {
            padding: 100px 0;
            background-color: white;
        }
        
        .project-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }
        
        .project-card {
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            position: relative;
            height: 300px;
        }
        
        .project-image {
            width: 100%;
            height: 100%;
            background-size: cover;
            background-position: center;
            transition: transform 0.5s ease;
        }
        
        .project-card:hover .project-image {
            transform: scale(1.1);
        }
        
        .project-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(transparent, rgba(0,0,0,0.8));
            color: white;
            padding: 20px;
            transform: translateY(100%);
            transition: transform 0.3s ease;
        }
        
        .project-card:hover .project-overlay {
            transform: translateY(0);
        }
        
        .project-overlay h3 {
            margin-bottom: 10px;
            font-size: 1.3rem;
        }
        
        /* Clients */
        .clients {
            padding: 100px 0;
            background-color: var(--light);
            text-align: center;
        }
        
        .client-logos {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 40px;
            margin-top: 50px;
        }
        
        .client-logo {
            width: 150px;
            height: 80px;
            background-color: white;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
            font-weight: bold;
            color: var(--primary);
            font-size: 1.2rem;
            transition: all 0.3s ease;
        }
        
        .client-logo:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
        }
        
        /* Contact */
        .contact {
            padding: 100px 0;
            background: linear-gradient(to right, var(--primary), var(--secondary));
            color: white;
        }
        
        .contact-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 50px;
        }
        
        .contact-info h3 {
            font-size: 1.8rem;
            margin-bottom: 20px;
        }
        
        .contact-details {
            margin-top: 30px;
        }
        
        .contact-item {
            display: flex;
            align-items: flex-start;
            margin-bottom: 20px;
        }
        
        .contact-icon {
            font-size: 1.2rem;
            margin-right: 15px;
            min-width: 20px;
            color: var(--accent);
        }
        
        .contact-form .form-group {
            margin-bottom: 20px;
        }
        
        .contact-form input,
        .contact-form textarea {
            width: 100%;
            padding: 12px 15px;
            border: none;
            border-radius: 4px;
            background-color: rgba(255,255,255,0.9);
            transition: all 0.3s;
            font-size: 1rem;
        }
        
        .contact-form input:focus,
        .contact-form textarea:focus {
            background-color: white;
            outline: 2px solid var(--accent);
            box-shadow: 0 0 10px rgba(255,165,0,0.3);
        }
        
        .contact-form textarea {
            height: 150px;
            resize: vertical;
        }
        
        /* Footer */
        footer {
            background-color: var(--dark);
            color: white;
            padding: 30px 0;
            text-align: center;
        }
        
        .footer-content {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        
        .social-links {
            margin: 20px 0;
        }
        
        .social-links a {
            display: inline-block;
            width: 40px;
            height: 40px;
            background-color: rgba(255,255,255,0.1);
            border-radius: 50%;
            color: white;
            margin: 0 10px;
            line-height: 40px;
            transition: all 0.3s;
        }
        
        .social-links a:hover {
            background-color: var(--accent);
            transform: translateY(-3px);
        }
        
        .copyright {
            margin-top: 20px;
            font-size: 0.9rem;
            color: rgba(255,255,255,0.7);
        }
        
        /* Mobile Navigation */
        .mobile-nav {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(255,255,255,0.95);
            z-index: 2000;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            transform: translateY(-100%);
            transition: transform 0.4s ease-in-out;
        }
        
        .mobile-nav.active {
            transform: translateY(0);
        }
        
        .mobile-nav ul {
            list-style: none;
            text-align: center;
        }
        
        .mobile-nav ul li {
            margin: 20px 0;
        }
        
        .mobile-nav ul li a {
            text-decoration: none;
            color: var(--primary);
            font-size: 1.5rem;
            font-weight: 600;
            transition: color 0.3s;
        }
        
        .mobile-nav ul li a:hover {
            color: var(--accent);
        }
        
        .close-nav {
            position: absolute;
            top: 20px;
            right: 20px;
            font-size: 2rem;
            color: var(--primary);
            cursor: pointer;
            background: none;
            border: none;
        }
        
        /* Back to top button */
        .back-to-top {
            position: fixed;
            bottom: 30px;
            right: 30px;
            width: 50px;
            height: 50px;
            background-color: var(--accent);
            color: white;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 1.5rem;
            cursor: pointer;
            opacity: 0;
            visibility: hidden;
            transform: translateY(20px);
            transition: all 0.3s ease;
            z-index: 100;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }
        
        .back-to-top.show {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        
        .back-to-top:hover {
            background-color: #e69500;
            transform: translateY(-5px);
        }
        
        /* Responsive Design */
        @media (max-width: 992px) {
            .about-content {
                flex-direction: column;
            }
            
            .hero h2 {
                font-size: 2.8rem;
            }
            
            .hero {
                padding: 100px 20px;
            }
        }
        
        @media (max-width: 768px) {
            nav ul {
                display: none;
            }
            
            .mobile-toggle {
                display: block;
            }
            
            .hero h2 {
                font-size: 2.2rem;
            }
            
            .section-title h2 {
                font-size: 2rem;
            }
            
            .client-logos {
                gap: 20px;
            }
            
            .client-logo {
                width: 130px;
                height: 70px;
                font-size: 1rem;
            }
        }
        
        @media (max-width: 480px) {
            .hero h2 {
                font-size: 1.8rem;
            }
            
            .btn {
                padding: 10px 20px;
            }
            
            .spec-grid,
            .project-grid {
                grid-template-columns: 1fr;
            }
            
            .client-logo {
                width: 100%;
                max-width: 200px;
            }
            
            .hero {
                padding: 80px 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container header-container">
            <div class="logo">
                <h1>SANAYA <span>ESTABLISHMENT</span></h1>
            </div>
            <nav class="desktop-nav">
                <ul>
                    <li><a href="#home">Home</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#specializations">Specializations</a></li>
                    <li><a href="#projects">Projects</a></li>
                    <li><a href="#clients">Clients</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
            <div class="mobile-toggle" id="mobileToggle">
                <i class="fas fa-bars"></i>
            </div>
        </div>
    </header>

    <!-- Mobile Navigation -->
    <div class="mobile-nav" id="mobileNav">
        <button class="close-nav" id="closeNav">
            <i class="fas fa-times"></i>
        </button>
        <ul>
            <li><a href="#home" class="mobile-nav-link">Home</a></li>
            <li><a href="#about" class="mobile-nav-link">About</a></li>
            <li><a href="#specializations" class="mobile-nav-link">Specializations</a></li>
            <li><a href="#projects" class="mobile-nav-link">Projects</a></li>
            <li><a href="#clients" class="mobile-nav-link">Clients</a></li>
            <li><a href="#contact" class="mobile-nav-link">Contact</a></li>
        </ul>
    </div>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="container hero-content">
            <h2>WE BUILD DIFFERENTLY</h2>
            <p>Sanaya Establishment is a leading investment firm incorporated under the guidelines of Oman and UAE, extending its vast experience across the GCC region with state-of-the-art solutions.</p>
            <a href="#contact" class="btn">Get In Touch</a>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <div class="section-title">
                <h2>About Us</h2>
            </div>
            <div class="about-content">
                <div class="about-text">
                    <p>Sanaya Establishment is incorporated under the guidelines of Oman and UAE to extend its vast experience of operational presence in countries like the GCC region. We represent renowned manufacturers offering state-of-art and cost-effective solutions.</p>
                    <p>Sanaya Establishment is managed by a team of experienced professionals, which coupled with its mission to keep abreast of the latest technological innovations worldwide is adequately geared towards meeting the needs of its clients over the years.</p>
                    <p>With a commitment to excellence and innovation, we deliver comprehensive solutions that transform industries and build sustainable futures.</p>
                </div>
                <div class="about-image">
                    <img src="https://images.unsplash.com/photo-1497366754035-f200968a6e72?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" alt="Sanaya Establishment Office">
                </div>
            </div>
        </div>
    </section>

    <!-- Specializations Section -->
    <section class="specializations" id="specializations">
        <div class="container">
            <div class="section-title">
                <h2>Our Specializations</h2>
            </div>
            <div class="spec-grid">
                <div class="spec-card">
                    <div class="spec-icon">
                        <i class="fas fa-tools"></i>
                    </div>
                    <div class="spec-content">
                        <h3>MEP Systems</h3>
                        <p>We provide comprehensive end-to-end solutions for:</p>
                        <ul>
                            <li>Mechanical systems</li>
                            <li>Electrical infrastructures</li>
                            <li>Plumbing systems</li>
                            <li>Expert design & seamless installation</li>
                            <li>Reliable maintenance services</li>
                        </ul>
                    </div>
                </div>
                
                <div class="spec-card">
                    <div class="spec-icon">
                        <i class="fas fa-robot"></i>
                    </div>
                    <div class="spec-content">
                        <h3>Automation Solutions</h3>
                        <p>Cutting-edge smart building automation systems designed to:</p>
                        <ul>
                            <li>Enhance energy management</li>
                            <li>Boost operational efficiency</li>
                            <li>Provide seamless integrated controls</li>
                            <li>Create smarter, more sustainable buildings</li>
                        </ul>
                    </div>
                </div>
                
                <div class="spec-card">
                    <div class="spec-icon">
                        <i class="fas fa-tint"></i>
                    </div>
                    <div class="spec-content">
                        <h3>Water Industry Expertise</h3>
                        <p>Comprehensive services in water management:</p>
                        <ul>
                            <li>Water treatment solutions</li>
                            <li>Distribution systems</li>
                            <li>Wastewater management</li>
                            <li>Sustainable water conservation technologies</li>
                            <li>30+ years of industry experience</li>
                        </ul>
                    </div>
                </div>
                
                <div class="spec-card">
                    <div class="spec-icon">
                        <i class="fas fa-sun"></i>
                    </div>
                    <div class="spec-content">
                        <h3>Solar Power Systems</h3>
                        <p>Innovative solar solutions for a sustainable future:</p>
                        <ul>
                            <li>Residential & commercial solar</li>
                            <li>Utility-scale solar farms</li>
                            <li>Energy storage solutions</li>
                            <li>Off-grid & rural solar systems</li>
                            <li>Floating solar & tracking systems</li>
                            <li>Solar-powered EV charging</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Projects Section -->
    <section class="projects" id="projects">
        <div class="container">
            <div class="section-title">
                <h2>Project Portfolio</h2>
            </div>
            <div class="project-grid">
                <div class="project-card">
                    <div class="project-image" style="background-image: url('https://images.unsplash.com/photo-1565992441121-4367c2967103?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80');"></div>
                    <div class="project-overlay">
                        <h3>Sohar Industrial STP</h3>
                        <p>Operation and Maintenance</p>
                    </div>
                </div>
                
                <div class="project-card">
                    <div class="project-image" style="background-image: url('https://images.unsplash.com/photo-1616469829941-c7200edec809?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80');"></div>
                    <div class="project-overlay">
                        <h3>Nizwa Industrial STP</h3>
                        <p>Operation and Maintenance</p>
                    </div>
                </div>
                
                <div class="project-card">
                    <div class="project-image" style="background-image: url('https://images.unsplash.com/photo-1566073771259-6a8506099945?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80');"></div>
                    <div class="project-overlay">
                        <h3>Jumeirah Muscat Hotel</h3>
                        <p>Service Maintenance</p>
                    </div>
                </div>
                
                <div class="project-card">
                    <div class="project-image" style="background-image: url('https://images.unsplash.com/photo-1551650975-87deedd944c3?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80');"></div>
                    <div class="project-overlay">
                        <h3>Madayn Borewells</h3>
                        <p>Supply and Installation</p>
                    </div>
                </div>
                
                <div class="project-card">
                    <div class="project-image" style="background-image: url('https://images.unsplash.com/photo-1581092580497-e0d23cbdf1dc?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80');"></div>
                    <div class="project-overlay">
                        <h3>Rusayl Industrial</h3>
                        <p>Water Treatment Plant Modifications</p>
                    </div>
                </div>
                
                <div class="project-card">
                    <div class="project-image" style="background-image: url('https://images.unsplash.com/photo-1581092580497-e0d23cbdf1dc?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80');"></div>
                    <div class="project-overlay">
                        <h3>Falaj Systems</h3>
                        <p>Irrigation Structures</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Clients Section -->
    <section class="clients" id="clients">
        <div class="container">
            <div class="section-title">
                <h2>Our Esteemed Clients</h2>
            </div>
            <div class="client-logos">
                <div class="client-logo">نمـــاء</div>
                <div class="client-logo">MAJIS</div>
                <div class="client-logo">Arqa</div>
                <div class="client-logo">United Contracting LLC</div>
                <div class="client-logo">MURIYA</div>
                <div class="client-logo">GIHOT</div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container contact-container">
            <div class="contact-info">
                <h3>Get In Touch</h3>
                <p>Reach out to us for inquiries, collaborations, or to learn more about our innovative solutions.</p>
                
                <div class="contact-details">
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-map-marker-alt"></i>
                        </div>
                        <div>
                            <p>AL KHWAIR -OAPAL BUSINESS CENTER, OFFICE NUMBER (23)</p>
                            <p>P. O BOX 1447 P.C 116, MUSCAT, SULTANATE OF OMAN</p>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-phone-alt"></i>
                        </div>
                        <div>
                            <p>TEL: +968 22552999</p>
                            <p>GSM: +968 79991085</p>
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <div class="contact-icon">
                            <i class="fas fa-envelope"></i>
                        </div>
                        <div>
                            <p>INFO@SANAYA-ESTA.COM</p>
                            <p>WWW.SANAYA-ESTA.COM</p>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="contact-form">
                <form id="contactForm">
                    <div class="form-group">
                        <input type="text" placeholder="Your Name" required>
                    </div>
                    <div class="form-group">
                        <input type="email" placeholder="Your Email" required>
                    </div>
                    <div class="form-group">
                        <input type="text" placeholder="Subject">
                    </div>
                    <div class="form-group">
                        <textarea placeholder="Your Message" required></textarea>
                    </div>
                    <button type="submit" class="btn">Send Message</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="logo">
                    <h1>SANAYA <span>ESTABLISHMENT</span></h1>
                </div>
                <p>WE BUILD DIFFERENTLY</p>
                
                <div class="social-links">
                    <a href="#"><i class="fab fa-facebook-f"></i></a>
                    <a href="#"><i class="fab fa-twitter"></i></a>
                    <a href="#"><i class="fab fa-linkedin-in"></i></a>
                    <a href="#"><i class="fab fa-instagram"></i></a>
                </div>
                
                <div class="copyright">
                    <p>&copy; 2023 Sanaya Establishment for Investment. All Rights Reserved.</p>
                </div>
            </div>
        </div>
    </footer>
    
    <!-- Back to top button -->
    <div class="back-to-top" id="backToTop">
        <i class="fas fa-arrow-up"></i>
    </div>

    <script>
        // Mobile Navigation
        const mobileToggle = document.getElementById('mobileToggle');
        const mobileNav = document.getElementById('mobileNav');
        const closeNav = document.getElementById('closeNav');
        const mobileNavLinks = document.querySelectorAll('.mobile-nav-link');
        
        mobileToggle.addEventListener('click', () => {
            mobileNav.classList.add('active');
            document.body.style.overflow = 'hidden';
        });
        
        closeNav.addEventListener('click', () => {
            mobileNav.classList.remove('active');
            document.body.style.overflow = 'auto';
        });
        
        mobileNavLinks.forEach(link => {
            link.addEventListener('click', () => {
                mobileNav.classList.remove('active');
                document.body.style.overflow = 'auto';
            });
        });
        
        // Back to top button
        const backToTop = document.getElementById('backToTop');
        
        window.addEventListener('scroll', () => {
            if (window.pageYOffset > 300) {
                backToTop.classList.add('show');
            } else {
                backToTop.classList.remove('show');
            }
        });
        
        backToTop.addEventListener('click', () => {
            window.scrollTo({
                top: 0,
                behavior: 'smooth'
            });
        });
        
        // Form submission
        const contactForm = document.getElementById('contactForm');
        
        contactForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            // Form validation
            const inputs = contactForm.querySelectorAll('input, textarea');
            let isValid = true;
            
            inputs.forEach(input => {
                if (input.hasAttribute('required') && !input.value.trim()) {
                    isValid = false;
                    input.style.border = '2px solid red';
                } else {
                    input.style.border = '';
                }
            });
            
            if (isValid) {
                // In a real scenario, you would submit the form to a server here
                alert('Thank you for your message! We will get back to you soon.');
                contactForm.reset();
            }
        });
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    window.scrollTo({
                        top: target.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
    </script>
</body>
</html>