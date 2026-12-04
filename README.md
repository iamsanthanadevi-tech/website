# Ex.05 Restaurant Website
# Date:4-12-2026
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

## PROGRAM

### 1. index.html – Home Page

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spice Garden Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <div class="logo">
            <span class="logo-icon">♨</span>
            <div>
                <h1>Spice Garden</h1>
                <p>RESTAURANT</p>
            </div>
        </div>
        <p class="tagline">Good Food... Good Mood...</p>
    </header>

    <nav class="navbar">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="banner">
        <div class="banner-content">
            <h2>30% Off This Weekend</h2>
            <p>Delicious food, great ambience and unforgettable taste!</p>
            <a href="menu.html" class="btn">Explore Menu</a>
        </div>
    </section>

    <main class="cards">
        <section class="card">
            <h2>Our New Menu</h2>
            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591" alt="Restaurant food">
            <p>
                Explore our delicious collection of Indian and
                international dishes. Enjoy fresh food prepared
                with love and quality ingredients.
            </p>
            <a href="menu.html">See our new menu</a>
        </section>

        <section class="card">
            <h2>Book a Table</h2>
            <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4" alt="Restaurant dining area">
            <p>
                Enjoy a wonderful dining experience with your
                family and friends. Visit Spice Garden and
                make your moments special.
            </p>
            <a href="contact.html">Book your table now</a>
        </section>

        <section class="card">
            <h2>Opening Hours</h2>
            <img src="https://images.unsplash.com/photo-1556911220-bff31c812dba" alt="Restaurant kitchen">
            <p>
                Monday - Friday: 11 AM - 10 PM<br>
                Saturday: 11 AM - 11 PM<br>
                Sunday: 12 PM - 9 PM
            </p>
            <a href="contact.html">Contact Us</a>
        </section>
    </main>

    <footer class="footer">
        <p>Designed and Developed by <strong>Santhanadevi S</strong></p>
        <p>© 2026 Spice Garden Restaurant. All Rights Reserved.</p>
    </footer>

</body>
</html>
```

### 2. menu.html – Menu Page

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Our Menu - Spice Garden</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <div class="logo">
            <span class="logo-icon">♨</span>
            <div>
                <h1>Spice Garden</h1>
                <p>RESTAURANT</p>
            </div>
        </div>
        <p class="tagline">Good Food... Good Mood...</p>
    </header>

    <nav class="navbar">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="menu-heading">
        <h2>Our Delicious Menu</h2>
        <p>Fresh Ingredients | Amazing Taste | Happy Moments</p>
    </section>

    <main class="food-container">

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd" alt="Burger">
            <h3>Chicken Burger</h3>
            <p>Juicy chicken burger with fresh vegetables.</p>
            <h4>₹180</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1574071318508-1cdbab80d002" alt="Pizza">
            <h3>Margherita Pizza</h3>
            <p>Delicious pizza topped with cheese.</p>
            <h4>₹250</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624" alt="Noodles">
            <h3>Veg Noodles</h3>
            <p>Fresh noodles with vegetables and spices.</p>
            <h4>₹150</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1546069901-ba9599a7e63c" alt="Salad">
            <h3>Fresh Salad</h3>
            <p>Healthy salad with fresh ingredients.</p>
            <h4>₹120</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38" alt="Pizza">
            <h3>Cheese Pizza</h3>
            <p>Classic pizza loaded with cheese.</p>
            <h4>₹280</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1" alt="Grilled Food">
            <h3>Grilled Chicken</h3>
            <p>Perfectly grilled and seasoned chicken.</p>
            <h4>₹260</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1559847844-5315695dadae" alt="Pasta">
            <h3>White Sauce Pasta</h3>
            <p>Creamy pasta with delicious white sauce.</p>
            <h4>₹190</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1551183053-bf91a1d81141" alt="Sandwich">
            <h3>Veg Sandwich</h3>
            <p>Toasted sandwich with fresh vegetables.</p>
            <h4>₹130</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1578985545062-69928b1d9587" alt="Cake">
            <h3>Chocolate Cake</h3>
            <p>Rich and delicious chocolate cake.</p>
            <h4>₹140</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1551024506-0bccd828d307" alt="Dessert">
            <h3>Chocolate Donut</h3>
            <p>Soft donut with chocolate topping.</p>
            <h4>₹90</h4>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1509042239860-f550ce710b93" alt="Coffee">
            <h3>Hot Coffee</h3>
            <p>Freshly brewed aromatic coffee.</p>
            <h4>₹80</h4>
        </div>

    </main>

    <footer class="footer">
        <p>Designed and Developed by <strong>Santhanadevi S</strong></p>
        <p>© 2026 Spice Garden Restaurant. All Rights Reserved.</p>
    </footer>

</body>
</html>
```

### 3. administration.html – Administration Page

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Administration - Spice Garden</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <div class="logo">
            <span class="logo-icon">♨</span>
            <div>
                <h1>Spice Garden</h1>
                <p>RESTAURANT</p>
            </div>
        </div>
        <p class="tagline">Good Food... Good Mood...</p>
    </header>

    <nav class="navbar">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="admin-heading">
        <h2>Our Administration Team</h2>
        <p>Meet the People Behind Our Success</p>
    </section>

    <main class="admin-container">

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1560250097-0b93528c311a" alt="Restaurant Manager">
            <h3>Arun Kumar</h3>
            <p>General Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c" alt="Head Chef">
            <h3>Rahul Sharma</h3>
            <p>Head Chef</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1580489944761-15a19d654956" alt="HR Manager">
            <h3>Priya Sharma</h3>
            <p>HR Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e" alt="Finance Manager">
            <h3>Vikram Raj</h3>
            <p>Finance Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1551836022-d5d88e9218df" alt="Marketing Manager">
            <h3>Meena Devi</h3>
            <p>Marketing Manager</p>
        </div>

        <div class="admin-card">
            <img src="https://images.unsplash.com/photo-1506794778202-cad84cf45f1d" alt="Operations Manager">
            <h3>Karthik Raj</h3>
            <p>Operations Manager</p>
        </div>

    </main>

    <footer class="footer">
        <p>Designed and Developed by <strong>Santhanadevi S</strong></p>
        <p>© 2026 Spice Garden Restaurant. All Rights Reserved.</p>
    </footer>

</body>
</html>
```

### 4. contact.html – Contact Page

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Contact Us - Spice Garden</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <div class="logo">
            <span class="logo-icon">♨</span>
            <div>
                <h1>Spice Garden</h1>
                <p>RESTAURANT</p>
            </div>
        </div>
        <p class="tagline">Good Food... Good Mood...</p>
    </header>

    <nav class="navbar">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <section class="contact-heading">
        <h2>Contact Us</h2>
        <p>We would love to hear from you!</p>
    </section>

    <main class="contact-container">

        <div class="contact-card">
            <h3>Our Address</h3>
            <p>Spice Garden Restaurant</p>
            <p>25 Anna Salai, Chennai</p>
            <p>Tamil Nadu - 600002</p>
        </div>

        <div class="contact-card">
            <h3>Phone Number</h3>
            <p>+91 98765 43210</p>
        </div>

        <div class="contact-card">
            <h3>Email Address</h3>
            <p>info@spicegarden.example</p>
        </div>

    </main>

    <footer class="footer">
        <p>Designed and Developed by <strong>Santhanadevi S</strong></p>
        <p>© 2026 Spice Garden Restaurant. All Rights Reserved.</p>
    </footer>

</body>
</html>
```

### 5. style.css – CSS Styling

```css
/* GENERAL SETTINGS */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: #f5f1e8;
    color: #333;
}

/* HEADER */
.header {
    background-color: #fffaf0;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    display: flex;
    align-items: center;
    gap: 12px;
}

.logo-icon {
    font-size: 40px;
    color: #356b45;
}

.logo h1 {
    color: #356b45;
    font-size: 30px;
}

.logo p {
    letter-spacing: 5px;
    font-size: 12px;
}

.tagline {
    font-family: Georgia, serif;
    font-size: 20px;
    font-style: italic;
    color: #356b45;
}

/* NAVIGATION BAR */
.navbar {
    background-color: #356b45;
    padding: 18px;
    display: flex;
    justify-content: center;
    gap: 55px;
}

.navbar a {
    color: white;
    text-decoration: none;
    font-size: 17px;
    font-weight: bold;
}

.navbar a:hover {
    color: #ffd28a;
}

/* BANNER */
.banner {
    min-height: 380px;
    background-image: linear-gradient(
        rgba(0,0,0,0.4),
        rgba(0,0,0,0.4)
    ), url("https://images.unsplash.com/photo-1517248135467-4c7edcad34c4");
    background-size: cover;
    background-position: center;
    display: flex;
    align-items: center;
    padding: 50px 10%;
}

.banner-content {
    color: white;
}

.banner-content h2 {
    font-size: 48px;
    margin-bottom: 15px;
}

.banner-content p {
    font-size: 19px;
    margin-bottom: 25px;
}

.btn {
    display: inline-block;
    background-color: #e9a23b;
    color: white;
    padding: 13px 25px;
    border-radius: 6px;
    text-decoration: none;
    font-weight: bold;
}

/* HOME CARDS */
.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    padding: 45px 7%;
}

.card {
    background-color: #fffaf0;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.12);
}

.card h2 {
    color: #356b45;
    margin-bottom: 18px;
    font-size: 25px;
}

.card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    border-radius: 8px;
    margin-bottom: 15px;
}

.card p {
    line-height: 1.7;
    margin-bottom: 18px;
}

.card a {
    color: #356b45;
    font-weight: bold;
    text-decoration: none;
}

.card a:hover {
    color: #d58a27;
}

/* FOOTER */
.footer {
    background-color: #356b45;
    color: white;
    text-align: center;
    padding: 25px;
    line-height: 2;
}

/* MENU PAGE */
.menu-heading {
    text-align: center;
    padding: 20px 15px;
}

.menu-heading h2 {
    color: #356b45;
    font-size: 28px;
    margin-bottom: 8px;
}

.menu-heading p {
    font-size: 14px;
}

/* FOOD CONTAINER */
.food-container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 15px;
    padding: 10px 5% 25px;
}

/* FOOD CARD */
.food-card {
    background-color: #fffaf0;
    padding: 12px;
    border-radius: 12px;
    text-align: center;
    box-shadow: 0 3px 8px rgba(0,0,0,0.12);
}

/* FOOD IMAGE */
.food-card img {
    width: 100%;
    height: 110px;
    object-fit: cover;
    border-radius: 8px;
}

/* FOOD NAME */
.food-card h3 {
    color: #356b45;
    font-size: 16px;
    margin: 8px 0;
}

/* FOOD DESCRIPTION */
.food-card p {
    font-size: 12px;
    line-height: 1.4;
}

/* FOOD PRICE */
.food-card h4 {
    color: #d58a27;
    font-size: 17px;
    margin-top: 7px;
}

/* ADMINISTRATION PAGE */
.admin-heading {
    text-align: center;
    padding: 45px 20px 25px;
}

.admin-heading h2 {
    color: #356b45;
    font-size: 36px;
    margin-bottom: 12px;
}

.admin-heading p {
    font-size: 17px;
}

.admin-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 30px;
    padding: 25px 8% 55px;
}

.admin-card {
    background-color: #fffaf0;
    text-align: center;
    padding: 25px;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.12);
}

.admin-card img {
    width: 150px;
    height: 150px;
    object-fit: cover;
    border-radius: 50%;
    margin-bottom: 15px;
}

.admin-card h3 {
    color: #356b45;
    margin-bottom: 8px;
}

.admin-card p {
    color: #d58a27;
    font-weight: bold;
}

/* CONTACT PAGE */
.contact-heading {
    text-align: center;
    padding: 50px 20px 25px;
}

.contact-heading h2 {
    color: #356b45;
    font-size: 36px;
    margin-bottom: 12px;
}

.contact-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    padding: 30px 8% 70px;
}

.contact-card {
    background-color: #fffaf0;
    padding: 35px 20px;
    text-align: center;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0,0,0,.12);
}

.contact-card h3 {
    color: #356b45;
    margin-bottom: 18px;
    font-size: 23px;
}

.contact-card p {
    line-height: 1.8;
}

/* RESPONSIVE DESIGN */
@media (max-width: 1100px) {
    .food-container {
        grid-template-columns: repeat(3, 1fr);
    }
}

@media (max-width: 768px) {
    .header {
        flex-direction: column;
        gap: 15px;
    }

    .navbar {
        flex-wrap: wrap;
        gap: 20px;
    }

    .cards {
        grid-template-columns: 1fr;
    }

    .banner-content h2 {
        font-size: 32px;
    }

    .food-container {
        grid-template-columns: repeat(2, 1fr);
    }

    .admin-container,
    .contact-container {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 480px) {
    .food-container {
        grid-template-columns: 1fr;
    }
}
```


# OUTPUT:
![home page](home.png.png)
![menu page](menu.png.png)
![administration page](administration.png.png)
![contact page](contact.png.png)
# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
