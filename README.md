<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>MapaFood</title>
  <link rel="stylesheet" href="style.css">
</head>

<body>

<header>
  <h1>🍔 MapaFood</h1>
  <input type="text" id="search" placeholder="Buscar restaurante...">
</header>

<div class="container">

  <div id="map"></div>

  <div class="sidebar">
    <h2>Restaurantes</h2>
    <ul id="lista"></ul>
  </div>

</div>

<script src="script.js"></script>
<script src="https://maps.googleapis.com/maps/api/js?key=AIzaSyCqzZw4fXuIhb1Sk_FeHa0GN5ca_c9kM9k&callback=initMap" async defer></script>

</body>
</html>




let map;
let markers = [];

const restaurantes = [
  {
    nome: "Lanchonete do João",
    latitude: -15.8,
    longitude: -47.9,
    cardapio: ["Hambúrguer - R$15", "Batata - R$10"]
  },
  {
    nome: "Pizza Top",
    latitude: -15.81,
    longitude: -47.91,
    cardapio: ["Pizza Calabresa - R$30", "Suco - R$7"]
  },
  {
    nome: "Hamburgueria BR",
    latitude: -15.79,
    longitude: -47.88,
    cardapio: ["X-Burguer - R$18", "Milkshake - R$12"]
  }
];

function initMap() {
  map = new google.maps.Map(document.getElementById("map"), {
    center: { lat: -15.8, lng: -47.9 },
    zoom: 13,
  });

  renderRestaurantes(restaurantes);

  // localização do usuário
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(pos => {
      const user = {
        lat: pos.coords.latitude,
        lng: pos.coords.longitude
      };

      map.setCenter(user);

      new google.maps.Marker({
        position: user,
        map: map,
        title: "Você está aqui",
        icon: "http://maps.google.com/mapfiles/ms/icons/blue-dot.png"
      });
    });
  }
}

// Renderizar lista + mapa
function renderRestaurantes(lista) {
  const ul = document.getElementById("lista");
  ul.innerHTML = "";

  // limpar markers antigos
  markers.forEach(m => m.setMap(null));
  markers = [];

  lista.forEach(r => {

    // marker
    const marker = new google.maps.Marker({
      position: { lat: r.latitude, lng: r.longitude },
      map: map,
      title: r.nome
    });

    markers.push(marker);

    const info = new google.maps.InfoWindow({
      content: `
        <div style="color:black">
          <h3>${r.nome}</h3>
          ${r.cardapio.map(item => `<p>${item}</p>`).join("")}
        </div>
      `
    });

    marker.addListener("click", () => {
      info.open(map, marker);
    });

    // lista lateral
    const li = document.createElement("li");
    li.textContent = r.nome;

    li.onclick = () => {
      map.setCenter({ lat: r.latitude, lng: r.longitude });
      info.open(map, marker);
    };

    ul.appendChild(li);
  });
}

// BUSCA
document.getElementById("search").addEventListener("input", e => {
  const texto = e.target.value.toLowerCase();

  const filtrados = restaurantes.filter(r =>
    r.nome.toLowerCase().includes(texto)
  );

  renderRestaurantes(filtrados);
});




* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', sans-serif;
}

body {
  background: #0f172a;
  color: #fff;
}

/* HEADER */
header {
  padding: 15px;
  background: #020617;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

header h1 {
  color: #38bdf8;
}

#search {
  padding: 8px;
  border-radius: 8px;
  border: none;
  width: 200px;
}

/* LAYOUT */
.container {
  display: flex;
  height: calc(100vh - 70px);
}

/* MAPA */
#map {
  flex: 2;
}

/* SIDEBAR */
.sidebar {
  flex: 1;
  background: #020617;
  padding: 15px;
  overflow-y: auto;
}

.sidebar h2 {
  margin-bottom: 10px;
}

.sidebar ul {
  list-style: none;
}

.sidebar li {
  background: #1e293b;
  margin-bottom: 10px;
  padding: 10px;
  border-radius: 10px;
  cursor: pointer;
  transition: 0.2s;
}

.sidebar li:hover {
  background: #38bdf8;
  color: #000;
}
