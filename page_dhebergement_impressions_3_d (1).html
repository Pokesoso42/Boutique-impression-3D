<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Boutique Impressions 3D</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #f5f5f5;
      color: #333;
    }

    header {
      background: #111;
      color: white;
      padding: 25px;
      text-align: center;
    }

    .container {
      max-width: 1000px;
      margin: 20px auto;
      padding: 10px;
    }

    .box {
      background: white;
      padding: 15px;
      border-radius: 10px;
      margin-bottom: 20px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }

    input, textarea {
      width: 100%;
      margin-top: 10px;
      padding: 10px;
      border: 1px solid #ddd;
      border-radius: 5px;
    }

    button {
      margin-top: 10px;
      padding: 10px 15px;
      border: none;
      background: #111;
      color: white;
      cursor: pointer;
      border-radius: 5px;
    }

    button:hover {
      opacity: 0.9;
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 15px;
    }

    .card {
      background: white;
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      position: relative;
    }

    .card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
    }

    .card-content {
      padding: 10px;
    }

    .title {
      font-weight: bold;
      font-size: 16px;
    }

    .price {
      color: green;
      font-weight: bold;
      margin-top: 5px;
    }

    .delete {
      position: absolute;
      top: 10px;
      right: 10px;
      background: red;
      color: white;
      border: none;
      border-radius: 5px;
      padding: 5px;
      cursor: pointer;
    }

    .info {
      font-size: 13px;
      color: #666;
    }
  </style>
</head>
<body>

<header>
  <h1>Boutique Impressions 3D</h1>
  <p>Figurines, créations personnalisées et modèles uniques</p>
</header>

<div class="container">

  <div class="box">
    <h2>Ajouter une création</h2>
    <input type="text" id="title" placeholder="Nom du produit" />
    <input type="text" id="price" placeholder="Prix (€)" />
    <textarea id="desc" placeholder="Description"></textarea>
    <input type="file" id="image" accept="image/*" />
    <button onclick="addItem()">Ajouter</button>
  </div>

  <div class="gallery" id="gallery"></div>

</div>

<script>
  let items = JSON.parse(localStorage.getItem('items3d')) || [];

  function saveItems() {
    localStorage.setItem('items3d', JSON.stringify(items));
  }

  function renderItems() {
    const gallery = document.getElementById('gallery');
    gallery.innerHTML = '';

    items.forEach((item, index) => {
      const card = document.createElement('div');
      card.className = 'card';

      card.innerHTML = `
        <button class="delete" onclick="deleteItem(${index})">X</button>
        <img src="${item.image}" />
        <div class="card-content">
          <div class="title">${item.title}</div>
          <div class="price">${item.price} €</div>
          <p>${item.desc}</p>
        </div>
      `;

      gallery.appendChild(card);
    });
  }

  function addItem() {
    const title = document.getElementById('title').value;
    const price = document.getElementById('price').value;
    const desc = document.getElementById('desc').value;
    const imageInput = document.getElementById('image');

    if (!title || !price || !desc || !imageInput.files[0]) {
      alert('Remplis tous les champs');
      return;
    }

    const reader = new FileReader();

    reader.onload = function(e) {
      items.push({
        title,
        price,
        desc,
        image: e.target.result
      });

      saveItems();
      renderItems();
    };

    reader.readAsDataURL(imageInput.files[0]);

    document.getElementById('title').value = '';
    document.getElementById('price').value = '';
    document.getElementById('desc').value = '';
    document.getElementById('image').value = '';
  }

  function deleteItem(index) {
    items.splice(index, 1);
    saveItems();
    renderItems();
  }

  renderItems();
</script>

</body>
</html>
