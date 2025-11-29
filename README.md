# Tigerpaw-transportation-website
We have trucks and doing general freights company name TIGERPAW TRANSPORTATION LLC and the short description is we provide reliable trucking and freight transportation services offering safe and timely delivery for business individual clients. our team ensure professional handling nationwide delivery and 24/7 customer support.
<!-- Directory Structure for GitHub Pages Hosting -->
<!--
You will create a repository on GitHub with the following structure:

/tigerpaw-transportation-website
│
├── index.html
└── assets/
    ├── hero-truck.jpg
    ├── dryvan.jpg
    └── flatbed.jpg

Upload all files exactly like this. Then enable GitHub Pages.
-->

<!-- index.html (FULL WEBSITE FILE) -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>TIGERPAW TRANSPORTATION LLC</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; background: #f4f4f4; }
        header {
            background: url('assets/hero-truck.jpg') center/cover no-repeat;
            padding: 120px 20px;
            color: #fff;
            text-align: center;
            text-shadow: 0 2px 5px rgba(0,0,0,0.6);
        }
        header h1 { font-size: 48px; margin: 0; }
        header p { font-size: 20px; }
        section {
            max-width: 900px;
            margin: 40px auto;
            background: #fff;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        h2 { font-size: 24px; color: #111; }
        .contact-box { background: #eee; padding: 15px; border-radius: 8px; }
        input, textarea {
            width: 100%;
            padding: 12px;
            border-radius: 6px;
            border: 1px solid #ccc;
        }
        button {
            padding: 14px;
            background: #111;
            color: #fff;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            font-size: 16px;
        }
        footer {
            text-align: center;
            padding: 20px;
            background: #111;
            color: #fff;
            margin-top: 40px;
        }
    </style>
</head>
<body>
    <header>
        <h1>TIGERPAW TRANSPORTATION LLC</h1>
        <p>Dry Van • Flatbed • Reliable Nationwide Freight Delivery</p>
    </header>

    <section>
        <h2>About Us</h2>
        <p>
            TIGERPAW TRANSPORTATION LLC provides dependable nationwide trucking and general freight services.
            We specialize in Dry Van and Flatbed transport, ensuring safe handling and on‑time delivery.
        </p>
        <p>
            Our team offers 24/7 support with full professionalism for both business and individual clients.
        </p>

        <h2>Our Services</h2>
        <p>
            ✔ General Freight Transportation (Dry Van & Flatbed)<br>
            ✔ Safe & Reliable Trucking Services<br>
            ✔ Nationwide Delivery<br>
            ✔ Professional Handling & 24/7 Customer Support<br>
        </p>

        <h2>Get a Quote</h2>
        <form action="mailto:loganfreight.biz@gmail.com" method="post" enctype="text/plain" style="display:flex; flex-direction:column; gap:12px; max-width:600px;">
            <input type="text" name="name" placeholder="Your Name" required>
            <input type="email" name="email" placeholder="Your Email" required>
            <input type="text" name="freight" placeholder="Type of Freight" required>
            <textarea name="details" placeholder="Pickup & Delivery Details" rows="4"></textarea>
            <button type="submit">Request Quote</button>
        </form>

        <div class="contact-box">
            <h2>Contact Us</h2>
            <p>Email: <strong>loganfreight.biz@gmail.com</strong></p>
        </div>
    </section>

    <footer>
        <p>© 2025 TIGERPAW TRANSPORTATION LLC. All Rights Reserved.</p>
    </footer>
</body>
</html>
