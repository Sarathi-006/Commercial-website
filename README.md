# Ex02 Commercial Website
## Date:01-08-2026
## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM
### index.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Congo - Online Shopping</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Navigation -->
    <header class="navbar">
        <div class="logo">Congo</div>

        <div class="search-box">
            <input type="text" placeholder="Search products...">
            <button>🔍</button>
        </div>

        <nav class="menu">
            <a href="#">Home</a>
            <a href="#">Deals</a>
            <a href="#">Orders</a>
            <a href="#">Cart 🛒</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <h1>Big Shopping Festival</h1>
        <p>Up to 70% OFF on Electronics, Fashion & Accessories</p>
        <button>Shop Now</button>
    </section>

    <!-- Products -->
    <section class="products">

        <div class="card">
            <img src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=400" alt="Headphones">
            <h3>Wireless Headphones</h3>
            <p class="price">£79</p>
            <button>Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=400" alt="Watch">
            <h3>Smart Watch</h3>
            <p class="price">£129</p>
            <button>Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=400" alt="Laptop">
            <h3>Laptop</h3>
            <p class="price">£899</p>
            <button>Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1516035069371-29a1b244cc32?w=400" alt="Camera">
            <h3>DSLR Camera</h3>
            <p class="price">£699</p>
            <button>Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=400" alt="Shoes">
            <h3>Sports Shoes</h3>
            <p class="price">£99</p>
            <button>Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1553062407-98eeb64c6a62?w=400" alt="Backpack">
            <h3>Laptop Backpack</h3>
            <p class="price">£49</p>
            <button>Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1511467687858-23d96c32e4ae?w=400" alt="Keyboard">
            <h3>Mechanical Keyboard</h3>
            <p class="price">£89</p>
            <button>Add to Cart</button>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1589003077984-894e133dabab?w=400" alt="Speaker">
            <h3>Bluetooth Speaker</h3>
            <p class="price">£59</p>
            <button>Add to Cart</button>
        </div>

    </section>

    <!-- Footer -->
    <footer>
        <p><strong>Name:</strong> PARTHASARATHI S</p>
        <p><strong>Register Number:</strong> 212223040144</p>
        <p>© 2026 ShopEasy. All Rights Reserved.</p>
    </footer>

</body>
</html>
```
### style.css 
```
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#eaeded;
}

/* Navbar */

.navbar{
    display:flex;
    justify-content:space-between;
    align-items:center;
    background:#131921;
    padding:15px 40px;
    flex-wrap:wrap;
}

.logo{
    color:#ff9900;
    font-size:30px;
    font-weight:bold;
}

.search-box{
    display:flex;
    flex:1;
    max-width:600px;
    margin:10px 30px;
}

.search-box input{
    width:100%;
    padding:12px;
    border:none;
    outline:none;
    font-size:16px;
}

.search-box button{
    background:#febd69;
    border:none;
    padding:12px 20px;
    cursor:pointer;
    font-size:18px;
}

.menu{
    display:flex;
    gap:20px;
}

.menu a{
    color:white;
    text-decoration:none;
    font-weight:bold;
}

.menu a:hover{
    color:#ff9900;
}

/* Hero */

.hero{
    background:linear-gradient(to right,#232f3e,#37475a);
    color:white;
    text-align:center;
    padding:80px 20px;
}

.hero h1{
    font-size:48px;
}

.hero p{
    font-size:22px;
    margin:20px 0;
}

.hero button{
    background:#ff9900;
    color:white;
    border:none;
    padding:15px 35px;
    font-size:18px;
    border-radius:5px;
    cursor:pointer;
}

.hero button:hover{
    background:#e68a00;
}

/* Products */

.products{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:25px;
    padding:40px;
}

.card{
    background:white;
    width:260px;
    border-radius:10px;
    overflow:hidden;
    box-shadow:0 5px 12px rgba(0,0,0,.2);
    text-align:center;
    transition:0.3s;
}

.card:hover{
    transform:translateY(-8px);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.card h3{
    margin-top:15px;
}

.price{
    color:green;
    font-size:24px;
    font-weight:bold;
    margin:10px 0;
}

.card button{
    margin:20px;
    padding:10px 20px;
    background:#ff9900;
    border:none;
    color:white;
    border-radius:5px;
    cursor:pointer;
    font-size:16px;
}

.card button:hover{
    background:#e68a00;
}

/* Footer */

footer{
    background:#131921;
    color:white;
    text-align:center;
    padding:30px;
    margin-top:30px;
}

footer p{
    margin:8px 0;
}

/* Responsive */

@media(max-width:768px){

.navbar{
    flex-direction:column;
}

.search-box{
    width:100%;
    margin:20px 0;
}

.menu{
    flex-direction:column;
    align-items:center;
}

.hero h1{
    font-size:34px;
}

.hero p{
    font-size:18px;
}

.products{
    flex-direction:column;
    align-items:center;
}

}
```
## OUTPUT
<img width="1919" height="661" alt="Screenshot 2026-08-17 111658" src="https://github.com/user-attachments/assets/0be9e3d9-5453-4739-beb1-3e98988bb571" />




## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
