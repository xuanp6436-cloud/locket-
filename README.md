

<
<!Xuan An shopp>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Shopp Locket Xuân An💕</title>

<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}

:root{
 --pink:#ff6685;
 --red:#ee465c;
 --cream:#fff8ec;
 --purple:#9d78dc;
}

body{
 font-family:'Nunito',sans-serif;
 background:#fff1f2;
 color:#493344;
 overflow-x:hidden;
}

body:before{
 content:"";
 position:fixed;
 inset:0;
 z-index:-2;
 background:
 radial-gradient(circle at 10% 20%,#ffd3df 0,transparent 35%),
 radial-gradient(circle at 90% 70%,#ffe3b8 0,transparent 35%),
 linear-gradient(135deg,#fff7ee,#ffe8f0);
}

nav{
 max-width:1100px;
 margin:auto;
 padding:20px;
 display:flex;
 justify-content:space-between;
 align-items:center;
}

.brand{
 font-size:21px;
 font-weight:900;
 color:#ed536d;
}

.navbtn{
 text-decoration:none;
 background:white;
 padding:10px 17px;
 border-radius:30px;
 color:#ed536d;
 font-weight:900;
 box-shadow:0 5px 20px #f5a4b533;
}

.hero{
 max-width:1050px;
 margin:25px auto 45px;
 padding:20px;
}

.hero-box{
 background:linear-gradient(120deg,#ff708c,#ff9a78);
 border-radius:35px;
 padding:55px 30px;
 color:white;
 text-align:center;
 position:relative;
 overflow:hidden;
 box-shadow:0 18px 40px #ed617b40;
}

.hero-box:before{
 content:"";
 position:absolute;
 width:220px;
 height:220px;
 background:#ffffff22;
 border-radius:50%;
 top:-100px;
 left:-60px;
}

.hero-box:after{
 content:"";
 position:absolute;
 width:250px;
 height:250px;
 background:#ffffff19;
 border-radius:50%;
 bottom:-150px;
 right:-50px;
}

.hero-content{position:relative;z-index:1}

.character{
 font-size:75px;
 margin-bottom:15px;
 filter:drop-shadow(0 8px 8px #a72e4c40);
}

.hero h1{
 font-size:clamp(30px,6vw,50px);
 font-weight:900;
 line-height:1.2;
 text-shadow:0 4px 10px #a52d4833;
}

.hero p{
 margin-top:15px;
 font-size:16px;
}

.hero-tag{
 display:inline-block;
 margin-top:22px;
 padding:12px 23px;
 border-radius:30px;
 background:#ffffffeb;
 color:#ed536d;
 font-weight:900;
 text-decoration:none;
}

.section{
 max-width:1000px;
 padding:15px 20px;
 margin:auto;
}

.section-title{
 text-align:center;
 font-size:30px;
 font-weight:900;
 color:#e84f70;
 margin-bottom:12px;
}

.section-desc{
 text-align:center;
 color:#977c8c;
 margin-bottom:35px;
}

.products{
 display:grid;
 grid-template-columns:repeat(2,minmax(0,1fr));
 gap:25px;
}

.card{
 background:#ffffffdb;
 border:2px solid white;
 border-radius:28px;
 padding:30px 23px;
 text-align:center;
 box-shadow:0 12px 35px #d87c9b22;
 transition:.3s;
 position:relative;
}

.card:hover{
 transform:translateY(-8px);
 box-shadow:0 20px 40px #d87c9b44;
}

.card-icon{
 width:85px;
 height:85px;
 display:grid;
 place-items:center;
 margin:0 auto 18px;
 background:linear-gradient(135deg,#ffe0e8,#fff0d7);
 border-radius:25px;
 font-size:42px;
}

.card h2{
 font-size:22px;
 font-weight:900;
}

.price{
 color:#ef5373;
 font-size:39px;
 font-weight:900;
 margin:15px 0 5px;
}

.duration{
 color:#9d8795;
 font-size:13px;
}

.features{
 list-style:none;
 margin:22px 0;
 text-align:left;
 line-height:2.1;
 font-size:14px;
 color:#755c6c;
}

.buy{
 display:block;
 text-decoration:none;
 padding:15px;
 border-radius:16px;
 color:white;
 font-weight:900;
 background:linear-gradient(100deg,#ff6586,#ed4869);
 box-shadow:0 8px 18px #ed537344;
 transition:.2s;
}

.buy:hover{transform:scale(1.04)}

.popular{
 position:absolute;
 top:-13px;
 left:50%;
 transform:translateX(-50%);
 background:#ffca64;
 color:#694319;
 padding:7px 19px;
 border-radius:30px;
 font-size:12px;
 font-weight:900;
 white-space:nowrap;
}

.support{
 max-width:650px;
 margin:65px auto 40px;
 padding:35px 20px;
 text-align:center;
 border-radius:30px;
 background:linear-gradient(135deg,#fff,#ffe7ed);
 border:2px solid white;
 box-shadow:0 12px 35px #d87c9b22;
}

.support-icon{font-size:48px}

.support h2{
 font-size:27px;
 color:#e84f70;
 margin:12px 0;
}

.support p{
 color:#927c89;
 margin-bottom:23px;
}

.zalo{
 display:inline-block;
 background:#1689ff;
 color:white;
 padding:15px 28px;
 border-radius:15px;
 font-weight:900;
 text-decoration:none;
 box-shadow:0 8px 20px #1689ff44;
}

footer{
 text-align:center;
 padding:35px 15px;
 background:#fff8f3;
 color:#9b7c8b;
 font-size:13px;
 line-height:2;
}

.floating{
 position:fixed;
 right:18px;
 bottom:20px;
 z-index:10;
 background:#1689ff;
 color:white;
 text-decoration:none;
 padding:14px 20px;
 border-radius:50px;
 font-weight:900;
 box-shadow:0 8px 25px #1689ff55;
}

.sparkle{
 position:fixed;
 top:-30px;
 z-index:-1;
 pointer-events:none;
 animation:fall linear infinite;
}

@keyframes fall{
 to{transform:translateY(110vh) rotate(360deg)}
}

@media(max-width:600px){
 .products{grid-template-columns:1fr}
 .hero-box{padding:45px 18px}
 .hero{margin:10px auto 25px}
 .section-title{font-size:25px}
 .card{padding:27px 20px}
}
</style>
</head>

<body>

<nav>
 <div class="brand">💕 XUÂN AN SHOP</div>
 <a class="navbtn" href="https://zalo.me/0867626345">
 Hỗ trợ ↗
 </a>
</nav>

<section class="hero">
 <div class="hero-box">
  <div class="hero-content">
   <div class="character">🌸❤️🌸</div>
   <h1>SHOPP LOCKET<br>XUÂN AN 💕</h1>
   <p>Thiên đường Locket dành cho bạn ✨</p>
   <p>Giá xinh – Dịch vụ tận tâm – Hỗ trợ nhiệt tình</p>
   <a href="#sanpham" class="hero-tag">
    🛍️ KHÁM PHÁ SHOP
   </a>
  </div>
 </div>
</section>

<section class="section" id="sanpham">
 <h2 class="section-title">🎀 BẢNG GIÁ DỊCH VỤ</h2>
 <p class="section-desc">
 Chọn gói phù hợp với bạn nhé!
 </p>

 <div class="products">

  <div class="card">
   <div class="card-icon">🌷</div>
   <h2>LOCKET 1 NĂM</h2>
   <div class="price">59K</div>
   <div class="duration">12 tháng</div>
   <ul class="features">
    <li>💗 Gói sử dụng 1 năm</li>
    <li>✨ Hỗ trợ tư vấn</li>
    <li>🎀 Đặt hàng qua Zalo</li>
   </ul>
   <a class="buy" href="https://zalo.me/0867626345">
    MUA NGAY 💕
   </a>
  </div>

  <div class="card">
   <div class="popular">⭐ GÓI ĐẶC BIỆT</div>
   <div class="card-icon">👑</div>
   <h2>LOCKET VĨNH VIỄN</h2>
   <div class="price">99K</div>
   <div class="duration">Vĩnh viễn*</div>
   <ul class="features">
    <li>💎 Gói vĩnh viễn*</li>
    <li>✨ Hỗ trợ tư vấn</li>
    <li>🎀 Đặt hàng qua Zalo</li>
   </ul>
   <a class="buy" href="https://zalo.me/0867626345">
    MUA NGAY 💕
   </a>
  </div>

 </div>
</section>

<section class="support">
 <div class="support-icon">💌</div>
 <h2>TRUNG TÂM HỖ TRỢ</h2>
 <p>
 Cần tư vấn hoặc đặt hàng?<br>
 Xuân An luôn sẵn sàng hỗ trợ bạn!
 </p>
 <a class="zalo"
 href="https://zalo.me/0867626345">
 💙 CHAT ZALO NGAY
 </a>
</section>

<footer>
 <h3>💕 SHOPP LOCKET XUÂN AN 💕</h3>
 Cảm ơn bạn đã ghé thăm shop!<br>
 © 2026 Xuân An Shop. All rights reserved.<br>
 <small>*Thời hạn và quyền lợi tùy dịch vụ thực tế.</small>
</footer>

<a class="floating"
 href="https://zalo.me/0867626345">
 💬 ZALO HỖ TRỢ
</a>

<script>
const symbols=['💕','🌸','✨','💗','⭐'];

for(let i=0;i<22;i++){
 const el=document.createElement('div');
 el.className='sparkle';
 el.textContent=symbols[i%symbols.length];
 el.style.left=Math.random()*100+'%';
 el.style.fontSize=(12+Math.random()*17)+'px';
 el.style.animationDuration=(7+Math.random()*9)+'s';
 el.style.animationDelay=(-Math.random()*12)+'s';
 document.body.appendChild(el);
}
</script>

</body>
</html>
