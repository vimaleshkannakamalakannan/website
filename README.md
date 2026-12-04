# Ex.05 Restaurant Website
# Date:04\12\2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
index.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Spice Garden Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>SPICE GARDEN</h1>
    <p>Delicious Food, Happy Moments</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<section class="banner">
    <h2>Welcome to Spice Garden</h2>
    <p>Enjoy the Taste of Traditional Indian Food</p>
    <a href="menu.html" class="btn">Explore Menu</a>
</section>

<section class="content">
    <h2>About Our Restaurant</h2>
    <p>
        Spice Garden is a family restaurant offering
        delicious and traditional Indian food.
        We provide fresh food, friendly service
        and a comfortable dining experience.
    </p>
</section>

<section class="content">
    <h2>Why Choose Us?</h2>
    <p>Fresh Ingredients | Tasty Food | Best Service</p>
</section>

<footer>
    <p>Designed by Dhanush M | Spice Garden Restaurant</p>
</footer>

</body>
</html>
```
menu.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Our Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>OUR FOOD MENU</h1>
    <p>Fresh and Delicious Food</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<section class="content">
    <h2>Our Special Dishes</h2>

    <div class="items">
        <div class="food">Idli - ₹40</div>
        <div class="food">Dosa - ₹60</div>
        <div class="food">Poori - ₹50</div>
        <div class="food">Pongal - ₹50</div>
        <div class="food">Veg Biryani - ₹120</div>
        <div class="food">Chicken Biryani - ₹180</div>
        <div class="food">Paneer Butter Masala - ₹150</div>
        <div class="food">Fried Rice - ₹100</div>
        <div class="food">Parotta - ₹40</div>
        <div class="food">Chicken 65 - ₹140</div>
        <div class="food">Ice Cream - ₹60</div>
        <div class="food">Fresh Juice - ₹50</div>
    </div>
</section>

<footer>
    <p>Designed by VIMAL MK</p>
</footer>

</body>
</html>
```
administration.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Administration</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>OUR ADMINISTRATION</h1>
    <p>Meet Our Team</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<section class="content">
    <h2>Our Team Members</h2>

    <div class="items">

        <div class="person">
            <img src="https://randomuser.me/api/portraits/men/32.jpg">
            <h3>Arun Kumar</h3>
            <p>Restaurant Manager</p>
        </div>

        <div class="person">
            <img src="https://randomuser.me/api/portraits/men/45.jpg">
            <h3>Rahul</h3>
            <p>Head Chef</p>
        </div>

        <div class="person">
            <img src="https://randomuser.me/api/portraits/women/44.jpg">
            <h3>Priya</h3>
            <p>Assistant Manager</p>
        </div>

        <div class="person">
            <img src="https://randomuser.me/api/portraits/men/52.jpg">
            <h3>Vijay</h3>
            <p>Chef</p>
        </div>

        <div class="person">
            <img src="https://randomuser.me/api/portraits/women/68.jpg">
            <h3>Divya</h3>
            <p>Receptionist</p>
        </div>

        <div class="person">
            <img src="https://randomuser.me/api/portraits/men/75.jpg">
            <h3>Karthik</h3>
            <p>Supervisor</p>
        </div>

    </div>
</section>

<footer>
    <p>Designed by VIMAL MK</p>
</footer>

</body>
</html>
```
contact.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Contact Us</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>CONTACT US</h1>
    <p>We Are Happy To Help You</p>
</header>

<nav>
    <a href="index.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="administration.html">Administration</a>
    <a href="contact.html">Contact Us</a>
</nav>

<section class="content">
    <h2>Get In Touch</h2>

    <p><b>Restaurant Name:</b> Spice Garden</p>

    <p><b>Address:</b>
    Chennai, Tamil Nadu, India</p>

    <p><b>Phone:</b> +91 98765 43210</p>

    <p><b>Email:</b> spicegarden@gmail.com</p>

    <p><b>Working Hours:</b>
    9:00 AM to 10:00 PM</p>

</section>

<footer>
    <p>Designed by VIMAL MK</p>
</footer>

</body>
</html>
```
style.css
```
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #fff8ed;
    color: #402515;
}

header {
    background-color: #8b2f16;
    color: white;
    text-align: center;
    padding: 30px;
}

header h1 {
    font-size: 35px;
}

nav {
    background-color: #402515;
    text-align: center;
    padding: 18px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
    font-weight: bold;
}

nav a:hover {
    color: orange;
}

.banner {
    background-image: url("https://images.unsplash.com/photo-1547573854-74d2a71d0826?w=1400");
    background-size: cover;
    background-position: center;
    text-align: center;
    color: white;
    padding: 130px 20px;
}

.banner h2 {
    font-size: 40px;
    margin-bottom: 15px;
}

.banner p {
    font-size: 20px;
    margin-bottom: 25px;
}

.btn {
    background-color: #e87524;
    color: white;
    padding: 12px 25px;
    text-decoration: none;
    border-radius: 5px;
}

.content {
    text-align: center;
    padding: 40px 20px;
}

.content h2 {
    color: #a43d19;
    margin-bottom: 20px;
}

.content p {
    line-height: 1.8;
}

.items {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
}

.food {
    background-color: white;
    padding: 25px;
    width: 250px;
    border-radius: 10px;
    box-shadow: 0 2px 8px #cccccc;
    font-weight: bold;
}

.person {
    background-color: white;
    width: 250px;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 2px 8px #cccccc;
}

.person img {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    object-fit: cover;
}

.person h3 {
    margin: 10px;
    color: #a43d19;
}

footer {
    background-color: #402515;
    color: white;
    text-align: center;
    padding: 20px;
    margin-top: 30px;
}

@media (max-width: 600px) {
    nav a {
        display: inline-block;
        margin: 8px;
    }

    .banner h2 {
        font-size: 28px;
    }
}
```

# OUTPUT:

![alt text](<Screenshot 2026-12-04 214422.png>)

![alt text](<Screenshot 2026-12-04 214439.png>)

![alt text](<Screenshot 2026-12-04 214454.png>)

![alt text](<Screenshot 2026-12-04 214508.png>)


# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
