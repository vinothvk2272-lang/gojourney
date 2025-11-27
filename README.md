# gojourney
Go Journey Website 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Go Journey</title>

    <style>
        body {
            margin: 0;
            font-family: 'Poppins', sans-serif;
            background: #f6f6f6;
        }

        /* Navigation Bar */
        .navbar {
            position: fixed;
            width: 100%;
            background: white;
            padding: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0px 2px 10px rgba(0,0,0,0.1);
            z-index: 999;
        }

        .logo {
            font-size: 22px;
            font-weight: bold;
            color: #2c3968;
        }

        nav a {
            margin: 0 10px;
            color: #2c3968;
            text-decoration: none;
            font-weight: 600;
        }

        /* Section Formatting */
        section {
            padding: 80px 20px;
            text-align: center;
        }

        h2 {
            font-size: 28px;
            color: #2c3968;
        }

        p {
            font-size: 16px;
            color: #555;
        }

        /* Search Bar */
        .search-box {
            margin-top: 20px;
        }

        .search-input {
            width: 80%;
            padding: 12px;
            border-radius: 30px;
            border: 2px solid #2c3968;
            outline: none;
            font-size: 16px;
        }

        /* Button */
        .btn {
            display: inline-block;
            margin-top: 20px;
            background: #2c3968;
            color: white;
            padding: 12px 20px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: bold;
        }

        /* Features Grid */
        .feature-box {
            margin: 10px auto;
            width: 80%;
            background: white;
            padding: 15px;
            border-radius: 15px;
            box-shadow: rgba(0,0,0,0.1) 0px 4px 8px;
        }

        /* Contact */
        input, textarea {
            width: 85%;
            padding: 10px;
            margin-top: 10px;
            border-radius: 10px;
            border: 1px solid #ccc;
        }

        footer {
            padding: 20px;
            text-align: center;
            background: #2c3968;
            color: white;
            margin-top: 20px;
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <div class="navbar">
        <div class="logo">Go Journey</div>
        <nav>
            <a href="#home">Home</a>
            <a href="#about">About App</a>
            <a href="#features">Features</a>
            <a href="#search">Search</a>
            <a href="#contact">Contact</a>
        </nav>
    </div>



    <!-- HOME -->
    <section id="home">
        <h2>Welcome to Go Journey 🌍</h2>
        <p>Explore destinations. Plan trips. Live the adventure.</p>
        <a href="#about" class="btn">Start Exploring</a>
    </section>



    <!-- ABOUT -->
    <section id="about">
        <h2>About the App</h2>
        <p>Go Journey helps people discover new places, plan trips and explore the world using an interactive map-like experience.</p>
    </section>



    <!-- FEATURES -->
    <section id="features">
        <h2>Features ✨</h2>

        <div class="feature-box">🧭 Trip Planner</div>
        <div class="feature-box">📍 Location-Based Search</div>
        <div class="feature-box">✨ Travel Recommendations</div>
        <div class="feature-box">📷 Save Memories & Photos</div>
        <div class="feature-box">🗺 Interactive Map Experience</div>

    </section>



    <!-- SEARCH -->
    <section id="search">
        <h2>Search Your Destination 🔍</h2>

        <div class="search-box">
            <input type="text" class="search-input" placeholder="Search a location (example: Paris, Goa, Tokyo)">
        </div>
    </section>



    <!-- CONTACT -->
    <section id="contact">
        <h2>Contact Us 📩</h2>

        <input type="text" placeholder="Full Name">
        <input type="email" placeholder="Email Address">
        <textarea rows="4" placeholder="Message"></textarea>

        <br>
        <a class="btn" href="#">Submit</a>
    </section>


    <footer>
        © 2024 Go Journey | Designed for Project Purpose
    </footer>

</body>
</html>
