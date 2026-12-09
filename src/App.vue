
<script setup>
import { ref } from 'vue'

const page = ref('Dashboard')

const menus = [
  { name: 'Dashboard', icon: '📊' },
  { name: 'Products', icon: '📦' },
  { name: 'Categories', icon: '🏷️' },
  { name: 'Orders', icon: '🛒' },
  { name: 'Customers', icon: '👥' },
  { name: 'Payments', icon: '💳' },
  { name: 'Settings', icon: '⚙️' }
]

const products = ref([
  { id: 1, name: 'Nike Shoes', category: 'Shoes', price: 75, stock: 25 },
  { id: 2, name: 'T-Shirt', category: 'Clothes', price: 20, stock: 50 },
  { id: 3, name: 'Watch', category: 'Accessories', price: 45, stock: 15 },
  { id: 4, name: 'Backpack', category: 'Bags', price: 35, stock: 30 }
])

const orders = ref([
  { id: '#ORD001', customer: 'John Smith', total: 120, status: 'Completed' },
  { id: '#ORD002', customer: 'Sarah Kim', total: 75, status: 'Pending' },
  { id: '#ORD003', customer: 'David Lee', total: 45, status: 'Processing' }
])

function addProduct() {
  const name = prompt('Product name:')
  if (!name?.trim()) return

  const price = Number(prompt('Product price:'))
  if (!Number.isFinite(price) || price < 0) return

  products.value.push({
    id: Date.now(),
    name: name.trim(),
    category: 'General',
    price,
    stock: 0
  })
}

function deleteProduct(id) {
  if (confirm('Delete this product?')) {
    products.value = products.value.filter(p => p.id !== id)
  }
}
</script>

<template>
  <div class="app">

    <!-- SIDEBAR -->
    <aside class="sidebar">
      <h2 class="logo">🛍️ ShopAdmin</h2>

      <p class="menu-title">MENU</p>

      <button
        v-for="item in menus"
        :key="item.name"
        class="menu-item"
        :class="{ active: page === item.name }"
        @click="page = item.name"
      >
        <span>{{ item.icon }}</span>
        {{ item.name }}
      </button>

      <div class="profile">
        <div class="avatar">A</div>
        <div>
          <b>Shop Admin</b>
          <small>Administrator</small>
        </div>
      </div>
    </aside>

    <!-- MAIN -->
    <main class="main">

      <header class="navbar">
        <div>
          <h2>{{ page }}</h2>
          <p>Welcome to your online shop management</p>
        </div>
        <div class="nav-user">
          <span>🔔</span>
          <div class="avatar">A</div>
        </div>
      </header>

      <section class="content">

        <!-- DASHBOARD -->
        <div v-if="page === 'Dashboard'">
          <h3 class="section-title">Sales Overview</h3>

          <div class="stats">
            <div class="card">
              <span>💰</span>
              <p>Total Revenue</p>
              <h2>$12,850</h2>
              <small>+15% this month</small>
            </div>

            <div class="card">
              <span>🛒</span>
              <p>Total Orders</p>
              <h2>2,450</h2>
              <small>+12% this month</small>
            </div>

            <div class="card">
              <span>📦</span>
              <p>Total Products</p>
              <h2>{{ products.length }}</h2>
              <small>Available products</small>
            </div>

            <div class="card">
              <span>👥</span>
              <p>Customers</p>
              <h2>1,250</h2>
              <small>+20% this month</small>
            </div>
          </div>

          <div class="panel">
            <h3>Recent Orders</h3>
            <table>
              <thead>
                <tr>
                  <th>Order ID</th>
                  <th>Customer</th>
                  <th>Total</th>
                  <th>Status</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="order in orders" :key="order.id">
                  <td>{{ order.id }}</td>
                  <td>{{ order.customer }}</td>
                  <td>${{ order.total }}</td>
                  <td><span class="status">{{ order.status }}</span></td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- PRODUCTS -->
        <div v-else-if="page === 'Products'">
          <div class="heading-row">
            <h3>Product Management</h3>
            <button class="add-btn" @click="addProduct">+ Add Product</button>
          </div>

          <div class="panel">
            <table>
              <thead>
                <tr>
                  <th>ID</th>
                  <th>Product Name</th>
                  <th>Category</th>
                  <th>Price</th>
                  <th>Stock</th>
                  <th>Action</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="p in products" :key="p.id">
                  <td>{{ p.id }}</td>
                  <td>{{ p.name }}</td>
                  <td>{{ p.category }}</td>
                  <td>${{ p.price }}</td>
                  <td>{{ p.stock }}</td>
                  <td>
                    <button class="delete-btn" @click="deleteProduct(p.id)">Delete</button>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- CATEGORIES -->
        <div v-else-if="page === 'Categories'">
          <div class="heading-row">
            <h3>Categories Management</h3>
            <button class="add-btn">+ Add Category</button>
          </div>
          <div class="stats">
            <div class="card">👟 <h3>Shoes</h3></div>
            <div class="card">👕 <h3>Clothes</h3></div>
            <div class="card">⌚ <h3>Accessories</h3></div>
            <div class="card">🎒 <h3>Bags</h3></div>
          </div>
        </div>

        <!-- ORDERS -->
        <div v-else-if="page === 'Orders'">
          <h3>Orders Management</h3>
          <div class="panel">
            <table>
              <thead>
                <tr>
                  <th>Order ID</th>
                  <th>Customer</th>
                  <th>Total</th>
                  <th>Status</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="o in orders" :key="o.id">
                  <td>{{ o.id }}</td>
                  <td>{{ o.customer }}</td>
                  <td>${{ o.total }}</td>
                  <td>{{ o.status }}</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- CUSTOMERS -->
        <div v-else-if="page === 'Customers'">
          <h3>Customers Management</h3>
          <div class="panel">
            <h2>👥 1,250 Customers</h2>
            <p>Manage your shop customers here.</p>
          </div>
        </div>

        <!-- PAYMENTS -->
        <div v-else-if="page === 'Payments'">
          <h3>Payment Management</h3>
          <div class="panel">
            <h2>💳 Payment Overview</h2>
            <p>Total Revenue: $12,850</p>
          </div>
        </div>

        <!-- SETTINGS -->
        <div v-else-if="page === 'Settings'">
          <h3>Shop Settings</h3>
          <div class="panel settings">
            <label>Shop Name</label>
            <input value="My Online Shop">
            <label>Shop Email</label>
            <input value="shop@gmail.com">
            <button class="add-btn">Save Settings</button>
          </div>
        </div>

      </section>
    </main>
  </div>
</template>
