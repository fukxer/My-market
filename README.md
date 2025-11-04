# My-market
Everything u want 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mymarket - Online Shopping for Everything</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #f3f3f3; color: #333; }
        header { background: #131921; color: #fff; padding: 10px 20px; display: flex; align-items: center; justify-content: space-between; }
        .logo { font-size: 2em; font-weight: bold; }
        .search { display: flex; flex: 1; margin: 0 20px; }
        .search input { flex: 1; padding: 8px; border: none; }
        .search button { background: #febd69; border: none; padding: 8px 15px; cursor: pointer; }
        .nav { display: flex; gap: 15px; }
        .nav a { color: #fff; text-decoration: none; }
        .hero { background: url('https://images.unsplash.com/photo-1441986300917-64674bd600d8?w=1200&h=400&fit=crop') no-repeat center; height: 400px; display: flex; align-items: center; justify-content: center; color: #fff; font-size: 2em; text-shadow: 2px 2px 4px #000; }
        .categories { background: #fff; padding: 20px; text-align: center; }
        .categories a { margin: 0 10px; text-decoration: none; color: #007185; font-weight: bold; }
        .products { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 20px; padding: 20px; background: #fff; }
        .product { border: 1px solid #ddd; padding: 15px; text-align: center; background: #fff; }
        .product img { width: 100%; height: 200px; object-fit: cover; }
        .rating { color: #ffa500; }
        button { background: #ffd814; border: none; padding: 10px; cursor: pointer; width: 100%; }
        footer { background: #131921; color: #fff; text-align: center; padding: 20px; }
        footer a { color: #fff; margin: 0 10px; text-decoration: none; }
    </style>
</head>
<body>
    <header>
        <div class="logo">Mymarket</div>
        <div class="search">
            <select style="padding: 8px;">
                <option>All Departments</option>
                <option>Electronics</option>
                <option>Books</option>
                <option>Clothing</option>
                <option>Home</option>
            </select>
            <input type="text" placeholder="Search Mymarket">
            <button>Search</button>
        </div>
        <nav class="nav">
            <a href="#">Hello, Sign In</a>
            <a href="#">Returns & Orders</a>
            <a href="#">Cart (0)</a>
        </nav>
    </header>
    
    <section class="hero">
        <h2>Welcome to Mymarket - Shop Everything You Need</h2>
    </section>
    
    <section class="categories">
        <h3>Shop by Department</h3>
        <a href="#electronics">Electronics</a> |
        <a href="#books">Books</a> |
        <a href="#clothing">Clothing</a> |
        <a href="#home">Home & Kitchen</a> |
        <a href="#sports">Sports</a> |
        <a href="#toys">Toys & Games</a>
    </section>
    
    <section id="products" class="products">
        <!-- Electronics -->
        <div class="product">
            <img src="https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=250&h=200&fit=crop" alt="Laptop">
            <h3>High-Performance Laptop</h3>
            <div class="rating">★★★★☆ (4.5)</div>
            <p>$999.99</p>
            <button>Add to Cart</button>
        </div>
        <div class="product">
            <img src="https://images.unsplash.com/photo-1592750475338-74b7b21085ab?w=250&h=200&fit=crop" alt="Smartphone">
            <h3>Latest Smartphone</h3>
            <div class="rating">★★★★★ (5.0)</div>
            <p>$699.99</p>
            <button>Add to Cart</button>
        </div>
        <div class="product">
            <img src="https://images.unsplash.com/photo-1583394838336-acd977736f90?w=250&h=200&fit=crop" alt="Headphones">
            <h3>Wireless Headphones</h3>
            <div class="rating">★★★★☆ (4.2)</div>
            <p>$149.99</p>
            <button>Add to Cart</button>
        </div>
        
        <!-- Books -->
        <div class="product">
            <img src="https://images.unsplash.com/photo-1544947950-fa07a98d237f?w=250&h=200&fit=crop" alt="Book">
            <h3>Bestseller Novel</h3>
            <div class="rating">★★★★☆ (4.3)</div>
            <p>$14.99</p>
            <button>Add to Cart</button>
        </div>
        <div class="product">
            <img src="https://images.unsplash.com/photo-1481627834876-b7833e8f5570?w=250&h=200&fit=crop" alt="Cookbook">
            <h3>Cookbook Collection</h3>
            <div class="rating">★★★★★ (4.8)</div>
            <p>$29.99</p>
            <button>Add to Cart</button>
        </div>
        
        <!-- Clothing -->
        <div class="product">
            <img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=250&h=200&fit=crop" alt="T-Shirt">
            <h3>Cotton T-Shirt</h3>
            <div class="rating">★★★★☆ (4.1)</div>
            <p>$19.99</p>
            <button>Add to Cart</button>
        </div>
        <div class="product">
            <img src="https://images.unsplash.com/photo-1542272604-787c3835535d?w=250&h=200&fit=crop" alt="Jeans">
            <h3>Denim Jeans</h3>
            <div class="rating">★★★★☆ (4.4)</div>
            <p>$49.99</p>
            <button>Add to Cart</button>
        </div>
        <div class="product">
            <img src="https://images.unsplash.com/photo-1551028719-00167b16eac5?w=250&h=200&fit=crop" alt="Jacket">
            <h3>Leather Jacket</h3>
            <div class="rating">★★★★★ (4.9)</div>
            <p>$89.99</p>
            <button>Add to Cart</button>
        </div>
        
        <!-- Home & Kitchen -->
        <div class="product">
            <img src="https://images.unsplash.com/photo-1556909114-f6e7ad7d3136?w=250&h=200&fit=crop" alt="Blender">
            <h3>High-Speed Blender</h3>
            <div class="rating">★★★★☆ (4.0)</div>
            <p>$79.99</p>
            <button>Add to Cart</button>
        </div>
        <div class="product">
            <img src="https://images.unsplash.com/photo-1586023492125-27b2c045efd7?w=250&h=200&fit=crop" alt="Coffee Maker">
            <h3>Automatic Coffee Maker</h3>
            <div class="rating">★★★★★ (4.7)</div>
            <p>$59.99</p>
            <button>Add to Cart</button>
        </div>
        
        <!-- Sports -->
        <div class="product">
            <img src="https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=250&h=200&fit=crop" alt="Dumbbells">
            <h3>Dumbbell Set</h3>
            <div class="rating">★★★★☆ (4.2)</div>
            <p>$39.99</p>
            <button>Add to Cart</button>
        </div>
        <div class="product">
            <img src="https://images.unsplash.com/photo-1544966503-7cc5ac882d5f?w=250&h=200&fit=crop" alt="Yoga Mat">
            <h3>Yoga Mat</h3>
            <div class="rating">★★★★★ (4.6)</div>
            <p>$24.99</p>
            <button>Add to Cart</button>
        </div>
        
        <!-- Toys & Games -->
        <div class="product">
            <img src="https://images.unsplash.com/photo-1558877385-1199c1af4e1e?w=250&h=200&fit=crop" alt="Board Game">
            <h3>Strategy Board Game</h3>
            <div class="rating">★★★★☆ (4.3)</div>
            <p>$34.99</p>
            <button>Add to Cart</button>
        </div>
        <div class="product">
            <img src="https://images.unsplash.com/photo-1558060370-d644479cb6f7?w=250&h=200&fit=crop" alt="Action Figure">
            <h3>Action Figure Set</h3>
            <div class="rating">★★★★★ (4.8)</div>
            <p>$19.99</p>
            <button>Add to Cart</button>
        </div>
        
        <!-- More items can be added here -->
    </section>
    
    <footer>
        <p>&copy; 2023 Mymarket. All rights reserved.</p>
        <a href="#">Conditions of Use</a> |
        <a href="#">Privacy Notice</a> |
        <a href="#">Interest-Based Ads</a>
    </footer>
</body>
</html>
