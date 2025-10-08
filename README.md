# yeaungmyweb
 E-commerce Website
<!DOCTYPE html>
<html lang="my">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>YeAung Store - E-commerce Website</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
        }
        
        /* Header */
        header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 1rem 0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: bold;
        }
        
        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }
        
        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: opacity 0.3s;
        }
        
        .nav-links a:hover {
            opacity: 0.8;
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            text-align: center;
            padding: 6rem 2rem;
        }
        
        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            animation: fadeInUp 1s;
        }
        
        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1.2s;
        }
        
        .btn {
            display: inline-block;
            padding: 1rem 2rem;
            background: white;
            color: #667eea;
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            transition: transform 0.3s;
            animation: fadeInUp 1.4s;
        }
        
        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }
        
        /* Products Section */
        .products {
            max-width: 1200px;
            margin: 4rem auto;
            padding: 0 2rem;
        }
        
        .products h2 {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #667eea;
        }
        
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
        }
        
        .product-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }
        
        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.2);
        }
        
        .product-image {
            width: 100%;
            height: 250px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
        }
        
        .product-info {
            padding: 1.5rem;
        }
        
        .product-info h3 {
            margin-bottom: 0.5rem;
            color: #333;
        }
        
        .product-info p {
            color: #666;
            margin-bottom: 1rem;
        }
        
        .price {
            font-size: 1.5rem;
            color: #667eea;
            font-weight: bold;
            margin-bottom: 1rem;
        }
        
        .add-to-cart {
            width: 100%;
            padding: 0.8rem;
            background: #667eea;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: bold;
            transition: background 0.3s;
        }
        
        .add-to-cart:hover {
            background: #764ba2;
        }
        
        /* Footer */
        footer {
            background: #2d3748;
            color: white;
            text-align: center;
            padding: 2rem;
            margin-top: 4rem;
        }
        
        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2rem;
            }
            
            .nav-links {
                gap: 1rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav>
            <div class="logo">🛍️ YeAung Store</div>
            <ul class="nav-links">
                <li><a href="#home">ပင်မစာမျက်နှာ</a></li>
                <li><a href="#products">ကုန်ပစ္စည်းများ</a></li>
                <li><a href="#about">အကြောင်း</a></li>
                <li><a href="#contact">ဆက်သွယ်ရန်</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <h1>မင်္ဂလာပါ YeAung Store မှ ကြိုဆိုပါတယ် 🎉</h1>
        <p>အရည်အသွေးမြင့် ကုန်ပစ္စည်းများကို သင့်အိမ်အရောက် ပို့ဆောင်ပေးပါတယ်</p>
        <a href="#products" class="btn">ဈေးဝယ်ရန် စတင်ပါ</a>
    </section>

    <!-- Products Section -->
    <section class="products" id="products">
        <h2>⭐ လူကြိုက်များသော ကုန်ပစ္စည်းများ</h2>
        <div class="product-grid">
            <!-- Product 1 -->
            <div class="product-card">
                <div class="product-image">📱</div>
                <div class="product-info">
                    <h3>စမတ်ဖုန်း</h3>
                    <p>နောက်ဆုံးပေါ် နည်းပညာဖြင့် ပြုလုပ်ထားသော စမတ်ဖုန်း</p>
                    <div class="price">500,000 Ks</div>
                    <button class="add-to-cart">စျေးခြင်းထဲထည့်ရန်</button>
                </div>
            </div>

            <!-- Product 2 -->
            <div class="product-card">
                <div class="product-image">💻</div>
                <div class="product-info">
                    <h3>လက်ပ်တော့</h3>
                    <p>အလုပ်နဲ့ ဖျော်ဖြေရေးအတွက် အကောင်းဆုံး</p>
                    <div class="price">1,200,000 Ks</div>
                    <button class="add-to-cart">စျေးခြင်းထဲထည့်ရန်</button>
                </div>
            </div>

            <!-- Product 3 -->
            <div class="product-card">
                <div class="product-image">🎧</div>
                <div class="product-info">
                    <h3>နားကြပ်</h3>
                    <p>အသံကောင်းမွန်သော ကြိုးမဲ့ နားကြပ်</p>
                    <div class="price">150,000 Ks</div>
                    <button class="add-to-cart">စျေးခြင်းထဲထည့်ရန်</button>
                </div>
            </div>

            <!-- Product 4 -->
            <div class="product-card">
                <div class="product-image">⌚</div>
                <div class="product-info">
                    <h3>စမတ်နာရီ</h3>
                    <p>ကျန်းမာရေးစောင့်ကြည့်နိုင်သော စမတ်နာရီ</p>
                    <div class="price">200,000 Ks</div>
                    <button class="add-to-cart">စျေးခြင်းထဲထည့်ရန်</button>
                </div>
            </div>

            <!-- Product 5 -->
            <div class="product-card">
                <div class="product-image">📷</div>
                <div class="product-info">
                    <h3>ကင်မရာ</h3>
                    <p>ပရော်ဖက်ရှင်နယ် အဆင့်မြင့် ကင်မရာ</p>
                    <div class="price">800,000 Ks</div>
                    <button class="add-to-cart">စျေးခြင်းထဲထည့်ရန်</button>
                </div>
            </div>

            <!-- Product 6 -->
            <div class="product-card">
                <div class="product-image">🎮</div>
                <div class="product-info">
                    <h3>ဂိမ်းကွန်ဆိုး</h3>
                    <p>နောက်ဆုံးပေါ် ဂိမ်းကစားစက်</p>
                    <div class="price">600,000 Ks</div>
                    <button class="add-to-cart">စျေးခြင်းထဲထည့်ရန်</button>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>© 2024 YeAung Store. All rights reserved.</p>
        <p>📧 contact@yeaungstore.com | 📱 09-123-456-789</p>
    </footer>

    <script>
        // Add to cart functionality
        document.querySelectorAll('.add-to-cart').forEach(button => {
            button.addEventListener('click', function() {
                alert('ကုန်ပစ္စည်းကို စျေးခြင်းထဲ ထည့်ပြီးပါပြီ! 🛒');
            });
        });
    </script>
</body>
</html>
