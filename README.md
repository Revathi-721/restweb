# Ex.05 Restaurant Website
## Date:3.12.2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
~~~
admin.css
.head {
    background-color: rgba(224, 231, 223, 0.5);
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 15px;
    box-sizing: border-box;
}
body{
    color: rgb(255, 255, 255);
    background-color: #000;
}
.logo {
    width: 25px;
    height: 20px;
    margin-right: 10px;
}
.e {
    margin: 0;
    font-size: 25px;
    color: rgb(255, 255, 255);
    animation: slideRight 2s ease;
}
.nav {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 10px;
}
.o {
    padding: 8px;
    text-decoration: none;
    color: rgb(255, 255, 255);
    white-space: nowrap;
}
.h{
    color: rgb(255, 255, 255);
    text-decoration: none;
}
.button {
    padding: 5px;
    text-decoration: none;
    margin: 10px ;
    display: block;
}
.input{
    color: rgb(0, 0, 0);
    text-decoration: none;
    padding: px;
    border: 12px solid rgb(255, 255, 255);
}
.bot {
    background-color: rgba(232, 223, 223, 0.5);
    text-align: center;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    padding: 10px;
    box-sizing: border-box;
    color: rgb(255, 255, 255);
}
.o:hover {
    color: rgb(0, 0, 0);
}
@keyframes slideRight {
    from {
        transform: translateX(-100px);
        opacity: 0;
    }

    to {
        transform: translateX(0);
        opacity: 1;
    }
}
.h1{
    text-align: center;
}
body{
    color:white
}
.KI{
    padding-left: 130px;
}
.PI{
    width: 320px;
    height: 450px;
    border-radius: 50px;
    display: inline-block;
}
.divv{
    padding: 30px;
    padding-top: 50px;
    padding-right: 20px;
    display: inline-block;
}
body {
    background-image:
        linear-gradient(rgba(0, 0, 0, 0.4), rgba(0,0,0,0.4)),
        url("rest.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
}

admin.html

<html>
<head>
    <title>RDrestarunt - ADMIN</title>
    <link rel="stylesheet" href="admin.css">   
</head>
<body>
    <header class="head">
        <h1 class="e"><img class="logo" src="logo.jpg" alt="Logo">hello!</h1>
        <div class="nav">
            <a href="index.html" class="o">Home</a>
            <a href="menu.html" class="o">Menu</a>
            <a href="admin.html" class="o">Admin</a>
            <a href="contact.html" class="o">Contact</a>
        </div>
    </header>
    <br>
    <br>
    <h1 class="h1"></h1>
    <div class="divv">
        <img class="PI" src="reshu.jpeg" alt="CEO">
        <h1 class="KI">CEO</h1>
    </div>
    <div class="divv">
        <img class="PI" src="divya.jpeg" alt="CFO">
        <h1 class="KI">CFO</h1>
    </div>
    <div class="divv">
        <img class="PI" src="sai.avif" alt="COO">
        <h1 class="KI">COO</h1>
    </div>
    
    </body>
</html>

contact.css
.head {
    background-color: rgba(224, 231, 223, 0.5);
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 15px;
    box-sizing: border-box;
}
body{
    color: rgb(255, 255, 255);
    background-color: #000;
}
.logo {
    width: 25px;
    height: 20px;
    margin-right: 10px;
}
.e {
    margin: 0;
    font-size: 25px;
    color: black;
    animation: slideRight 2s ease;
}
.nav {
    display: flex;
    align-items: center;
   justify-content: flex-end;
    gap: 10px;
}

.img{
    width: 1200;
    height: 900;
    border-radius: 30px;
}
.o {
    padding: 8px;
    text-decoration: none;
    color: black;
    white-space: nowrap;
}
.bot {
    background-color: rgba(224, 231, 223, 0.5);
    text-align: center;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    padding: 10px;
    box-sizing: border-box;
    color: rgb(255, 253, 253);
}
.o:hover {
    color: white;
}
@keyframes slideRight {
    from {
        transform: translateX(-100px);
        opacity: 0;
    }

    to {
        transform: translateX(0);
        opacity: 1;
    }
}
.h1{
    text-align: center;
}
.feedback {
    width: 400px;
    max-width: 90%;
    margin: 50px auto 100px;
    padding: 25px;
    background-color: rgba(212, 198, 198, 0.4);
    border-radius: 10px;
    text-align: center;
}

.feedback h1 {
    color: black
}

.feedback p {
    color: black
}

.feedback form {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.feedback label {
    text-align: left;
    font-weight: bold;
}

.feedback input,
.feedback select,
.feedback textarea {
    padding: 12px;
    border: none;
    border-radius: 5px;
    width: 100%;
}

.feedback button {
    padding: 12px;
    background-color: #000000;
    color: rgb(255, 255, 255);
    border: none;
    border-radius: 5px;
    font-weight: bold;
    cursor: pointer;
}

.feedback button:hover {
    background-color: rgb(255, 255, 255);
    color:black;
}
.details {
    list-style-type: none;
    padding: 0;
    line-height: 2;
    font-size: 18px;
}
body {
    background-image:
        linear-gradient(rgba(0, 0, 0, 0.4), rgba(0,0,0,0.4)),
        url("food.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
}

contact.html
<html>
<head>
    <title>RDrestarunt - CONTACT</title>
    <link rel="stylesheet" href="contact.css">
</head>
<body>

    <header class="head">
        <h1 class="e"><img class="logo" src="logo.jpg" alt="Logo">RDrestarunt</h1>
        <div class="nav">
            <a href="Index.html" class="o">Home</a>
            <a href="menu.html" class="o">Menu</a>
            <a href="admin.html" class="o">Admin</a>
            <a href="contact.html" class="o">Contact</a>
        </div>
    </header>
    <center>
        <br>
        <br>
        <h1>Contact Details</h1>
        <hr>
        <h2>RDrestarunt</h2>
        <h1>Thank you for Visiting this Page</h1>
        <h2>You have any Help</h2>
        <ul class="details">
            <li><b>Address:</b> 12, Kamaraj nagar,lb Road, Thiruvanmiyur, Chennai, Tamil Nadu - 600045, India.</li>
            <li><b>Phone:</b> +91 98765 43210</li>
            <li><b>Email:</b> RDrestarunt@gmail.com</li>
            <li><b>Opening Hours:</b> 7:00 AM - 10:00 PM</li>
        </ul>
        <br>
        <img class="img" src="tq.jpg">
        <br><br><br>
        <hr>
    </center>
    <div class="feedback">
        <h1>Customer Feedback</h1>
        <p>We value your feedback!</p>

        <form>
            <label>Your Name</label>
            <input type="text" placeholder="Enter your name" required>

            <label>Email Address</label>
            <input type="email" placeholder="Enter your email" required>

            <label>Rate Our Food</label>
            <select required>
                <option value="">Select Rating</option>
                <option>Excellent </option>
                <option>Very Good </option>
                <option>Good</option>
                <option>Average </option>
                <option>Poor </option>
            </select>

            <label>Your Feedback</label>
            <textarea rows="5" placeholder="Write your feedback here..." required></textarea>

            <button type="submit">Submit Feedback</button>
        </form>
    </div>

    

</body>
</html>

index.css
.head {
    background-color: rgba(224, 231, 223, 0.5);
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 15px;
    box-sizing: border-box;
}
body{
    color: rgb(255, 255, 255);
    background-color: #000;
}
.logo {
    width: 25px;
    height: 20px;
    margin-right: 10px;
}
.e {
    margin: 0;
    font-size: 25px;
    color: rgb(255, 255, 255);
    animation: slideRight 2s ease;
}
.nav {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 10px;
}
.o {
    padding: 8px;
    text-decoration: none;
    color: rgb(255, 255, 255);
    white-space: nowrap;
}
.bot {
    background-color: rgba(224, 231, 223, 0.5);
    text-align: center;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    padding: 10px;
    box-sizing: border-box;
    color: rgb(255, 255, 255);
}
.o:hover {
    color: rgb(0, 0, 0);
}
@keyframes slideRight {
    from {
        transform: translateX(-100px);
        opacity: 0;
    }

    to {
        transform: translateX(0);
        opacity: 1;
    }
}
.h1{
    text-align: center;
}
body {
    background-image:
        linear-gradient(rgba(0, 0, 0, 0.4), rgba(0,0,0,0.4)),
        url("rest.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
}
.h2{
    font-family: "BBH Bogle", sans-serif;
    text-align: center;
}
.p{
    padding-right: 10%;
    padding-left: 10%;
}
.THEE {
    width: calc(95% - 30px);
    height: 70%;
    min-height: 400px;
    margin: 30px auto;
    padding: 25px;
    box-sizing: border-box;
    background-color: rgba(223, 213, 213, 0.4);
    border-radius: 30px;
}
.h0{
    align-items: center;
}
.divv {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 30px;
    width: 100%;
    height: 100%;
}
.KI {
    font-size: 30px;
    color: rgb(255, 255, 255);
}
.PI {
    width: 35%;
    height: 350px;
    object-fit: cover;
    border-radius: 20px;
}

index.html
<html>
<head>
    <title>RDrestarunt! - HOME</title>
    <link rel="stylesheet" href="index.css">   
</head>
<body>
    <header class="head">
        <h1 class="e"><img class="logo" src="logo.jpg" alt="Logo">RDrestarunt</h1>
        <div class="nav">
            <a href="index.html" class="o">Home</a>
            <a href="menu.html" class="o">Menu</a>
            <a href="admin.html" class="o">Admin</a>
            <a href="contact.html" class="o">Contact</a>
        </div>
    </header>
    <br><br>
    <br>
    <h1 class="h1">RDrestarunt</h1>
    <h2 class="h2">Authentic Flavours. Exceptional Dining.</h2>
    <p class="p">Welcome to HAI CHELLAM!, where tradition meets taste. We are dedicated to bringing you an exceptional dining experience with authentic Indian cuisine, carefully selected ingredients, and flavours inspired by our rich culinary heritage. From traditional South Indian delicacies to delicious Indian favourites, every dish is thoughtfully prepared to deliver quality, freshness, and satisfaction. Experience great food, warm hospitality, and memorable moments with us.</p>
    <div class="THEE" >
        <div class="divv">
            <h1 class="h0">OUR STORY </h1>
            <p class="KI">At RDrestarunt, food is more than just a meal; it is a beautiful part of our tradition and culture. Our aim is to bring people together through delicious flavours and memorable dining experiences. We believe that every dish should offer great taste, freshness, and satisfaction. We welcome everyone to enjoy the happiness of good food.</p>
            <img class="PI" src="badam.jpg" alt="BADAM">
            
            <hr>
        </div>
    </div>
    <h3 class="h1">Experience the Taste. Celebrate Every Meal.</h3>
    <h1 class="h2">ABOUT OUR RESTAURANT</h1>
    <p class="h1">At RDrestarunt!, we believe that great food brings people together. Our restaurant is dedicated to serving delicious, freshly prepared meals inspired by traditional recipes and modern tastes. We focus on quality ingredients, wonderful flavours, and excellent service to make every visit special. Whether you are enjoying a quick meal with friends or sharing a family dinner, we make every moment memorable.</p>
    </body>
</html>

menu.css
.head {
    background-color: rgba(224, 231, 223, 0.5);
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 15px;
    box-sizing: border-box;
}
body{
    color: rgb(255, 255, 255);
    background-color: #000;
}
.logo {
    width: 25px;
    height: 20px;
    margin-right: 10px;
}
.e {
    margin: 0;
    font-size: 25px;
    color: black;
    animation: slideRight 2s ease;
}
.nav {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 10px;
}
.o {
    padding: 8px;
    text-decoration: none;
    color: black;
    white-space: nowrap;
}
.bot {
    background-color: rgba(224, 231, 223, 0.5);
    text-align: center;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    padding: 10px;
    box-sizing: border-box;
    color: rgb(253, 253, 253);
}
.o:hover {
    color: white;
}
@keyframes slideRight {
    from {
        transform: translateX(-100px);
        opacity: 0;
    }

    to {
        transform: translateX(0);
        opacity: 1;
    }
}
.h1{
    text-align: center;
}
.THEE {
    margin-top: 60px;
    width: 250px;
    border: 2px ;
    border-style: solid;
    border-radius: 25px;
    padding: 1px;
    background-color: white;
    text-align: center;
    display: inline-block;
    margin: 20px;
}
.KI {
    color: black;
    font-size: 25px;
}
.price {
    color: black;
    font-size: 20px;
    font-weight: bold;
}
.divv {
    width: 60%;
}
.PI {
    width: 100%;
    height: 160px;
    object-fit: cover;
    border-radius: 20px;
    color: #000;
    
}
.order {
    background-color: #24cf11;
    color: black;
    padding: 12px 25px;
    border: none;
    border-radius: 8px;
    font-weight: bold;
    cursor: pointer;
}
.order:hover {
    background-color: green;
    color: white;
}
.divv{
    padding: 18px;
    padding-top: 50px;
    padding-right: 20px;
    display: inline-block;
}
body {
    background-image:
        linear-gradient(rgba(0, 0, 0, 0.4), rgba(0,0,0,0.4)),
        url("food.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    background-attachment: fixed;
}
menu.html

<html>
<head>
    <title>Hi BUDDY'S! - MENU</title>
    <link rel="stylesheet" href="menu.css">   
</head>
<body>
    <header class="head">
        <h1 class="e"><img class="logo" src="food.jpg" alt="Logo">HAI CHELLAM!</h1>
        <div class="nav">
            <a href="index.html" class="o">Home</a>
            <a href="menu.html" class="o">Menu</a>
            <a href="admin.html" class="o">Admin</a>
            <a href="contact.html" class="o">Contact</a>
        </div>
    </header>
    <br><br>
    <br><br>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="p.jpeg" alt="IDLI">
            <h1 class="KI">IDLI</h1>
            <hr>
            <p class="price">Price: $30</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="o.jpg" alt="DOSA">
            <h1 class="KI">DOSA</h1>
            <hr>
            <p class="price">Price: $110</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="pongal.jpg" alt="PONGAL">
            <h1 class="KI">PONGAL</h1>
            <hr>
            <p class="price">Price: $45</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="a.jpg" alt="APPAM">
            <h1 class="KI">APPAM</h1>
            <hr>
            <p class="price">Price: $56</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="i.jpg" alt="VADA">
            <h1 class="KI">VADA</h1>
            <hr>
            <p class="price">Price: $38</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="pu.jpg" alt="PUTTU">
            <h1 class="KI">PUTTU</h1>
            <hr>
            <p class="price">Price: $50</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="r.jpg" alt="PANNER">
            <h1 class="KI">PANNER</h1>
            <hr>
            <p class="price">Price: $120</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="par.jpg" alt="PARROTA">
            <h1 class="KI">PARROTA</h1>
            <hr>
            <p class="price">Price: $75</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="jam.jpg" alt="JAMUN">
            <h1 class="KI">JAMUN</h1>
            <hr>
            <p class="price">Price: $25</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="cof.jpg" alt="COFFEE">
            <h1 class="KI">COFFEE</h1>
            <hr>
            <p class="price">Price: $20</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="podi.jpg" alt="PASTA">
            <h1 class="KI">PASTA</h1>
            <hr>
            <p class="price">Price: $95</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="b.jpg" alt="BREAD OMLET">
            <h1 class="KI">BREAD OMLET</h1>
            <hr>
            <p class="price">Price: $55</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="cha.jpg" alt="CHAPATI">
            <h1 class="KI">CHAPATI</h1>
            <hr>
            <p class="price">Price: $320</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="s.jpg" alt="sambar">
            <h1 class="KI">SAMBAR</h1>
            <hr>
            <p class="price">Price: $60</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <div class="THEE" >
        <div class="divv">
            <img class="PI" src="badam.jpg" alt="BADAM">
            <h1 class="KI">BADAM</h1>
            <hr>
            <p class="price">Price: $49</p>
            <button class="order">Order Now</button>
        </div>
    </div>
    <br><br>
    <br><br>
    </body>
</html>
~~~

## OUTPUT:
![alt text](revathi/restapp/static/ss1.png)
![alt text](revathi/restapp/static/ss2.png)
![alt text](revathi/restapp/static/ss3.png)
![alt text](revathi/restapp/static/ss4.png)
![alt text](revathi/restapp/static/ss5.png)
![alt text](revathi/restapp/static/ss6.png)
![alt text](revathi/restapp/static/ss7.png)
![alt text](revathi/restapp/static/ss8.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
