# Buyman_suite
Clothes store 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Buyman</title>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', Tahoma;
  background: #0b1220;
  color: white;
}

/* Navbar */
header {
  display: flex;
  justify-content: space-between;
  padding: 20px 40px;
  background: rgba(0,0,0,0.6);
  backdrop-filter: blur(10px);
  position: sticky;
  top: 0;
}

.logo {
  font-size: 26px;
  font-weight: bold;
  color: #facc15;
}

nav a {
  margin: 0 15px;
  text-decoration: none;
  color: #e2e8f0;
  transition: 0.3s;
}

nav a:hover {
  color: #38bdf8;
}

/* Hero */
.hero {
  height: 90vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  background: linear-gradient(135deg,#0b1220,#020617);
}

.hero h1 {
  font-size: 60px;
}

.hero span {
  color: #38bdf8;
}

.hero p {
  color: #94a3b8;
  margin-top: 10px;
  font-size: 18px;
}

.hero button {
  margin-top: 25px;
  padding: 15px 35px;
  border: none;
  background: linear-gradient(90deg,#facc15,#4ade80,#38bdf8);
  color: black;
  font-weight: bold;
  cursor: pointer;
  border-radius: 30px;
  transition: 0.3s;
}

.hero button:hover {
  transform: scale(1.1);
}

/* Categories */
.categories {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px,1fr));
  gap: 25px;
  padding: 60px;
}

.cat {
  height: 220px;
  border-radius: 15px;
  display: flex;
  align-items: end;
  padding: 20px;
  font-size: 22px;
  font-weight: bold;
  color: white;
  background-size: cover;
  position: relative;
  overflow: hidden;
}

.cat::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(to top,rgba(0,0,0,0.8),transparent);
}

.cat span {
  position: relative;
  z-index: 2;
}

/* Footer */
footer {
  text-align: center;
  padding: 25px;
  background: #020617;
  color: #94a3b8;
}
</style>
</head>

<body>

<header>
  <div class="logo">Buyman</div>
  <nav>
    <a href="#">الرئيسية</a>
    <a href="#">منتجات</a>
    <a href="#">تواصل</a>
  </nav>
</header>

<section class="hero">
  <div>
    <h1>Buyman <span>Luxury</span></h1>
    <p>أناقة رجالية بمستوى فاخر</p>
    <button>تسوق الآن</button>
  </div>
</section>

<section class="categories">

  <div class="cat" style="background-image:url('https://images.unsplash.com/photo-1516822003754-cca485356ecb')">
    <span>تيشيرتات</span>
  </div>

  <div class="cat" style="background-image:url('https://images.unsplash.com/photo-1520974735194-6c8c6f7c2d88')">
    <span>جينز</span>
  </div>

  <div class="cat" style="background-image:url('https://images.unsplash.com/photo-1490481651871-ab68de25d43d')">
    <span>قمصان</span>
  </div>

</section>

<footer>
  <p>© 2026 Buyman — جميع الحقوق محفوظة</p>
</footer>

</body>
</html>
