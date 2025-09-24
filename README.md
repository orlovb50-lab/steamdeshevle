import os
import requests
from flask import Flask, render_template_string, request

app = Flask(__name__)

# Получаем список игр (только платные)
def get_steam_games(limit=1000):
    url = "https://api.steampowered.com/ISteamApps/GetAppList/v2/"
    response = requests.get(url).json()
    apps = response["applist"]["apps"][:limit]

    games = []
    for app in apps:
        appid = app["appid"]
        name = app["name"]
        # Исключаем бесплатные игры по "фейковым" условиям (appid < 10) — для примера
        if len(name.strip()) == 0:
            continue
        image = f"https://cdn.cloudflare.steamstatic.com/steam/apps/{appid}/header.jpg"
        price = (appid % 4000) + 200
        new_price = round(price * 0.3, 2)
        games.append({"appid": appid, "title": name, "price": price, "new_price": new_price, "image": image})
    return games

html_template = """
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>STEAMDESHEVLE</title>
<style>
body { margin:0; font-family:Arial,sans-serif; background:#121212; color:#fff; transition:0.3s; }
body.light { background:#f5f5f5; color:#111; }
header { padding:15px 20px; display:flex; justify-content:space-between; align-items:center; background:#1e1e1e; }
body.light header { background:#ddd; }
.logo { font-weight:bold; font-size:22px; }
#themeToggle { background:#000; color:#fff; border:none; padding:6px 10px; cursor:pointer; border-radius:5px; }
body.light #themeToggle { background:#fff; color:#000; border:1px solid #888; }
#searchBar { padding:6px 10px; border-radius:5px; border:none; width:200px; }
body.light #searchBar { border:1px solid #888; }
.games-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(220px,1fr)); gap:20px; padding:20px; }
.game-card { background:#1e1e1e; border-radius:10px; overflow:hidden; box-shadow:0 0 10px rgba(0,0,0,0.5); transition:0.2s; }
body.light .game-card { background:#fff; }
.game-card:hover { transform:translateY(-5px); }
.game-card img { width:100%; height:140px; object-fit:cover; }
.game-info { padding:10px; }
.price { margin:6px 0; }
.old-price { text-decoration:line-through; color:#888; margin-right:6px; }
.new-price { color:#4caf50; font-weight:bold; }
.contact { font-size:13px; color:#aaa; }
#cartBtn { position:fixed; bottom:10px; right:10px; background:#000; color:#fff; border:none; padding:10px 15px; border-radius:5px; cursor:pointer; }
body.light #cartBtn { background:#fff; color:#000; border:1px solid #888; }
#cartModal { display:none; position:fixed; bottom:50px; right:10px; background:#1e1e1e; padding:15px; border-radius:10px; max-width:300px; max-height:400px; overflow:auto; color:#fff; }
body.light #cartModal { background:#fff; color:#000; border:1px solid #888; }
.cart-item { display:flex; justify-content:space-between; margin-bottom:8px; }
.remove-btn { cursor:pointer; color:red; font-weight:bold; }
body.light .remove-btn { color:red; }
</style>
</head>
<body>
<header>
<div class="logo">STEAMDESHEVLE</div>
<div>
<input type="text" id="searchBar" placeholder="Поиск...">
<button id="themeToggle">Сменить тему</button>
</div>
</header>

<div class="games-grid" id="games">
{% for g in games %}
<div class="game-card" data-title="{{g.title}}">
  <img src="{{g.image}}" alt="{{g.title}}" onerror="this.src='https://via.placeholder.com/600x200?text=No+Image'">
  <div class="game-info">
    <h3>{{g.title}}</h3>
    <div class="price">
      <span class="old-price">{{g.price}} ₽</span>
      <span class="new-price">{{g.new_price}} ₽</span>
    </div>
    <div class="contact">
      Discord: fuuuvumen<br>
      Steam: 1886354108<br>
      Email: steamdeshevle@gmail.com
    </div>
    <button class="addBtn">Добавить в корзину</button>
  </div>
</div>
{% endfor %}
</div>

<button id="cartBtn">🛒 Корзина</button>
<div id="cartModal"></div>

<script>
document.getElementById("themeToggle").addEventListener("click", ()=>{
  document.body.classList.toggle("light");
});
const searchBar = document.getElementById("searchBar");
searchBar.addEventListener("input", ()=>{
  const query = searchBar.value.toLowerCase();
  document.querySelectorAll(".game-card").forEach(card=>{
    const title = card.getAttribute("data-title").toLowerCase();
    card.style.display = title.includes(query) ? "" : "none";
  });
});

// Корзина
let cart = JSON.parse(localStorage.getItem("cart")||"[]");
const cartBtn = document.getElementById("cartBtn");
const cartModal = document.getElementById("cartModal");

function updateCart(){
  localStorage.setItem("cart", JSON.stringify(cart));
  cartModal.innerHTML = "";
  if(cart.length===0){cartModal.innerHTML="<p>Корзина пуста</p>"; return;}
  cart.forEach((item,index)=>{
    const div = document.createElement("div");
    div.className="cart-item";
    div.innerHTML=`${item.title} - ${item.new_price} ₽ <span class="remove-btn" data-index="${index}">x</span>`;
    cartModal.appendChild(div);
  });
  document.querySelectorAll(".remove-btn").forEach(btn=>{
    btn.onclick = ()=>{cart.splice(btn.dataset.index,1); updateCart();}
  });
}

document.querySelectorAll(".addBtn").forEach((btn,i)=>{
  btn.onclick = ()=>{
    const card = btn.closest(".game-card");
    const title = card.querySelector("h3").innerText;
    const price = card.querySelector(".new-price").innerText.replace(" ₽","");
    cart.push({title, new_price: price});
    updateCart();
    alert("Добавлено в корзину: "+title);
  };
});

cartBtn.onclick = ()=>{cartModal.style.display = cartModal.style.display==="block"?"none":"block";}
updateCart();
</script>
</body>
</html>
"""

@app.route("/Steamdeshevo")
def home():
    games = get_steam_games()
    return render_template_string(html_template, games=games)

if __name__=="__main__":
    port = int(os.environ.get("PORT", 5000))
    app.run(host="0.0.0.0", port=port)
