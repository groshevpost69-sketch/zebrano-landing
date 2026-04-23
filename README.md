# Лэндинг для элитной мебели "ZEBRANO CASA"

Как продакт-менеджер и дизайнер, я создал премиальный лэндинг с учётом следующих принципов:

**Стратегия продукта:**
- 🎯 УТП: эксклюзивность, итальянское качество, персональный дизайн
- 🎨 Визуальная иерархия: от эмоций → к доверию → к действию
- 💎 Премиум-позиционирование через типографику и пространство
- 📊 Конверсионные блоки: hero CTA, консультация дизайнера, showroom-визит

**Дизайн-решения:**
- Палитра: тёплые бежевые, глубокий коричневый, золотой акцент
- Шрифты: Playfair Display (заголовки) + Inter (текст)
- Анимации на скролле, parallax, hover-эффекты
- Mobile-first адаптив

```html
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZEBRANO CASA — Элитная итальянская мебель дляценителей</title>
<meta name="description" content="Эксклюзивная мебель премиум-класса от ведущих итальянских фабрик. Персональный дизайн интерьера, доставка и сборка по всей России.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700;900&family=Inter:wght@300;400;500;600&family=Cormorant+Garamond:wght@300;400;500&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#faf7f2;
  --bg-dark:#1a1613;
  --cream:#f5efe6;
  --sand:#e8ddc9;
  --gold:#b8935a;
  --gold-light:#d4b584;
  --brown:#3d2f24;
  --brown-light:#5a4634;
  --text:#2a211a;
  --text-muted:#7a6c5d;
  --line:#e5dcc9;
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  font-family:'Inter',sans-serif;
  color:var(--text);
  background:var(--bg);
  line-height:1.6;
  overflow-x:hidden;
}
img{max-width:100%;display:block}
a{text-decoration:none;color:inherit}
.container{max-width:1360px;margin:0 auto;padding:0 40px}
h1,h2,h3,h4{font-family:'Playfair Display',serif;font-weight:500;letter-spacing:-.01em;line-height:1.15}

/* ===== HEADER ===== */
.header{
  position:fixed;top:0;left:0;right:0;z-index:100;
  padding:20px 0;
  background:rgba(250,247,242,.85);
  backdrop-filter:blur(20px);
  border-bottom:1px solid transparent;
  transition:all .4s ease;
}
.header.scrolled{padding:14px 0;border-bottom-color:var(--line);background:rgba(250,247,242,.95)}
.header-inner{display:flex;align-items:center;justify-content:space-between}
.logo{
  font-family:'Playfair Display',serif;
  font-size:24px;font-weight:600;
  letter-spacing:.25em;
  color:var(--brown);
}
.logo span{color:var(--gold);font-weight:400}
.nav{display:flex;gap:40px}
.nav a{
  font-size:13px;font-weight:500;
  letter-spacing:.12em;text-transform:uppercase;
  color:var(--text);
  position:relative;padding:6px 0;transition:color .3s;
}
.nav a::after{
  content:'';position:absolute;bottom:0;left:50%;
  width:0;height:1px;background:var(--gold);
  transition:all .3s;transform:translateX(-50%);
}
.nav a:hover{color:var(--gold)}
.nav a:hover::after{width:100%}
.header-actions{display:flex;align-items:center;gap:20px}
.phone{
  font-size:14px;font-weight:500;color:var(--brown);
  display:flex;align-items:center;gap:8px;
}
.btn{
  display:inline-flex;align-items:center;justify-content:center;gap:10px;
  padding:14px 32px;
  font-size:12px;font-weight:600;
  letter-spacing:.18em;text-transform:uppercase;
  border:none;cursor:pointer;
  transition:all .4s ease;
  font-family:inherit;
}
.btn-primary{
  background:var(--brown);color:#fff;
}
.btn-primary:hover{background:var(--gold);transform:translateY(-2px);box-shadow:0 10px 30px rgba(184,147,90,.4)}
.btn-outline{
  background:transparent;color:var(--brown);
  border:1px solid var(--brown);
}
.btn-outline:hover{background:var(--brown);color:#fff}
.btn-light{background:#fff;color:var(--brown)}
.btn-light:hover{background:var(--gold);color:#fff}
.burger{display:none;flex-direction:column;gap:5px;cursor:pointer;padding:8px}
.burger span{width:24px;height:1.5px;background:var(--brown);transition:.3s}

/* ===== HERO ===== */
.hero{
  position:relative;min-height:100vh;
  display:flex;align-items:center;
  padding-top:100px;
  overflow:hidden;
}
.hero-bg{
  position:absolute;inset:0;
  background:
    linear-gradient(105deg,rgba(26,22,19,.55) 0%,rgba(26,22,19,.2) 50%,transparent 100%),
    url('https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?w=1920&q=90') center/cover;
  transform:scale(1.05);
  transition:transform8s ease;
}
.hero.loaded .hero-bg{transform:scale(1)}
.hero-content{position:relative;z-index:2;max-width:680px;color:#fff}
.hero-tag{
  display:inline-flex;align-items:center;gap:12px;
  font-size:12px;letter-spacing:.3em;text-transform:uppercase;
  color:var(--gold-light);
  margin-bottom:30px;opacity:0;animation:slideUp .8s .3s forwards;
}
.hero-tag::before{content:'';width:40px;height:1px;background:var(--gold-light)}
.hero h1{
  font-size:clamp(40px,6vw,84px);
  font-weight:400;
  margin-bottom:28px;
  opacity:0;animation:slideUp .9s .5s forwards;
}
.hero h1 em{font-style:italic;color:var(--gold-light);font-weight:400}
.hero-sub{
  font-size:18px;color:rgba(255,255,255,.85);
  margin-bottom:44px;max-width:520px;
  font-weight:300;
  opacity:0;animation:slideUp .9s .7s forwards;
}
.hero-actions{
  display:flex;gap:16px;flex-wrap:wrap;
  opacity:0;animation:slideUp .9s .9s forwards;
}
.hero-meta{
  position:absolute;bottom:40px;left:0;right:0;z-index:2;
  display:flex;justify-content:space-between;align-items:flex-end;
  color:#fff;
  opacity:0;animation:fadeIn 1s1.2s forwards;
}
.hero-stats{display:flex;gap:60px}
.hero-stat .num{
  font-family:'Playfair Display',serif;
  font-size:42px;font-weight:500;color:var(--gold-light);
  line-height:1;
}
.hero-stat .lbl{
  font-size:12px;letter-spacing:.2em;text-transform:uppercase;
  opacity:.75;margin-top:8px;
}
.scroll-hint{
  display:flex;flex-direction:column;align-items:center;gap:12px;
  font-size:11px;letter-spacing:.2em;text-transform:uppercase;
  opacity:.7;
}
.scroll-line{
  width:1px;height:60px;background:#fff;
  position:relative;overflow:hidden;
}
.scroll-line::after{
  content:'';position:absolute;top:-60px;left:0;right:0;
  height:60px;background:var(--gold-light);
  animation:scroll 2s infinite;
}
@keyframes scroll{to{top:60px}}
@keyframes slideUp{from{opacity:0;transform:translateY(40px)}to{opacity:1;transform:translateY(0)}}
@keyframes fadeIn{to{opacity:1}}

/* ===== MARQUEE ===== */
.marquee{
  background:var(--brown);
  padding:28px 0;
  overflow:hidden;
  border-top:1px solid var(--gold);
  border-bottom:1px solid var(--gold);
}
.marquee-track{
  display:flex;gap:80px;
  animation:marquee 40s linear infinite;
  white-space:nowrap;
}
.marquee span{
  font-family:'Playfair Display',serif;
  font-size:22px;color:var(--gold-light);
  font-style:italic;
  letter-spacing:.08em;
}
.marquee span::after{content:'✦';margin-left:80px;color:var(--gold)}
@keyframes marquee{to{transform:translateX(-50%)}}

/* ===== SECTION BASE ===== */
section{padding:120px 0;position:relative}
.section-head{text-align:center;margin-bottom:80px;max-width:720px;margin-left:auto;margin-right:auto}
.section-tag{
  display:inline-block;
  font-size:12px;letter-spacing:.3em;text-transform:uppercase;
  color:var(--gold);margin-bottom:20px;font-weight:500;
}
.section-head h2{
  font-size:clamp(34px,4.5vw,58px);
  margin-bottom:20px;
}
.section-head h2 em{font-style:italic;color:var(--gold)}
.section-head p{color:var(--text-muted);font-size:17px;font-weight:300}

/* ===== CATEGORIES ===== */
.categories{background:var(--cream)}
.cat-grid{
  display:grid;
  grid-template-columns:repeat(12,1fr);
  gap:24px;
}
.cat-card{
  position:relative;
  overflow:hidden;
  cursor:pointer;
  min-height:420px;
  background:#333;
}
.cat-card.large{grid-column:span 8;min-height:560px}
.cat-card.medium{grid-column:span 4;min-height:560px}
.cat-card.small{grid-column:span 4}
.cat-card img{
  width:100%;height:100%;object-fit:cover;
  position:absolute;inset:0;
  transition:transform 1s ease;
}
.cat-card:hover img{transform:scale(1.08)}
.cat-card::after{
  content:'';position:absolute;inset:0;
  background:linear-gradient(to top,rgba(26,22,19,.85) 0%,rgba(26,22,19,.2) 50%,transparent 100%);
}
.cat-info{
  position:absolute;bottom:0;left:0;right:0;z-index:2;
  padding:36px;color:#fff;
}
.cat-info h3{
  font-size:30px;margin-bottom:10px;font-weight:500;
}
.cat-info p{font-size:14px;opacity:.85;margin-bottom:20px;font-weight:300}
.cat-link{
  display:inline-flex;align-items:center;gap:10px;
  font-size:12px;letter-spacing:.18em;text-transform:uppercase;
  color:var(--gold-light);font-weight:500;
  transition:gap .3s;
}
.cat-card:hover .cat-link{gap:18px}

/* ===== COLLECTION ===== */
.collection{background:var(--bg)}
.col-tabs{
  display:flex;justify-content:center;gap:10px;
  margin-bottom:60px;flex-wrap:wrap;
}
.col-tab{
  padding:12px 28px;
  font-size:12px;letter-spacing:.15em;text-transform:uppercase;
  border:1px solid var(--line);
  background:transparent;cursor:pointer;
  transition:all .3s;
  color:var(--text-muted);font-family:inherit;font-weight:500;
}
.col-tab.active,.col-tab:hover{
  background:var(--brown);color:#fff;border-color:var(--brown);
}
.products{
  display:grid;
  grid-template-columns:repeat(4,1fr);
  gap:32px;
}
.product{
  cursor:pointer;
  transition:transform .4s;
}
.product-img{
  position:relative;
  aspect-ratio:3/4;
  overflow:hidden;
  background:var(--sand);margin-bottom:20px;
}
.product-img img{
  width:100%;height:100%;object-fit:cover;
  transition:transform 1s ease,opacity .4s;
}
.product:hover .product-img img{transform:scale(1.06)}
.product-badge{
  position:absolute;top:16px;left:16px;
  background:var(--brown);color:#fff;
  padding:6px 14px;font-size:10px;
  letter-spacing:.18em;text-transform:uppercase;
}
.product-badge.gold{background:var(--gold)}
.product-fav{
  position:absolute;top:16px;right:16px;
  width:40px;height:40px;border-radius:50%;
  background:rgba(255,255,255,.9);
  display:flex;align-items:center;justify-content:center;
  cursor:pointer;
  opacity:0;transform:translateY(-10px);
  transition:all .3s;
}
.product:hover .product-fav{opacity:1;transform:translateY(0)}
.product-fav:hover{background:var(--gold);color:#fff}
.product-quick{
  position:absolute;bottom:0;left:0;right:0;
  padding:14px;background:var(--brown);color:#fff;
  text-align:center;font-size:11px;letter-spacing:.18em;
  text-transform:uppercase;font-weight:500;
  transform:translateY(100%);transition:transform .4s;
}
.product:hover .product-quick{transform:translateY(0)}
.product-brand{
  font-size:11px;letter-spacing:.2em;text-transform:uppercase;
  color:var(--gold);margin-bottom:8px;font-weight:500;
}
.product-name{
  font-family:'Playfair Display',serif;
  font-size:20px;font-weight:500;
  margin-bottom:8px;
}
.product-desc{font-size:13px;color:var(--text-muted);margin-bottom:14px}
.product-price{
  display:flex;align-items:baseline;justify-content:space-between;
}
.product-price .price{
  font-family:'Playfair Display',serif;
  font-size:22px;color:var(--brown);
}
.product-price .old{
  font-size:14px;color:var(--text-muted);
  text-decoration:line-through;
}

/* ===== BRANDS ===== */
.brands{
  background:var(--bg-dark);
  color:#fff;
  padding:100px 0;
}
.brands .section-head h2{color:#fff}
.brands .section-head p{color:rgba(255,255,255,.7)}
.brand-grid{
  display:grid;
  grid-template-columns:repeat(6,1fr);
  gap:0;
  border-top:1px solid rgba(255,255,255,.1);
  border-left:1px solid rgba(255,255,255,.1);
}
.brand-item{
  padding:50px 30px;
  text-align:center;
  border-right:1px solid rgba(255,255,255,.1);
  border-bottom:1px solid rgba(255,255,255,.1);
  font-family:'Playfair Display',serif;
  font-size:22px;font-style:italic;
  color:rgba(255,255,255,.6);
  transition:all .4s;cursor:pointer;
}
.brand-item:hover{
  background:rgba(184,147,90,.1);
  color:var(--gold-light);
  transform:scale(1.02);
}

/* ===== STORY ===== */
.story{background:var(--cream);padding:140px 0}
.story-grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:100px;
  align-items:center;
}
.story-img{
  position:relative;
  aspect-ratio:4/5;
}
.story-img img{
  width:100%;height:100%;object-fit:cover;
}
.story-img::before{
  content:'';position:absolute;
  top:-30px;left:-30px;right:30px;bottom:30px;
  border:1px solid var(--gold);
  z-index:-1;
}
.story-content .section-tag{color:var(--gold)}
.story-content h2{
  font-size:clamp(32px,4vw,52px);
  margin-bottom:30px;
}
.story-content h2 em{font-style:italic;color:var(--gold)}
.story-content p{
  color:var(--text-muted);margin-bottom:20px;
  font-size:16px;font-weight:300;
}
.story-features{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:30px;
  margin-top:40px;
}
.story-feat{display:flex;gap:16px}
.story-feat .num{
  font-family:'Playfair Display',serif;
  font-size:36px;color:var(--gold);
  line-height:1;font-weight:500;
}
.story-feat h4{font-size:16px;margin-bottom:6px}
.story-feat p{font-size:13px;margin:0}

/* ===== SERVICES ===== */
.services{background:var(--bg)}
.serv-grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:40px;
}
.serv{
  padding:50px 40px;
  background:var(--cream);
  text-align:center;
  transition:all .4s;
  position:relative;
  overflow:hidden;
}
.serv::before{
  content:'';position:absolute;
  top:0;left:0;width:0;height:3px;
  background:var(--gold);
  transition:width .6s;
}
.serv:hover{transform:translateY(-8px);box-shadow:0 20px 60px rgba(61,47,36,.15)}
.serv:hover::before{width:100%}
.serv-num{
  font-family:'Playfair Display',serif;
  font-size:16px;color:var(--gold);
  letter-spacing:.2em;
  margin-bottom:30px;
}
.serv-icon{
  width:60px;height:60px;
  margin:0 auto 24px;
  color:var(--gold);
}
.serv h3{font-size:24px;margin-bottom:16px}
.serv p{color:var(--text-muted);font-size:14px}

/* ===== DESIGNER ===== */
.designer{
  background:url('https://images.unsplash.com/photo-1618220179428-22790b461013?w=1920&q=85') center/cover fixed;
  position:relative;
  padding:160px 0;
  color:#fff;
  text-align:center;
}
.designer::before{
  content:'';position:absolute;inset:0;
  background:rgba(26,22,19,.7);
}
.designer-inner{position:relative;z-index:2;max-width:720px;margin:0 auto}
.designer .section-tag{color:var(--gold-light)}
.designer h2{
  font-size:clamp(36px,5vw,64px);
  color:#fff;margin-bottom:26px;
}
.designer h2 em{font-style:italic;color:var(--gold-light)}
.designer p{
  color:rgba(255,255,255,.85);
  font-size:18px;margin-bottom:40px;
  font-weight:300;
}
.des-benefits{
  display:flex;justify-content:center;gap:50px;
  margin-bottom:50px;flex-wrap:wrap;
}
.des-benefit{
  display:flex;align-items:center;gap:10px;
  font-size:14px;
}
.des-benefit::before{
  content:'✓';color:var(--gold-light);
  font-size:18px;
}

/* ===== TESTIMONIALS ===== */
.testimonials{background:var(--cream)}
.test-grid{
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:30px;
}
.test{
  background:#fff;padding:40px;
  position:relative;
}
.test-quote{
  font-family:'Playfair Display',serif;
  font-size:80px;color:var(--gold);
  line-height:.5;
  position:absolute;top:30px;right:30px;
  opacity:.3;
}
.test-stars{color:var(--gold);margin-bottom:20px;letter-spacing:4px}
.test-text{
  font-family:'Cormorant Garamond',serif;
  font-size:19px;font-style:italic;
  color:var(--text);margin-bottom:24px;
  line-height:1.5;
}
.test-author{display:flex;align-items:center;gap:14px}
.test-avatar{
  width:50px;height:50px;border-radius:50%;
  background:var(--sand);
  display:flex;align-items:center;justify-content:center;
  font-family:'Playfair Display',serif;
  font-size:20px;color:var(--brown);
}
.test-name{font-weight:600;font-size:15px}
.test-role{font-size:12px;color:var(--text-muted)}

/* ===== SHOWROOM ===== */
.showroom{
  display:grid;
  grid-template-columns:1fr 1fr;
  min-height:620px;
  background:var(--brown);
  color:#fff;
  padding:0;
}
.showroom-img{
  background:url('https://images.unsplash.com/photo-1556228453-efd6c1ff04f6?w=1200&q=85') center/cover;
  min-height:400px;
}
.showroom-content{
  padding:100px 80px;
  display:flex;flex-direction:column;justify-content:center;
}
.showroom .section-tag{color:var(--gold-light);text-align:left}
.showroom h2{
  font-size:clamp(32px,4vw,52px);
  color:#fff;margin-bottom:24px;
}
.showroom h2 em{font-style:italic;color:var(--gold-light)}
.showroom p{color:rgba(255,255,255,.8);margin-bottom:30px;font-weight:300}
.showroom-info{margin-bottom:40px}
.showroom-info > div
