# Flavoured-cheese
World best flavoured cheese
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Baruwal Special Cheese</title>
  <meta name="description" content="Baruwal Special Cheese — premium homemade cheese. Order via WhatsApp." />
  <style>
    :root{
      --accent:#C68642;
      --muted:#6b7280;
      --bg:#fafafa;
      --card:#ffffff;
    }
    *{box-sizing:border-box}
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial; margin:0; background:var(--bg); color:#111}
    .container{max-width:1100px;margin:0 auto;padding:20px}
    header{display:flex;align-items:center;justify-content:space-between;gap:16px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{
      width:56px;height:56px;border-radius:8px;
      background:linear-gradient(135deg,var(--accent),#b45b2a);display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700;font-size:18px;
      box-shadow:0 6px 18px rgba(0,0,0,0.08)
    }
    h1{margin:0;font-size:20px}
    p.lead{margin:0;color:var(--muted);font-size:14px}
    .hero{display:grid;grid-template-columns:1fr 380px;gap:24px;margin-top:22px}
    @media (max-width:900px){ .hero{grid-template-columns:1fr} .aside{order:2} }
    .card{background:var(--card);padding:16px;border-radius:12px;box-shadow:0 6px 20px rgba(0,0,0,0.04)}
    .product{display:flex;gap:16px;align-items:center;}
    .pimg{width:160px;height:160px;border-radius:10px;object-fit:cover;flex-shrink:0}
    .pmeta{flex:1}
    .price{font-size:20px;font-weight:700;color:var(--accent)}
    .desc{color:var(--muted);margin-top:6px;font-size:14px}
    .qty{display:inline-flex;align-items:center;border-radius:8px;overflow:hidden;margin-top:12px}
    .qty button{background:#f3f4f6;border:0;padding:8px 12px;font-weight:700;cursor:pointer}
    .qty span{padding:8px 14px;min-width:48px;text-align:center;background:#fff;border-left:1px solid #eee;border-right:1px solid #eee}
    .order-row{display:flex;gap:8px;margin-top:14px;flex-wrap:wrap}
    .btn{
      display:inline-flex;align-items:center;gap:8px;border:0;padding:10px 14px;border-radius:10px;cursor:pointer;font-weight:700
    }
    .btn-order{background:#25D366;color:#fff}
    .btn-contact{background:#111;color:#fff}
    .note{font-size:13px;color:var(--muted);margin-top:12px}
    .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:18px}
    @media (max-width:700px){ .gallery{grid-template-columns:repeat(2,1fr)} }
    .thumb{width:100%;height:100px;object-fit:cover;border-radius:8px}
    footer{margin-top:28px;text-align:center;color:var(--muted);font-size:13px;padding:12px 0}
    .badge{display:inline-block;padding:6px 10px;border-radius:999px;background:rgba(0,0,0,0.06);font-size:13px}
    .center{display:flex;align-items:center;justify-content:center}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">BC</div>
        <div>
          <h1>Baruwal Special Cheese</h1>
          <p class="lead">Premium homemade cheese — rich taste, natural ingredients.</p>
        </div>
      </div>
      <div class="center">
        <div class="badge">Order via WhatsApp</div>
      </div>
    </header>

    <main class="hero">
      <section>
        <div class="card product">
          <img class="pimg" id="mainImg" src="https://images.unsplash.com/photo-1617191512584-5d6b5c0b1e9e?auto=format&fit=crop&w=800&q=60" alt="Baruwal Special Cheese">
          <div class="pmeta">
            <div style="display:flex;align-items:baseline;justify-content:space-between;gap:12px">
              <div>
                <div style="font-size:18px;font-weight:800">Baruwal Special Cheese</div>
                <div class="desc">Handmade, matured to perfection. Soft, creamy texture — perfect for sandwiches, pasta, and special meals.</div>
              </div>
              <div class="price">Rs <span id="price">450</span></div>
            </div>
            <div class="note">Weight: 250g • Freshly packed • Store at 4°C</div>
            <div class="qty">
              <button id="dec">-</button>
              <span id="qty">1</span>
              <button id="inc">+</button>
            </div>
            <div class="order-row">
              <button class="btn btn-order" id="orderBtn">
                Order on WhatsApp
              </button>
              <button class="btn btn-contact" id="callBtn">Call: 9864672952</button>
            </div>
            <div class="note">Tap "Order on WhatsApp" to send a pre-filled order message.</div>
          </div>
        </div>

        <div class="card" style="margin-top:14px">
          <div style="font-weight:700;margin-bottom:8px">Gallery</div>
          <div class="gallery">
            <img class="thumb" src="https://images.unsplash.com/photo-1604908177522-9b3d0f6d7f0f?auto=format&fit=crop&w=800&q=60" alt="">
            <img class="thumb" src="https://images.unsplash.com/photo-1543353071-087092ec393f?auto=format&fit=crop&w=800&q=60" alt="">
            <img class="thumb" src="https://images.unsplash.com/photo-1541542684-4f37f1f6e2c2?auto=format&fit=crop&w=800&q=60" alt="">
          </div>
        </div>

        <div class="card" style="margin-top:14px">
          <div style="font-weight:700;margin-bottom:8px">About this Cheese</div>
          <p style="margin:0;color:var(--muted);line-height:1.5">
            Baruwal Special Cheese is made from fresh milk with traditional methods and matured for a balanced taste.
            No preservatives. Great on toast, pasta, salads, and as a snack.
          </p>
          <div style="margin-top:12px;font-weight:700">Ingredients</div>
          <ul style="margin:6px 0 0 18px;color:var(--muted)">
            <li>Fresh cow/yak milk</li>
            <li>Salt</li>
            <li>Natural culture</li>
            <li>Herbs (optional)</li>
          </ul>
        </div>
      </section>

      <aside class="aside">
        <div class="card">
          <div style="font-weight:700">Contact & Delivery</div>
          <div style="margin-top:10px">
            <div style="font-size:14px"><strong>Phone / WhatsApp:</strong></div>
            <div style="margin-top:6px"><a id="waNumber" href="#" style="color:var(--accent);text-decoration:none">9864672952</a></div>
            <div style="margin-top:12px"><strong>Delivery Areas</strong>
              <div style="color:var(--muted);margin-top:6px">Kathmandu valley • Lalitpur • Bhaktapur</div>
            </div>
            <div style="margin-top:12px"><strong>Opening Hours</strong>
              <div style="color:var(--muted);margin-top:6px">Mon - Sat: 8:00 AM - 8:00 PM</div>
            </div>
          </div>
        </div>
      </aside>
    </main>

    <footer>
      © <span id="year"></span> Baruwal Special Cheese — Made with care
    </footer>
  </div>

  <script>
    const PHONE = "9779864672952";
    const PRICE = 450;
    const PRODUCT_NAME = "Baruwal Special Cheese (250g)";
    const CURRENCY = "Rs";

    document.getElementById('year').innerText = new Date().getFullYear();
    document.getElementById('price').innerText = PRICE;

    let qty = 1;
    const elQty = document.getElementById('qty');
    document.getElementById('inc').addEventListener('click', ()=>{ qty++; elQty.innerText = qty; });
    document.getElementById('dec').addEventListener('click', ()=>{ if(qty>1) qty--; elQty.innerText = qty; });

    function buildWhatsAppLink(){
      const phoneClean = PHONE.replace(/\D/g,'');
      const msg = encodeURIComponent(
        `Hello, I want to order *${PRODUCT_NAME}*.\nQuantity: ${qty}\nTotal: ${CURRENCY} ${PRICE * qty}\nName:\nAddress:\nNote:`
      );
      return `https://wa.me/${phoneClean}?text=${msg}`;
    }

    document.getElementById('orderBtn').addEventListener('click', ()=>{
      window.open(buildWhatsAppLink(), '_blank');
    });

    const waLinkEl = document.getElementById('waNumber');
    waLinkEl.href = `https://wa.me/${PHONE.replace(/\D/g,'')}`;

    document.getElementById('callBtn').addEventListener('click', ()=>{
      window.location = `tel:${PHONE.replace(/\D/g,'')}`;
    });

    document.querySelectorAll('.thumb').forEach(img=>{
      img.addEventListener('click', ()=>{ document.getElementById('mainImg').src = img.src; });
    });
  </script>
</body>
</html>
