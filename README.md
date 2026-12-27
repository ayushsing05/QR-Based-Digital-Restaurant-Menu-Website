# QR-Based-Digital-Restaurant-Menu-Website
This is a sample Page where a person scan the QR code which initialize the link of this page and select the order he wants to place and then after selecting the order he placed the order via WhatsApp and then the automated written text console generate the order and send it to owner to make the order 


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Garden Table | Digital Menu</title>

<style>
* {
  box-sizing: border-box;
}

:root {
  --cream: #f3f2c8;
  --green: #436c50;
  --dark: #294735;
  --line: #91a181;
  --light: #e4e8bd;
}

body {
  margin: 0;
  background: #e7e5df;
  color: var(--green);
  font-family: Arial, sans-serif;
}

main {
  max-width: 520px;
  min-height: 100vh;
  margin: auto;
  background: var(--cream);
  padding: 20px 22px;
}

.hero {
  width: 100%;
  height: 190px;
  object-fit: cover;
  border-radius: 18px 18px 26px 26px;
}

.brand {
  text-align: center;
  padding: 24px 0 14px;
}

.brand h1 {
  font-family: Georgia, serif;
  font-weight: normal;
  font-size: 40px;
  line-height: 1;
  margin: 0 0 10px;
}

.brand p {
  font-size: 14px;
  margin: 0;
}

.menu-title {
  text-align: center;
  font-size: 20px;
  font-weight: 500;
  margin: 20px 0 12px;
}

/* MENU CATEGORIES */

details {
  border-top: 1px solid var(--line);
}

details:last-child {
  border-bottom: 1px solid var(--line);
}

summary {
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  list-style: none;
  padding: 10px 0;
}

summary::-webkit-details-marker {
  display: none;
}

summary img {
  width: 62px;
  height: 42px;
  border-radius: 12px;
  object-fit: cover;
}

.count {
  font-size: 12px;
  opacity: .8;
}

.arrow {
  margin-left: auto;
  padding-right: 8px;
  transition: transform .2s;
}

details[open] .arrow {
  transform: rotate(180deg);
}

/* FOOD ITEMS */

.food-item {
  display: flex;
  gap: 10px;
  align-items: center;
  padding: 12px 0;
  border-top: 1px solid #c7cfaa;
}

.food-item img {
  width: 62px;
  height: 62px;
  object-fit: cover;
  border-radius: 14px;
}

.food-info {
  flex: 1;
  min-width: 0;
  font-size: 14px;
}

.food-info strong {
  display: block;
  margin-bottom: 5px;
  color: var(--dark);
}

/* QUANTITY BUTTONS */

button {
  font: inherit;
  cursor: pointer;
  border: 0;
}

.add {
  background: var(--green);
  color: white;
  border-radius: 20px;
  padding: 9px 14px;
  font-weight: bold;
  font-size: 14px;
}

.menu-qty,
.qty {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}

.step {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background: var(--green);
  color: white;
  font-size: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.number {
  min-width: 18px;
  text-align: center;
  font-weight: bold;
  color: var(--dark);
}

button:active {
  transform: scale(.96);
}

/* FEATURED FOOD */

.featured {
  text-align: center;
  margin-top: 25px;
}

.featured h2 {
  font: bold 24px Georgia, serif;
  margin: 0 0 4px;
}

.featured p {
  font: 14px Georgia, serif;
  margin: 0 0 14px;
}

.gallery {
  display: flex;
  overflow-x: auto;
  gap: 12px;
  scroll-snap-type: x mandatory;
  scrollbar-width: none;
}

.gallery::-webkit-scrollbar {
  display: none;
}

.gallery figure {
  flex: 0 0 65%;
  margin: 0;
  scroll-snap-align: center;
}

.gallery img {
  width: 100%;
  height: 135px;
  object-fit: cover;
  border-radius: 24px;
}

figcaption {
  font: 16px Georgia, serif;
  padding: 5px;
}

/* CART */

.cart {
  margin-top: 24px;
  padding: 18px;
  background: var(--light);
  border-radius: 20px;
}

.cart h2 {
  font: bold 23px Georgia, serif;
  margin: 0 0 12px;
}

.cart-count {
  font-size: 14px;
  margin-bottom: 8px;
}

.cart-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 12px 0;
  border-bottom: 1px solid var(--line);
}

#total {
  font-size: 21px;
  margin: 16px 0 8px;
}

.action,
.review {
  display: block;
  width: 100%;
  text-align: center;
  padding: 14px;
  border-radius: 12px;
  margin-top: 12px;
  text-decoration: none;
  font-weight: bold;
}

.action {
  background: var(--green);
  color: white;
}

.review {
  background: transparent;
  color: var(--green);
  border: 1px solid var(--green);
}

.action:disabled {
  opacity: .5;
  cursor: not-allowed;
}

footer {
  text-align: center;
  font-size: 12px;
  margin: 24px 0 8px;
}

@media(max-width:360px) {
  main {
    padding: 14px;
  }

  .food-item {
    gap: 7px;
  }

  .food-item img {
    width: 48px;
    height: 48px;
  }

  .menu-qty {
    gap: 4px;
  }
}
</style>
</head>

<body>

<main>

  <!-- RESTAURANT COVER -->
  <img
    class="hero"
    alt="Restaurant interior"
    src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=900&q=85"
  >

  <!-- RESTAURANT NAME -->
  <header class="brand">
    <h1 id="restaurantName"></h1>
    <p id="tagline"></p>
  </header>

  <!-- MENU -->
  <h2 class="menu-title">EXPLORE THE MENU</h2>

  <div id="menu"></div>

  <!-- FEATURED FOOD GALLERY -->
  <section class="featured">
    <h2>From the Garden</h2>
    <p>Fresh creations prepared with passion.</p>
    <div class="gallery" id="gallery"></div>
  </section>

  <!-- SHOPPING CART -->
  <section class="cart">

    <h2>Your Order</h2>

    <div class="cart-count" id="cartCount">
      0 items added
    </div>

    <div id="cart">
      No items added yet.
    </div>

    <h3 id="total">Total: ₹0</h3>

    <button
      class="action"
      id="orderButton"
      onclick="orderWhatsApp()"
      disabled
    >
      Order on WhatsApp
    </button>

  </section>

  <!-- GOOGLE REVIEWS -->
  <a
    class="review"
    id="review"
    target="_blank"
    rel="noopener noreferrer"
    hidden
  >
    ★ Review Us on Google
  </a>

  <footer>
    Powered by <strong>Dine Growth</strong>
  </footer>

</main>

<script>


const restaurant = "Garden Table";

const tagline =
  "Fresh food inspired by the seasons.";

// Country code + WhatsApp number.
// Do not include + or spaces.
const phone = "99999999";

// Paste the actual Google review link.
const reviewLink = "";

// Display restaurant details.

document.title = restaurant + " | Digital Menu";

document.getElementById("restaurantName").textContent =
  restaurant;

document.getElementById("tagline").textContent =
  tagline;

const photos = {

  coffee:
  "https://images.unsplash.com/photo-1461023058943-07fcbe16d735?w=500&q=80",

  food:
  "https://images.unsplash.com/photo-1512621776951-a57141f2eefd?w=500&q=80",

  dessert:
  "https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=500&q=80",

  bowl:
  "https://images.unsplash.com/photo-1546069901-ba9599a7e63c?w=600&q=80"

};

const categories = [

  {
    name: "Coffee",
    image: photos.coffee,

    items: [
      {
        name: "Cappuccino",
        price: 120
      },

      {
        name: "Cold Coffee",
        price: 150
      }
    ]
  },

  {
    name: "Food",
    image: photos.food,

    items: [
      {
        name: "Garden Salad",
        price: 199
      },

      {
        name: "Power Bowl",
        price: 249,
        image: photos.bowl
      }
    ]
  },

  {
    name: "Desserts",
    image: photos.dessert,

    items: [
      {
        name: "Chocolate Cake",
        price: 180
      }
    ]
  }

];



const products = categories.flatMap(category =>

  category.items.map(item => ({

    ...item,

    image: item.image || category.image

  }))

);

// Customer shopping cart.
let cart = {};



function renderMenu() {

  let productIndex = 0;

  document.getElementById("menu").innerHTML =

    categories.map(category => {

      const itemsHTML = category.items.map(item => {

        const id = productIndex++;

        const image = item.image || category.image;

        return `

          <div class="food-item">

            <img src="${image}" alt="${item.name}">

            <div class="food-info">

              <strong>${item.name}</strong>

              ₹${item.price}

            </div>

            <div
              class="menu-qty"
              id="menu-qty-${id}"
            ></div>

          </div>

        `;

      }).join("");

      return `

        <details>

          <summary>

            <img src="${category.image}" alt="">

            <strong>${category.name}</strong>

            <span class="count">

              ${String(category.items.length).padStart(2,"0")}

            </span>

            <span class="arrow">⌄</span>

          </summary>

          ${itemsHTML}

        </details>

      `;

    }).join("");

  updateMenuQuantities();

}



function change(id, amount) {

  if (!products[id]) return;

  cart[id] = (cart[id] || 0) + amount;

  if (cart[id] <= 0) {

    delete cart[id];

  }

  updateMenuQuantities();

  renderCart();

}




function updateMenuQuantities() {

  products.forEach((item, id) => {

    const element = document.getElementById(
      `menu-qty-${id}`
    );

    if (!element) return;

    const quantity = cart[id] || 0;

    if (quantity === 0) {

      element.innerHTML = `

        <button
          class="add"
          onclick="change(${id},1)"
        >

          + Add

        </button>

      `;

    } else {

      element.innerHTML = `

        <button
          class="step"
          aria-label="Remove one ${item.name}"
          onclick="change(${id},-1)"
        >

          −

        </button>

        <span class="number">

          ${quantity}

        </span>

        <button
          class="step"
          aria-label="Add one ${item.name}"
          onclick="change(${id},1)"
        >

          +

        </button>

      `;

    }

  });

}

function calculateTotal() {

  return Object.keys(cart).reduce(

    (sum, id) =>

      sum + products[id].price * cart[id],

    0

  );

}



function renderCart() {

  const ids = Object.keys(cart);

  const itemCount = ids.reduce(

    (sum, id) => sum + cart[id],

    0

  );

  document.getElementById("cartCount").textContent =

    `${itemCount} item${itemCount === 1 ? "" : "s"} added`;

  document.getElementById("cart").innerHTML =

    ids.length

      ? ids.map(id => `

          <div class="cart-row">

            <div>

              <strong>${products[id].name}</strong>

              <br>

              ₹${products[id].price * cart[id]}

            </div>

            <div class="qty">

              <button
                class="step"
                onclick="change(${id},-1)"
                aria-label="Remove one"
              >

                −

              </button>

              <span class="number">

                ${cart[id]}

              </span>

              <button
                class="step"
                onclick="change(${id},1)"
                aria-label="Add one"
              >

                +

              </button>

            </div>

          </div>

        `).join("")

      : "No items added yet.";

  document.getElementById("total").textContent =

    "Total: ₹" + calculateTotal();

  document.getElementById("orderButton").disabled =

    ids.length === 0;

}



function orderWhatsApp() {

  const ids = Object.keys(cart);

  if (!ids.length) {

    alert("Please add food items first.");

    return;

  }

  let message =

    `Hello ${restaurant}!\n\n`;

  message +=

    "I would like to place an order:\n\n";

  ids.forEach((id, index) => {

    const item = products[id];

    const quantity = cart[id];

    const subtotal = item.price * quantity;

    message +=

      `${index + 1}. ${item.name} x ${quantity}` +

      ` = ₹${subtotal}\n`;

  });

  message +=

    `\nTotal: ₹${calculateTotal()}`;

  message +=

    "\n\nPlease confirm my order.";

  const url =

    `https://wa.me/${phone}?text=` +

    encodeURIComponent(message);

  window.location.href = url;

}


const featuredItems = [

  {
    name: "Garden Salad",
    image: photos.food
  },

  {
    name: "Power Bowl",
    image: photos.bowl
  },

  {
    name: "Cold Coffee",
    image: photos.coffee
  }

];

document.getElementById("gallery").innerHTML =

  featuredItems.map(item => `

    <figure>

      <img
        src="${item.image}"
        alt="${item.name}"
      >

      <figcaption>

        ${item.name}

      </figcaption>

    </figure>

  `).join("");



if (reviewLink.trim()) {

  const reviewButton =

    document.getElementById("review");

  reviewButton.href = reviewLink;

  reviewButton.hidden = false;

}




renderMenu();

renderCart();

</script>

</body>
</html>
