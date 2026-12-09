<script setup>
import { useCartStore } from '../stores/Cart'

const cart = useCartStore()
</script>

<template>
  <main class="cart-page">

    <!-- Carrito vacío -->
    <section
      v-if="cart.items.length === 0"
      class="empty-cart"
    >
      <div class="empty-cart-icon">
        🛒
      </div>

      <h1>Tu carrito está vacío</h1>

      <p>
        Agrega algunos productos para comenzar tu compra.
      </p>

      <RouterLink
        to="/"
        class="continue-shopping"
      >
        Ver productos
      </RouterLink>
    </section>


    <!-- Carrito con productos -->
    <section
      v-else
      class="cart-content"
    >

      <div class="cart-header">
        <div>
          <span class="category">
            SUMMERTECH STORE
          </span>

          <h1>Tu carrito</h1>

          <p>
            {{ cart.totalItems }}
            {{ cart.totalItems === 1 ? 'producto' : 'productos' }}
          </p>
        </div>

        <button
          class="clear-cart"
          @click="cart.clearCart()"
        >
          Vaciar carrito
        </button>
      </div>


      <div class="cart-layout">

        <!-- Lista de productos -->
        <div class="cart-products">

          <article
            v-for="product in cart.items"
            :key="product.id"
            class="cart-item"
          >

            <img
              :src="product.image"
              :alt="product.name"
              class="cart-item-image"
            />


            <div class="cart-item-info">

              <span class="category">
                {{ product.category }}
              </span>

              <h2>
                {{ product.name }}
              </h2>

              <p>
                Bs {{ product.price.toFixed(2) }} por unidad
              </p>


              <div class="cart-item-actions">

                <div class="quantity-control">

                  <button
                    @click="cart.decrease(product.id)"
                    aria-label="Disminuir cantidad"
                  >
                    −
                  </button>

                  <span>
                    {{ product.quantity }}
                  </span>

                  <button
                    @click="cart.increase(product.id)"
                    :disabled="product.quantity >= product.stock"
                    aria-label="Aumentar cantidad"
                  >
                    +
                  </button>

                </div>


                <button
                  class="remove-item"
                  @click="cart.removeProduct(product.id)"
                >
                  Eliminar
                </button>

              </div>

            </div>


            <strong class="cart-item-total">
              Bs
              {{ (product.price * product.quantity).toFixed(2) }}
            </strong>

          </article>

        </div>


        <!-- Resumen -->
        <aside class="cart-summary">

          <h2>Resumen de compra</h2>


          <div class="summary-row">
            <span>Productos</span>

            <span>
              {{ cart.totalItems }}
            </span>
          </div>


          <div class="summary-row">
            <span>Subtotal</span>

            <strong>
              Bs {{ cart.totalPrice.toFixed(2) }}
            </strong>
          </div>


          <div class="summary-divider"></div>


          <div class="summary-total">
            <span>Total</span>

            <strong>
              Bs {{ cart.totalPrice.toFixed(2) }}
            </strong>
          </div>


          <RouterLink
            to="/checkout"
            class="checkout-button"
            >
            Continuar con la compra
          </RouterLink>


          <RouterLink
            to="/"
            class="continue-shopping-link"
          >
            ← Seguir comprando
          </RouterLink>

        </aside>

      </div>

    </section>

  </main>
</template>