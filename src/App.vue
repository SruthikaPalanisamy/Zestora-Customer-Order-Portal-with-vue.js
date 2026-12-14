
<script setup>
import { ref, computed } from 'vue'

const email = ref('')
const password = ref('')
const message = ref('')
const success = ref('')
const loggedIn = ref(false)
const loading = ref(false)
const placingOrder = ref(false)

const products = ref([])
const cart = ref([])
const orders = ref([])
const search = ref('')

const API = '/api/method/zestora_foods.api.'

// Common API function
async function request(url, options = {}) {
  const response = await fetch(url, {
    credentials: 'include',
    ...options
  })

  const data = await response.json()

  if (!response.ok) {
    throw new Error(
      data.exception ||
      data.message ||
      `Request failed (${response.status})`
    )
  }

  return data.message
}

// Customer Login
async function login() {
  message.value = ''
  success.value = ''
  loading.value = true

  try {
    await request('/api/method/login', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        usr: email.value,
        pwd: password.value
      })
    })

    loggedIn.value = true
    password.value = ''

    await getProducts()
    await getOrders()

  } catch (error) {
    message.value = error.message
  } finally {
    loading.value = false
  }
}

// Get Products
async function getProducts() {
  try {
    products.value = await request(
      API + 'get_products'
    ) || []

  } catch (error) {
    message.value = 'Products: ' + error.message
  }
}

// Search Products
const filteredProducts = computed(() => {
  return products.value.filter(item =>
    item.item_name.toLowerCase().includes(
      search.value.toLowerCase()
    )
  )
})

// Add to Cart
function addToCart(item) {
  const existing = cart.value.find(
    p => p.item_code === item.item_code
  )

  if (existing) {
    existing.qty += 1
  } else {
    cart.value.push({
      ...item,
      qty: 1
    })
  }
}

// Remove from Cart
function removeItem(index) {
  cart.value.splice(index, 1)
}

// Total Quantity
const totalQty = computed(() => {
  return cart.value.reduce(
    (total, item) => total + Number(item.qty), 0
  )
})

// Total Amount
const totalAmount = computed(() => {
  return cart.value.reduce(
    (total, item) => total + item.qty * item.rate, 0
  )
})

// Quantity Validation
const invalidCart = computed(() => {
  return cart.value.some(item =>
    !Number.isFinite(item.qty) ||
    item.qty <= 0 ||
    item.qty > 10000
  )
})

// CSRF Token
async function getToken() {
  return await request(API + 'get_csrf_token')
}

// Place Order
async function placeOrder() {
  if (!cart.value.length ||
      invalidCart.value ||
      placingOrder.value) return

  message.value = ''
  success.value = ''
  placingOrder.value = true

  try {
    const token = await getToken()

    const data = await request(
      API + 'place_order', {
        method: 'POST',

        headers: {
          'Content-Type': 'application/json',
          'X-Frappe-CSRF-Token': token
        },

        body: JSON.stringify({
          items: cart.value.map(item => ({
            item_code: item.item_code,
            qty: item.qty
          }))
        })
      }
    )

    success.value =
      'Order ' + data.order_id +
      ' placed successfully! Waiting for manager approval.'

    cart.value = []

    await getOrders()

  } catch (error) {
    message.value = error.message
  } finally {
    placingOrder.value = false
  }
}

// Get My Orders
async function getOrders() {
  try {
    orders.value = await request(
      API + 'get_my_orders'
    ) || []

  } catch (error) {
    message.value = 'Orders: ' + error.message
  }
}

// Logout
async function logout() {
  try {
    const token = await getToken()

    await request('/api/method/logout', {
      method: 'POST',
      headers: {
        'X-Frappe-CSRF-Token': token
      }
    })

    loggedIn.value = false
    products.value = []
    cart.value = []
    orders.value = []
    email.value = ''
    password.value = ''
    message.value = ''
    success.value = ''

  } catch (error) {
    message.value = error.message
  }
}

// Status Colour
function statusClass(status) {
  return (status || '')
    .toLowerCase()
    .replaceAll(' ', '-')
}
</script>

<template>

  <!-- Navigation -->

  <nav>
    <h2>🌿 Zestora Foods</h2>

    <div v-if="loggedIn" class="nav-links">
      <a href="#products">Products</a>
      <a href="#cart">🛒 Cart ({{ totalQty }})</a>
      <a href="#orders">My Orders</a>
      <button class="logout-btn" @click="logout">
        Logout
      </button>
    </div>

    <span v-else>Customer Portal</span>
  </nav>

  <!-- Login Page -->

  <div v-if="!loggedIn" class="login-container">

    <div class="login">

      <div class="logo">🍿</div>

      <h1>Welcome Back!</h1>

      <p>Login to explore our delicious snacks</p>

      <form @submit.prevent="login">

        <label>Email Address</label>

        <input
          v-model="email"
          type="email"
          placeholder="Enter your email"
          required
        />

        <label>Password</label>

        <input
          v-model="password"
          type="password"
          placeholder="Enter your password"
          required
        />

        <button type="submit" :disabled="loading">
          {{ loading ? 'Logging in...' : 'Login →' }}
        </button>

      </form>

      <p v-if="message" class="error">
        {{ message }}
      </p>

    </div>

  </div>

  <!-- Customer Dashboard -->

  <main v-else>

    <!-- Hero Section -->

    <section class="hero">

      <div>
        <span>WELCOME TO ZESTORA</span>

        <h1>Good Food.<br>Great Moments.</h1>

        <p>Discover your favourite snacks.</p>

        <a href="#products">Explore Products ↓</a>
      </div>

      <div class="hero-icon">🍿</div>

    </section>

    <!-- Messages -->

    <div v-if="message" class="notification error">
      {{ message }}
      <button @click="message = ''">✕</button>
    </div>

    <div v-if="success" class="notification success">
      {{ success }}
      <button @click="success = ''">✕</button>
    </div>

    <!-- Product Catalogue -->

    <section id="products" class="catalogue">

      <h1>Our Products</h1>

      <p>Find your favourite flavours</p>

      <input
        v-model="search"
        class="search"
        placeholder="🔍 Search products..."
      />

      <button class="refresh-btn" @click="getProducts">
        ↻ Refresh Products
      </button>

      <p v-if="!filteredProducts.length">
        No products available.
      </p>

      <div class="products">

        <div
          v-for="item in filteredProducts"
          :key="item.item_code"
          class="product"
        >

          <img
            v-if="item.image"
            :src="item.image"
            :alt="item.item_name"
            @error="item.image = null"
          />

          <div v-else class="placeholder">
            🍿
          </div>

          <div class="details">

            <span class="category">
              {{ item.item_group }}
            </span>

            <h3>{{ item.item_name }}</h3>

            <p>{{ item.item_code }}</p>

            <div class="price">
              ₹{{ item.rate }}
              <small>/ {{ item.stock_uom }}</small>
            </div>

            <button
              class="add-btn"
              :disabled="placingOrder"
              @click="addToCart(item)"
            >
              🛒 Add to Cart
            </button>

          </div>

        </div>

      </div>

    </section>

    <!-- Shopping Cart -->

    <section id="cart" class="panel">

      <h2>🛒 My Cart ({{ totalQty }})</h2>

      <p v-if="!cart.length">
        Your cart is empty.
      </p>

      <div
        v-for="(item, index) in cart"
        :key="item.item_code"
        class="cart-item"
      >

        <div class="cart-info">
          <h3>{{ item.item_name }}</h3>
          <p>₹{{ item.rate }} per unit</p>
        </div>

        <input
          type="number"
          v-model.number="item.qty"
          min="1"
          max="10000"
          :disabled="placingOrder"
        />

        <strong>
          ₹{{ (item.qty * item.rate).toFixed(2) }}
        </strong>

        <button
          class="remove-btn"
          :disabled="placingOrder"
          @click="removeItem(index)"
        >
          Remove
        </button>

      </div>

      <div v-if="cart.length" class="checkout">

        <p>Total Quantity: {{ totalQty }}</p>

        <h2>
          Total: ₹{{ totalAmount.toFixed(2) }}
        </h2>

        <p v-if="invalidCart" class="error">
          Enter a valid quantity between 1 and 10000.
        </p>

        <button
          class="order-btn"
          :disabled="placingOrder || invalidCart"
          @click="placeOrder"
        >
          {{ placingOrder
            ? 'Placing Order...'
            : 'Place Order →' }}
        </button>

        <p v-if="message" class="error">
          {{ message }}
        </p>

      </div>

    </section>

    <!-- My Orders -->

    <section id="orders" class="panel">

      <div class="section-header">

        <h2>📦 My Orders</h2>

        <button
          class="refresh-btn"
          @click="getOrders"
        >
          ↻ Refresh Status
        </button>

      </div>

      <p v-if="!orders.length">
        No orders yet.
      </p>

      <div
        v-for="order in orders"
        :key="order.name"
        class="order-card"
      >

        <div class="section-header">

          <h3>{{ order.name }}</h3>

          <span
            class="status"
            :class="statusClass(order.workflow_state)"
          >
            {{ order.workflow_state }}
          </span>

        </div>

        <p>Order Date: {{ order.order_date }}</p>

        <p>Delivery Date: {{ order.delivery_date }}</p>

        <p>Total Quantity: {{ order.total_qty }}</p>

        <h3 class="price">
          ₹{{ order.total_amount }}
        </h3>

        <p v-if="order.sales_order" class="success">
          Sales Order: {{ order.sales_order }}
        </p>

      </div>

    </section>

  </main>

  <footer>
    © Zestora Foods | Made for snack lovers
  </footer>

</template>

<style>

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: #fff8ed;
  color: #243d2e;
}

#app {
  width: 100%;
  max-width: none;
  min-height: 100vh;
  margin: 0;
  padding: 0;
  text-align: left;
}

nav {
  background: #204c35;
  color: white;
  padding: 18px 6%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 15px;
}

nav h2 {
  margin: 0;
}

.nav-links {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 20px;
}

.nav-links a {
  color: white;
  text-decoration: none;
}

.login-container {
  min-height: 80vh;
  display: grid;
  place-items: center;
  padding: 30px;
  background: linear-gradient(
    135deg, #ffdfb0, #fff8ed
  );
}

.login {
  background: white;
  padding: 40px;
  width: 100%;
  max-width: 420px;
  border-radius: 24px;
  box-shadow: 0 10px 40px #00000012;
}

.logo {
  font-size: 55px;
  text-align: center;
}

.login h1,
.login p {
  text-align: center;
}

label {
  font-size: 14px;
  font-weight: 600;
}

input {
  width: 100%;
  padding: 14px;
  margin: 8px 0 20px;
  border: 1px solid #ddd;
  border-radius: 10px;
  outline: none;
  background: white;
  color: #243d2e;
}

input:focus {
  border-color: #ea761b;
}

button {
  width: 100%;
  padding: 14px;
  background: #ea761b;
  color: white;
  border: none;
  border-radius: 10px;
  font-size: 15px;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  filter: brightness(0.9);
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.logout-btn {
  width: auto;
  padding: 10px 18px;
}

.hero {
  background: linear-gradient(
    120deg, #ffe1a8, #ffbd70
  );
  padding: 60px 8%;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.hero span {
  color: #a64c0a;
  font-weight: bold;
  letter-spacing: 2px;
}

.hero h1 {
  font-size: clamp(32px, 5vw, 56px);
  margin: 15px 0;
  color: #204c35;
}

.hero a {
  display: inline-block;
  background: #204c35;
  color: white;
  text-decoration: none;
  padding: 14px 24px;
  border-radius: 10px;
}

.hero-icon {
  font-size: clamp(60px, 15vw, 180px);
}

.catalogue {
  padding: 40px 6%;
}

.search {
  max-width: 400px;
  display: block;
}

.products {
  display: grid;
  grid-template-columns:
    repeat(auto-fill, minmax(220px, 1fr));
  gap: 25px;
  margin-top: 30px;
}

.product {
  background: white;
  border-radius: 18px;
  overflow: hidden;
  box-shadow: 0 5px 20px #0000000d;
  transition: 0.3s;
}

.product:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px #00000018;
}

.product img {
  width: 100%;
  height: 210px;
  object-fit: cover;
}

.placeholder {
  height: 210px;
  background: #ffecd1;
  display: grid;
  place-items: center;
  font-size: 80px;
}

.details {
  padding: 20px;
}

.category {
  background: #e5f3e8;
  color: #204c35;
  padding: 5px 12px;
  border-radius: 20px;
  font-size: 12px;
}

.details p {
  color: #888;
  font-size: 13px;
}

.price {
  color: #ea761b;
  font-size: 26px;
  font-weight: bold;
}

.price small {
  color: #888;
  font-size: 12px;
}

.add-btn {
  margin-top: 15px;
  background: #204c35;
}

.panel {
  margin: 30px 6%;
  padding: 30px;
  background: white;
  border-radius: 20px;
  box-shadow: 0 5px 20px #00000010;
}

.cart-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 20px;
  padding: 15px 0;
  border-bottom: 1px solid #eee;
}

.cart-info {
  flex: 1;
}

.cart-item input {
  width: 90px;
  margin: 0;
}

.remove-btn {
  width: auto;
  background: #fee2e2;
  color: #dc2626;
}

.checkout {
  text-align: right;
  margin-top: 25px;
}

.order-btn {
  max-width: 300px;
}

.section-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 15px;
}

.order-card {
  background: #fff8ed;
  border: 1px solid #f0dfc8;
  padding: 20px;
  margin-top: 20px;
  border-radius: 15px;
}

.status {
  display: inline-block;
  padding: 8px 15px;
  border-radius: 20px;
  font-size: 14px;
  font-weight: bold;
}

.pending-approval {
  background: #fef3c7;
  color: #b45309;
}

.approved {
  background: #dcfce7;
  color: #15803d;
}

.rejected {
  background: #fee2e2;
  color: #dc2626;
}

.refresh-btn {
  width: auto;
  background: #204c35;
}

.notification {
  margin: 20px 6%;
  padding: 15px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  overflow-wrap: anywhere;
}

.notification button {
  width: auto;
  padding: 5px 10px;
  background: transparent;
  color: inherit;
}

.error {
  color: #b91c1c;
  background: #fee2e2;
  padding: 12px;
  border-radius: 8px;
}

.success {
  color: #15803d;
  background: #dcfce7;
  padding: 12px;
  border-radius: 8px;
}

footer {
  background: #204c35;
  color: white;
  text-align: center;
  padding: 20px;
  margin-top: 40px;
}

@media (max-width: 600px) {
  .hero {
    padding: 30px 6%;
  }

  .panel {
    padding: 20px;
  }

  .nav-links {
    gap: 12px;
  }

  .login {
    padding: 25px;
  }
}

</style>
