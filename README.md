
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Shopp Locket Xuân An💕</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap');

:root{
 --pink:#ff6488;
 --purple:#9774e8;
 --bg:#f8f6fc;
 --text:#332c43;
 --muted:#91899e;
 --white:#fff;
 --border:#eee9f5;
}
*{box-sizing:border-box;margin:0;padding:0}
body{
 font-family:Nunito,Arial,sans-serif;
 background:var(--bg);
 color:var(--text);
}
button,input{font:inherit}
button{cursor:pointer}
header{
 background:linear-gradient(120deg,#ff6385,#a77be9);
 color:white;padding:19px 16px;
 box-shadow:0 5px 20px #a77be933;
}
.top{
 max-width:1050px;margin:auto;
 display:flex;align-items:center;
 justify-content:space-between;gap:10px;
}
.brand{font-size:21px;font-weight:900}
.brand small{display:block;font-size:11px;font-weight:600}
.status{
 background:#ffffff25;padding:7px 12px;
 border-radius:30px;font-size:12px;
}
.container{max-width:1050px;margin:22px auto;padding:0 15px}
.tabs{
 display:grid;grid-template-columns:repeat(3,1fr);
 background:white;padding:5px;border-radius:15px;
 gap:5px;box-shadow:0 4px 15px #332c430b;
}
.tab{
 border:0;background:transparent;padding:12px 4px;
 border-radius:11px;color:var(--muted);
 font-weight:900;font-size:13px;
}
.tab.active{
 background:linear-gradient(120deg,#ff6488,#a77be9);
 color:white;
}
.panel{display:none;margin-top:20px}
.panel.active{display:block}
.box{
 background:white;border:1px solid var(--border);
 border-radius:19px;padding:20px;margin-bottom:16px;
 box-shadow:0 5px 18px #332c4308;
}
h2{font-size:19px;margin-bottom:13px}
h3{font-size:15px}
.muted{color:var(--muted);font-size:13px;line-height:1.7}
.banner{
 background:linear-gradient(120deg,#ff6488,#a77be9);
 color:white;border:0;text-align:center;
 padding:30px 20px;
}
.banner .emoji{font-size:42px;margin-bottom:10px}
.banner h1{font-size:25px;font-weight:900}
.banner p{font-size:13px;margin-top:8px}
.steps{display:grid;gap:12px}
.step{
 background:#faf8ff;padding:14px;border-radius:13px;
 font-size:13px;line-height:1.7;
}
.step b{color:#8b68d6}
.input{
 width:100%;padding:14px;border:1px solid var(--border);
 border-radius:12px;outline:none;margin:9px 0;
 background:#fcfbff;
}
.input:focus{border-color:var(--purple)}
.primary,.secondary{
 border:0;padding:12px 15px;border-radius:11px;
 font-weight:900;font-size:13px;
}
.primary{
 background:linear-gradient(110deg,#ff6488,#a77be9);
 color:white;
}
.secondary{background:#f3effc;color:#7658bb}
.full{width:100%}
.result{
 margin-top:13px;padding:13px;border-radius:12px;
 background:#f5f1ff;font-size:13px;display:none;
 line-height:1.8;
}
.modules{
 display:grid;grid-template-columns:repeat(3,1fr);
 gap:10px;margin-top:16px;
}
.module{
 border:1px solid var(--border);background:#fff;
 border-radius:15px;padding:15px 5px;
 text-align:center;min-height:93px;
 transition:.2s;
}
.module:hover{border-color:var(--pink);transform:translateY(-3px)}
.module .ico{font-size:25px}
.module h3{font-size:11px;margin-top:7px}
.module small{font-size:10px;color:var(--muted)}
.prices{
 display:grid;grid-template-columns:repeat(2,1fr);
 gap:15px;
}
.price-card{
 border:1px solid var(--border);
 border-radius:19px;padding:20px 12px;
 text-align:center;position:relative;
}
.price-card.featured{border:2px solid #ff82a0}
.price-card .ico{font-size:37px}
.price{font-size:29px;color:#f05b83;font-weight:900;margin:12px 0}
.price-card p{font-size:12px;color:var(--muted);margin-bottom:17px}
.pill{
 display:inline-block;background:#fff0f4;
 color:#e9527b;padding:5px 10px;
 border-radius:20px;font-size:10px;font-weight:900;
 margin-bottom:10px;
}
.support{
 text-align:center;
 background:linear-gradient(130deg,#fff0f5,#f3efff);
}
.zalo{
 display:inline-block;background:#1689ff;color:white;
 text-decoration:none;padding:13px 22px;
 border-radius:12px;font-weight:900;margin-top:12px;
}
footer{text-align:center;padding:25px 12px;color:var(--muted);font-size:12px}
.float{
 position:fixed;bottom:18px;right:15px;
 background:#1689ff;color:white;
 text-decoration:none;padding:13px 17px;
 border-radius:40px;font-weight:900;
 box-shadow:0 5px 20px #1689ff55;
}
.modal-bg{
 display:none;position:fixed;inset:0;
 background:#17132388;z-index:20;
 align-items:center;justify-content:center;padding:18px;
}
.modal{
 width:100%;max-width:380px;background:white;
 border-radius:20px;padding:23px;text-align:center;
}
.close{
 float:right;border:0;background:#f5eff9;
 border-radius:50%;width:28px;height:28px;
}
@media(max-width:550px){
 .brand{font-size:17px}
 .modules{grid-template-columns:repeat(3,1fr)}
 .prices{grid-template-columns:1fr}
 .container{margin-top:15px}
}
</style>
</head>
<body>

<header>
 <div class="top">
  <div class="brand">
   💕 Shopp Locket Xuân An
   <small>LOCKET PREMIUM SHOP ✨</small>
  </div>
  <div class="status">● SHOP ONLINE</div>
 </div>
</header>

<div class="container">

 <div class="tabs">
  <button class="tab active" onclick="showTab('home',this)">⌂ Vận hành</button>
  <button class="tab" onclick="showTab('locket',this)">♡ Locket</button>
  <button class="tab" onclick="showTab('price',this)">₫ Bảng giá</button>
 </div>

 <!-- TRANG VẬN HÀNH -->
 <section class="panel active" id="home">

  <div class="box banner">
   <div class="emoji">🌸 💗 🌸</div>
   <h1>SH OPP LOCKET XUÂN AN</h1>
   <p>Chào mừng bạn đến với cửa hàng của Xuân An!</p>
   <p>✨ Dịch vụ tận tâm - Hỗ trợ nhiệt tình ✨</p>
  </div>

  <div class="box">
   <h2>📖 Hướng dẫn vận hành</h2>
   <div class="steps">
    <div class="step">
     <b>01. Chọn dịch vụ</b><br>
     Xem bảng giá và lựa chọn gói phù hợp.
    </div>
    <div class="step">
     <b>02. Liên hệ đặt hàng</b><br>
     Nhấn nút mua hàng để liên hệ Xuân An qua Zalo.
    </div>
    <div class="step">
     <b>03. Xác nhận dịch vụ</b><br>
     Trao đổi rõ quyền lợi và thời hạn trước khi thanh toán.
    </div>
    <div class="step">
     <b>04. Hỗ trợ</b><br>
     Liên hệ shop nếu cần tư vấn hoặc hỗ trợ.
    </div>
   </div>
  </div>

  <div class="box support">
   <h2>💬 Cần hỗ trợ?</h2>
   <p class="muted">Xuân An luôn sẵn sàng tư vấn cho bạn.</p>
   <a class="zalo" href="https://zalo.me/0867626345">
    💙 LIÊN HỆ ZALO
   </a>
  </div>
 </section>

 <!-- TRANG LOCKET -->
 <section class="panel" id="locket">

  <div class="box">
   <h2>♡ Quản lý Locket</h2>
   <p class="muted">
    Nhập username để tạo bản xem trước thông tin.
    Đây là chức năng demo, không truy cập tài khoản thật.
   </p>
   <input class="input" id="username"
    placeholder="Nhập @username Locket...">
   <button class="primary full" onclick="checkUser()">
    🔍 KIỂM TRA USERNAME
   </button>
   <div class="result" id="userResult"></div>
  </div>

  <div class="box">
   <h2>✨ Tiện ích Locket</h2>
   <p class="muted">Chọn một tiện ích để xem thông tin.</p>

   <div class="modules">
    <button class="module" onclick="openModule('Ghim Note ❄️','Giao diện giới thiệu tính năng ghim ghi chú.')">
     <div class="ico">✍️</div>
     <h3>Ghim Note</h3>
     <small>Ghi chú</small>
    </button>

    <button class="module" onclick="openModule('Ghi chú','Khu vực giới thiệu tiện ích ghi chú.')">
     <div class="ico">📝</div>
     <h3>Ghi chú</h3>
     <small>Notes</small>
    </button>

    <button class="module" onclick="openModule('Khung riêng','Xem giới thiệu các mẫu khung ảnh.')">
     <div class="ico">🖼️</div>
     <h3>Khung riêng</h3>
     <small>Frames</small>
    </button>

    <button class="module" onclick="openModule('Widget 7 ngày','Xem giới thiệu widget 7 ngày.')">
     <div class="ico">📱</div>
     <h3>Widget</h3>
     <small>7 ngày</small>
    </button>

    <button class="module" onclick="openModule('Đĩa nhạc','Xem giới thiệu tiện ích đĩa nhạc.')">
     <div class="ico">💿</div>
     <h3>Đĩa nhạc</h3>
     <small>Music</small>
    </button>

    <button class="module" onclick="openModule('Ngày Gold','Xem thông tin về gói Gold.')">
     <div class="ico">🏅</div>
     <h3>Ngày Gold</h3>
     <small>Gold</small>
    </button>

    <button class="module" onclick="openModule('Cá nhân hóa','Giới thiệu các tùy chỉnh giao diện.')">
     <div class="ico">✨</div>
     <h3>Cá nhân hóa</h3>
     <small>Customize</small>
    </button>

    <button class="module" onclick="openModule('Key AI','Khu vực giới thiệu tiện ích AI.')">
     <div class="ico">🤖</div>
     <h3>Key AI</h3>
     <small>AI</small>
    </button>

    <button class="module" onclick="openModule('Xem trước','Đây là khu vực xem trước giao diện demo.')">
     <div class="ico">👁️</div>
     <h3>Xem trước</h3>
     <small>Preview</small>
    </button>

    <button class="module" onclick="openModule('Kiểm tra lỗi','Khu vực hướng dẫn xử lý lỗi thông thường.')">
     <div class="ico">🩺</div>
     <h3>Kiểm tra lỗi</h3>
     <small>Support</small>
    </button>

    <button class="module" onclick="openModule('Làm mới nick','Liên hệ shop để được tư vấn.')">
     <div class="ico">🔄</div>
     <h3>Làm mới nick</h3>
     <small>Refresh</small>
    </button>

    <button class="module" onclick="showTab('price',document.querySelectorAll('.tab')[2])">
     <div class="ico">💎</div>
     <h3>Nâng cấp</h3>
     <small>VIP</small>
    </button>
   </div>
  </div>

  <div class="box">
   <h2>📋 Danh sách kích hoạt</h2>
   <p class="muted">
    Chưa có dữ liệu kích hoạt. Các trạng thái thực tế
    cần được xác nhận qua shop.
   </p>
  </div>
 </section>

 <!-- TRANG BẢNG GIÁ -->
 <section class="panel" id="price">

  <div class="box banner">
   <div class="emoji">💎🎀💎</div>
   <h1>BẢNG GIÁ LOCKET</h1>
   <p>Chọn gói dịch vụ bạn yêu thích!</p>
  </div>

  <div class="prices">
   <div class="box price-card">
    <div class="ico">🌷</div>
    <h3>LOCKET 1 NĂM</h3>
    <div class="price">59.000đ</div>
    <p>Thời hạn 12 tháng</p>
    <a class="zalo" href="https://zalo.me/0867626345">
     MUA NGAY 💗
    </a>
   </div>

   <div class="box price-card">
    <div class="pill">⭐ GÓI ĐẶC BIỆT</div>
    <div class="ico">👑</div>
    <h3>LOCKET VĨNH VIỄN</h3>
    <div class="price">99.000đ</div>
    <p>Gói vĩnh viễn*</p>
    <a class="zalo" href="https://zalo.me/0867626345">
     MUA NGAY 💗
    </a>
   </div>
  </div>

  <div class="box support">
   <h2>💌 ĐẶT HÀNG NGAY</h2>
   <p class="muted">
    Liên hệ Xuân An để xác nhận gói và quyền lợi dịch vụ.
   </p>
   <a class="zalo" href="https://zalo.me/0867626345">
    💙 CHAT VỚI XUÂN AN
   </a>
  </div>
 </section>

</div>

<footer>
 <b>💕 SHOPP LOCKET XUÂN AN 💕</b><br>
 Cảm ơn bạn đã ghé thăm shop!<br>
 © 2026 Xuân An Shop<br>
 *Gói vĩnh viễn cần xác nhận quyền lợi thực tế.
</footer>

<a class="float" href="https://zalo.me/0867626345">
 💬 Hỗ trợ
</a>

<!-- HỘP THÔNG TIN -->
<div class="modal-bg" id="modal">
 <div class="modal">
  <button class="close" onclick="closeModal()">✕</button>
  <div style="font-size:38px;margin:15px">💗</div>
  <h2 id="modalTitle"></h2>
  <p class="muted" id="modalText"></p>
  <a class="zalo" href="https://zalo.me/0867626345">
   Liên hệ hỗ trợ
  </a>
 </div>
</div>

<script>
function showTab(id,btn){
 document.querySelectorAll('.panel').forEach(p=>{
  p.classList.remove('active');
 });
 document.getElementById(id).classList.add('active');

 document.querySelectorAll('.tab').forEach(t=>{
  t.classList.remove('active');
 });
 btn.classList.add('active');
 window.scrollTo({top:0,behavior:'smooth'});
}

function checkUser(){
 const value=document.getElementById('username').value.trim();
 const result=document.getElementById('userResult');

 result.style.display='block';

 if(!value){
  result.innerHTML='⚠️ Vui lòng nhập username!';
  return;
 }

 result.innerHTML=
 '💗 Username: <b>'+escapeHTML(value)+'</b><br>'+
 'ℹ️ Đây là bản xem trước demo.<br>'+
 'Trạng thái tài khoản thật chưa được xác minh.<br>'+
 '<a href="https://zalo.me/0867626345">Liên hệ shop để được hỗ trợ</a>';
}

function escapeHTML(str){
 return str.replace(/[&<>"']/g,function(c){
  return {'&':'&amp;','<':'&lt;','>':'&gt;',
  '"':'&quot;',"'":'&#39;'}[c];
 });
}

function openModule(title,description){
 document.getElementById('modalTitle').textContent=title;
 document.getElementById('modalText').textContent=description;
 document.getElementById('modal').style.display='flex';
}

function closeModal(){
 document.getElementById('modal').style.display='none';
}

document.getElementById('modal').addEventListener('click',function(e){
 if(e.target===this)closeModal();
});
</script>
</body>
</html>
