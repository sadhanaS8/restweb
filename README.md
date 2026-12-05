# Ex.05 Complex Problem: Restaurant Website
## Date:
05/12/2026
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
Publish the website in Localhost.

## PROGRAM:
```
rest.html

 <html>
    <head>
        <title>Restaurant</title>
        <link rel="stylesheet"  href="style.css">
    </head>
    <body>
        <div class="container">
           
                
                 <div class="name">
                    THE UPSIDE DOWN RESTAURANT
                 </div>
                </div>
                <div class="Menu">
                    
                <a href="rest.html" title="Home">Home</a>
                 <a href="menu.html" title="Menu">Menu</a>
                 <a href="admin.html" title="Admin">Admin</a>
                 <a href="contactus.html" title="Contact Us">Contact Us</a>
                 
            </div>
            <div class="txt">
                Taste the divine...
                </div>
            <div class="pic">
                 
            </div>
            <div class="footer">
                <footer>&copy; SADHANA S(26014356)</footer>
            </div>
        </div>
    </body>
</html>


style.css

body {
    background-color: peachpuff;
    height: 100%;
    margin: 0;
}

/* Main background */
.container {
    width: 100%;
    min-height: 100vh;
    background-image: url("Dish.jpg");
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
    position: relative;
}

/* Restaurant name */
.name {
    font-size: 30px;
    font-weight: bold;
    color:bisque;
    position: absolute;
    left: 3%;
    top: 90px;
}

/* Navigation menu */
.menu {
    position: absolute;
    right: 5%;
    top: 160px;
    font-size: 18px;
    display: flex;
    gap: 20px;
}

a {
    color: rgb(253, 233, 5);
    text-decoration: none;
}

a:hover {
    color: blue;
}

/* Main text */
.txt {
    color: white;
    font-size: 32px;
    position: absolute;
    left: 3%;
    top: 220px;
    -webkit-text-stroke: 1px rgb(245, 215, 19);
}

/* Picture section */
.pic {
    width: 100%;
    height: 550px;
    margin-top: 120px;
    background-image: url("Dish.jpg");
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
    display: flex;
    justify-content: center;
    gap: 60px;
}

.pic img {
    width: 500px;
    height: 500px;
    border-radius: 10px;
}

/* Footer */
.footer {
    position: relative;
    text-align: center;
    width: 100%;
    background-color: peachpuff;
    font-size: 23px;
    padding: 15px 0;
}

```
menu.html

 <html>
    <head>
        <title>Restaurant</title>
        <link rel="stylesheet"  href="style1.css">
    </head>
    <body>
       <h1>Our Menu</h1><br>
            <div class="Menu">
                    
                 <a href="rest.html" title="Home">Home</a>
                 <a href="menu.html" title="Menu">Menu</a>
                 <a href="admin.html" title="Admin">Admin</a>
                 <a href="contactus.html" title="Contact Us">Contact Us</a>
                 
            </div>
            
            <div class="container">
            <div class="item">
                <img src="Spaghetti.png" alt="Spaghetti">         
                <h3>Spaghetti</h3>         
                <p class="price">Rs.200</p>          
            </div>
             <div class="item">
                <img src="bruschetta.png" alt="Bruschetta">         
                <h3>Bruschetta</h3>         
                <p class="price">Rs.350</p>         
                
</div>
             <div class="item">
                <img src="Pepperoni pizza.png" alt="Pepperoni pizza">         
                <h3>Pepperoni pizza</h3>         
                <p class="price">Rs.250</p>         
                
            </div>
            <div class="item">
                <img src="Quesadillas.png" alt="Quesadillas">         
                <h3>Quesadillas</h3>         
                <p class="price">Rs.190</p>         
                
            </div>
            <div class="item">
                <img src="Osso Buco.png" alt="Osso Buco">         
                <h3>Osso Buco</h3>         
                <p class="price">Rs.320</p>         
                
            </div>
            <div class="item">
                <img src="Apple Pie Dessert.png" alt="Apple Pie Dessert">         
                <h3>Apple Pie Dessert</h3>         
                <p class="price">Rs.200</p>         
                
            </div>
            <div class="item">
                <img src="Pancakes with maple syrup.png" alt="Pancakes with maple syrup">         
                <h3>Pancakes with maple syrup</h3>         
                <p class="price">Rs.270</p>         
                
            </div>
            <div class="item">
                <img src="Coleslaw.png" alt="Coleslaw">         
                <h3>Coleslaw</h3>         
                <p class="price">Rs.140</p>         
                
              </div>
           </div>
         </div>
    </div>
           
    <div class="footer">
               <footer>&copy; SADHANA S(26014356)</footer>
            </div>
    </body>
</html>

style1.css


body {
    background-color: peachpuff;
    min-height: 100vh;
    margin: 0;
}

/* Background image */
.container {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    align-items: center;
    gap: 20px;

    width: 100%;
    min-height: 100vh;

    background-image: url("f1.jpg");
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
}

/* Heading */
h1 {
    text-align: center;
    margin-top: 7px;
}

/* Navigation menu */
.Menu {
    text-align: center;
    font-size: 25px;
    display: flex;
    color:rgb(3, 0, 6);
    justify-content: center;
    gap: 18px;
    margin: 20px;
}

a {
    color: rgb(29, 30, 3);
    text-decoration: none;
}

a:hover {
    color: blue;
}

/* Food items */
.item {
    margin-top: 25px;
    margin-bottom: 25px;
    width: 220px;
    background-color: rgb(202, 135, 20);
    border: 1px solid red;
    padding: 3px;
    box-sizing: border-box;
    border-radius: 8px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    text-align: center;
}

h3 {
    font-size: 16px;
}

.price {
    font-size: 14px;
}

img {
    height: 145px;
    width: 130px;
    border-radius: 8px;
}

/* Footer */
.footer {
    text-align: center;
    width: 100%;
    background-color: peachpuff;
    font-size: 23px;
    padding: 15px 0;
}
 
```
admin.html

<html>
    <head>
        <title>Restaurant</title>
        <link rel="stylesheet"  href="style2.css">
    </head>
    <body>
       
       <h1>Administration</h1><br>
                <div class="menu">
                    
                <a href="rest.html" title="Home">Home</a>
                 <a href="menu.html" title="Menu">Menu</a>
                 <a href="admin.html" title="Admin">Admin</a>
                 <a href="contactus.html" title="Contact Us">Contact Us</a>
                 
            </div>
            
             <div class="container">
            <div class="admin">
                <img src="Sadhana.jpeg" alt="CEO">
                <h4>SADHANA S</h4>         
                <h3>CEO</h3>         
                  
                
            </div>
             <div class="admin">
                <img src="Mike.jpg" alt="Generalmanager"> 
                <h4>MIKE</h4>        
                <h3> General Manager</h3>         
                      
                
            </div>
             <div class="admin">
                <img src="Steve.jpg" alt="HeadChef"> 
                <h4>STEVE</h4>        
                <h3>Head Chef</h3>         
                         
                
            </div>
            <div class="admin">
                <img src="Eleven.jpg" alt="Accountslead">   
                <h4>ELEVEN</h4>      
                <h3>Accounts Lead</h3>         
                       
                
            </div>
            <div class="admin">
                <img src="Dustin.jpg" alt="Marketingmanager"> 
                <h4>DUSTIN</h4>        
                <h3>Marketing Manager</h3>         
                        
                
            </div>
            <div class="admin">
                <img src="Will.jpg" alt="SupplyChain">
                <h4>WILL</h4>
                <h3>Supply Chain</h3>


            </div>
             <div class="footer">
               <footer>&copy; SADHANA S(26014356)</footer>
            </div>
        </div>
        </body>
</html>

style2.css

body {
    background-image: url("f2.jpg");
    background-repeat: no-repeat;
    background-size: cover;
    background-position: center;
}
.container{
     display:flex;
     flex-wrap: wrap;
     background:url(bg\ image.png) no-repeat center/cover;
     width: 100%;  
     gap: 20px; 
     align-items: center; 

}

h1{
    color:bisque;
    text-align: center;
    margin-top: 7px;
}
.menu{
    position: absolute;
    top:7%;
    left: 39%;
    font-size: 25px;
    display: flex;
    gap: 18px;
    
}
a{
    color: rgb(251, 223, 11);
    text-decoration: none;
    
}
a:hover{
    color:rgb(227, 105, 29);
}
.footer{
    margin-top: 650px;
    position: absolute;
    left: 0;
    text-align: center;
    width: 100%;
    background-color: peachpuff;
    font-size: 23px;
     
}

.admin{
    margin-top: 185px;
    margin-bottom: 190px;
    width: 230px;     
    background-color: rgb(205, 153, 32);     
    border: 1px solid rgb(255, 98, 0);    
    padding: 3px;     
    box-sizing: border-box;     
    border-radius: 8px;     
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);     
    text-align: center;   
}
h3{
    font-size: 20px;
}

img{
    height: 220px;
    width:175px;
    border-radius: 8px;
}

```
contactus.html

<html>
    <head>
        <title>Restaurant</title>
        <link rel="stylesheet"  href="style3.css">
    </head>
    <body>
       
       <h1>Contact Us</h1><br>
                <div class="menu">
                    
                <a href="rest.html" title="Home">Home</a>
                 <a href="menu.html" title="Menu">Menu</a>
                 <a href="admin.html" title="Admin">Admin</a>
                 <a href="contactus.html" title="Contact Us">Contact Us</a>
                 
            </div>
            <div class="container">
                <div class="address">
                    <h2>Contact Us</h2><br>
                    Visit us at:<br>
                    123 , Pakathu st, AnjuGramam , Kanyakumari , Tamilnadu , India.<br>
                    Phone:7578495043<br>
                    Email: upsidedown@gmail.com
                </div>
                 <div class="footer">
               <footer>&copy; SADHANA S(26014356)</footer>
            </div>
            </div>
            </body>
            </html>

style3.css

body{
     background-image: url("f3.jpg");
     height: 5px;
     margin: 0;
}
.container{
    display:flex;
    flex-wrap: wrap;
    background-color: peachpuff;
    width: 100%;  
    gap: 20px; 
    
    align-items: center; 

}

h1{
    text-align: center;
    margin-top: 7px;
    color: white;
}
.menu{
    position: absolute;
    top: 7%;
    left: 39%;
    font-size: 25px;
    display: flex;
    gap: 18px;
    
}
a{
    color: rgb(242, 236, 236);
    text-decoration: none;
    
}
a:hover{
    color:blue;
}
.footer{
    margin-top: 1275px;
    position: absolute;
    left: 0;
    text-align: center;
    width: 100%;
    background-color: peachpuff;
    font-size: 23px;
     
}
.address{
    text-align: center;
    position: absolute;
    left: 40%;
    margin-top: 500px;
    font-size: 20px;
    width: 300px; 
    color: white;  

}

```
## OUTPUT:

c:\Users\acer\Pictures\Screenshots\Screenshot (39).png
c:\Users\acer\Pictures\Screenshots\Screenshot (40).png
c:\Users\acer\Pictures\Screenshots\Screenshot (41).png
c:\Users\acer\Pictures\Screenshots\Screenshot (42).png

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
