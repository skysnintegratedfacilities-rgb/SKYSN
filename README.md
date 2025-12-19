<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SKY'SN Integrated Facilities</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            line-height: 1.6;
            color: #333;
        }
        header {
            background: #0077b6;
            color: #fff;
            padding: 30px 20px;
            text-align: center;
        }
        header h1 {
            margin: 0;
            font-size: 2.2em;
        }
        header p {
            font-size: 1.2em;
        }
        nav {
            background: #023e8a;
            padding: 10px 20px;
            text-align: center;
        }
        nav a {
            color: #fff;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }
        section {
            padding: 40px 20px;
            max-width: 900px;
            margin: auto;
        }
        section h2 {
            text-align: center;
            color: #0077b6;
        }
        .services {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-around;
            margin-top: 30px;
        }
        .service-box {
            background: #f0f0f0;
            padding: 20px;
            margin: 10px;
            flex: 1 1 250px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
            text-align: center;
        }
        .contact-form {
            display: flex;
            flex-direction: column;
            max-width: 500px;
            margin: auto;
        }
        .contact-form input, .contact-form textarea {
            padding: 10px;
            margin: 5px 0;
            border-radius: 5px;
            border: 1px solid #ccc;
            width: 100%;
        }
        .contact-form button {
            background: #0077b6;
            color: #fff;
            padding: 10px;
            border: none;
            margin-top: 10px;
            cursor: pointer;
            border-radius: 5px;
        }
        footer {
            background: #023e8a;
            color: #fff;
            text-align: center;
            padding: 20px;
        }
        @media(max-width:600px){
            .services {
                flex-direction: column;
            }
        }
    </style>
</head>
<body>

<header>
    <h1>SKY'SN Integrated Facilities</h1>
    <p>Reliable Housekeeping & Security Solutions for Hospitals, Offices, and Restaurants</p>
</header>

<nav>
    <a href="#about">About Us</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
</nav>

<section id="about">
    <h2>About Us</h2>
    <p>Located in Bandlaguda, Nagole Hyderabad, SKY'SN Integrated Facilities specializes in providing professional Housekeeping Agents and Security Guards for Hospitals, Diagnostic Centers, Corporate Offices, and Restaurants. Our trained staff ensures a safe, clean, and secure environment for your business.</p>
</section>

<section id="services">
    <h2>Our Services</h2>
    <div class="services">
        <div class="service-box">
            <h3>Housekeeping Agents</h3>
            <p>Experienced staff for cleaning, maintenance, and hygiene management for hospitals, offices, and restaurants.</p>
        </div>
        <div class="service-box">
            <h3>Security Guards</h3>
            <p>Trained security personnel to maintain safety and security at your premises, customized to your requirements.</p>
        </div>
    </div>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p style="text-align:center;">For inquiries or service requests, call us or send an email:</p>
    <p style="text-align:center;"><strong>Phone:</strong> +91 8340901857 | <strong>Email:</strong> skysnintegratedfacilities@gmail.com</p>
    
    <form class="contact-form">
        <input type="text" placeholder="Your Name" required>
        <input type="email" placeholder="Your Email" required>
        <input type="tel" placeholder="Your Phone" required>
        <textarea placeholder="Your Message" rows="5" required></textarea>
        <button type="submit">Send Message</button>
    </form>
</section>

<footer>
    &copy; 2025 SKY'SN Integrated Facilities. All Rights Reserved. | 12-1-565 Bandlaguda, Nagole Hyderabad
</footer>

</body>
</html>
