```vue
<script setup>
import { computed, ref } from 'vue'
import { useRouter } from 'vue-router'
import { useCartStore } from '../stores/Cart'

const router = useRouter()
const cart = useCartStore()


// =========================================================
// ENTREGA
// =========================================================

const deliveryMethod = ref('local')

const receiverName = ref('')
const receiverPhone = ref('')
const receiverCity = ref('')


// =========================================================
// PAGO
// =========================================================

const paymentMethod = ref('transferencia')


// =========================================================
// DATOS DEL CLIENTE
// =========================================================

const customerName = ref('')
const customerPhone = ref('')


// =========================================================
// VALIDACIÓN
// =========================================================

const shippingDataValid = computed(() => {

  if (deliveryMethod.value === 'local') {
    return true
  }

  return (
    receiverName.value.trim() !== '' &&
    receiverPhone.value.trim() !== '' &&
    receiverCity.value.trim() !== ''
  )
})


// =========================================================
// TOTAL
// =========================================================

const total = computed(() => {
  return cart.totalPrice
})


// =========================================================
// CONFIRMAR PEDIDO
// =========================================================

function confirmOrder() {

  if (cart.items.length === 0) {
    router.push('/carrito')
    return
  }

  if (!shippingDataValid.value) {
    alert('Completa los datos de envío.')
    return
  }

  console.log('PEDIDO')

  console.log({
    customer: {
      name: customerName.value,
      phone: customerPhone.value
    },

    delivery: {
      method: deliveryMethod.value,

      receiver:
        deliveryMethod.value === 'city'
          ? receiverName.value
          : null,

      phone:
        deliveryMethod.value === 'city'
          ? receiverPhone.value
          : null,

      city:
        deliveryMethod.value === 'city'
          ? receiverCity.value
          : null
    },

    payment: paymentMethod.value,

    products: cart.items,

    total: total.value
  })

  alert('Pedido preparado correctamente.')

  // Más adelante aquí enviaremos el pedido
  // al backend Python / FastAPI.
}
</script>


<template>

  <main class="checkout">

    <!-- =================================================
         HEADER
    ================================================== -->

    <section class="checkout-header">

      <span class="eyebrow">
        SUMMERTECH
      </span>

      <h1>
        Finalizar pedido
      </h1>

      <p>
        Completa tus datos para preparar tu pedido.
      </p>

    </section>


    <section class="checkout-layout">


      <!-- =================================================
           FORMULARIO
      ================================================== -->

      <div class="checkout-form">


        <!-- DATOS DEL CLIENTE -->

        <section class="checkout-section">

          <h2>
            Tus datos
          </h2>

          <p class="section-description">
            Necesitamos estos datos para comunicarnos contigo
            respecto a tu pedido.
          </p>


          <div class="form-grid">

            <div class="form-group">

              <label>
                Nombre
              </label>

              <input
                v-model="customerName"
                type="text"
                placeholder="Tu nombre"
              />

            </div>


            <div class="form-group">

              <label>
                Celular
              </label>

              <input
                v-model="customerPhone"
                type="tel"
                placeholder="Ej. 7XXXXXXX"
              />

            </div>

          </div>

        </section>


        <!-- =================================================
             ENTREGA
        ================================================== -->

        <section class="checkout-section">

          <h2>
            ¿Cómo recibirás tu pedido?
          </h2>

          <div class="delivery-options">


            <!-- ENTREGA LOCAL -->

            <button
              type="button"
              class="delivery-option"
              :class="{
                selected: deliveryMethod === 'local'
              }"
              @click="deliveryMethod = 'local'"
            >

              <span class="delivery-icon">
                📍
              </span>

              <span>

                <strong>
                  Entrega local
                </strong>

                <small>
                  Coordinaremos contigo la entrega.
                </small>

              </span>

            </button>


            <!-- ENVÍO -->

            <button
              type="button"
              class="delivery-option"
              :class="{
                selected: deliveryMethod === 'city'
              }"
              @click="deliveryMethod = 'city'"
            >

              <span class="delivery-icon">
                🚚
              </span>

              <span>

                <strong>
                  Envío a otra ciudad
                </strong>

                <small>
                  El envío se paga por separado.
                </small>

              </span>

            </button>

          </div>


          <!-- =================================================
               INFORMACIÓN ENVÍO
          ================================================== -->

          <div
            v-if="deliveryMethod === 'city'"
            class="shipping-box"
          >

            <div class="shipping-title">

              <span>
                🚚
              </span>

              <div>

                <strong>
                  Datos para el envío
                </strong>

                <small>
                  Esta información se utilizará para identificar
                  el paquete.
                </small>

              </div>

            </div>


            <div class="shipping-notice">

              <strong>
                📦 Importante sobre el envío
              </strong>

              <p>
                Realizamos el envío mediante la empresa de
                transporte acordada. El costo del envío
                <strong>no está incluido en este pedido</strong>
                y deberá ser pagado por el destinatario
                al momento de recoger el paquete.
              </p>

            </div>


            <div class="form-group">

              <label>
                ¿Quién recogerá el paquete?
              </label>

              <input
                v-model="receiverName"
                type="text"
                placeholder="Nombre completo"
              />

            </div>


            <div class="form-grid">

              <div class="form-group">

                <label>
                  Celular
                </label>

                <input
                  v-model="receiverPhone"
                  type="tel"
                  placeholder="Número de celular"
                />

              </div>


              <div class="form-group">

                <label>
                  Ciudad
                </label>

                <input
                  v-model="receiverCity"
                  type="text"
                  placeholder="Ej. La Paz"
                />

              </div>

            </div>

          </div>

        </section>


        <!-- =================================================
             PAGO
        ================================================== -->

        <section class="checkout-section">

          <h2>
            Método de pago
          </h2>

          <div class="payment-options">

            <label
              class="payment-option"
              :class="{
                selected:
                  paymentMethod === 'transferencia'
              }"
            >

              <input
                v-model="paymentMethod"
                type="radio"
                value="transferencia"
              />

              <span>
                💳
              </span>

              <div>

                <strong>
                  Transferencia bancaria
                </strong>

                <small>
                  Te proporcionaremos los datos
                  para realizar el pago.
                </small>

              </div>

            </label>


            <label
              class="payment-option"
              :class="{
                selected:
                  paymentMethod === 'qr'
              }"
            >

              <input
                v-model="paymentMethod"
                type="radio"
                value="qr"
              />

              <span>
                📱
              </span>

              <div>

                <strong>
                  Pago mediante QR
                </strong>

                <small>
                  Te mostraremos el QR después
                  de confirmar el pedido.
                </small>

              </div>

            </label>

          </div>

        </section>

      </div>


      <!-- =================================================
           RESUMEN
      ================================================== -->

      <aside class="order-summary">

        <h2>
          Resumen del pedido
        </h2>


        <div class="summary-products">

          <div
            v-for="item in cart.items"
            :key="item.id"
            class="summary-product"
          >

            <img
              :src="item.image"
              :alt="item.name"
            />

            <div>

              <strong>
                {{ item.name }}
              </strong>

              <small>
                {{ item.quantity }} ×
                Bs {{ item.price.toFixed(2) }}
              </small>

            </div>

            <span>
              Bs
              {{
                (item.price * item.quantity).toFixed(2)
              }}
            </span>

          </div>

        </div>


        <div class="summary-divider"></div>


        <div class="summary-line">

          <span>
            Productos
          </span>

          <strong>
            Bs {{ total.toFixed(2) }}
          </strong>

        </div>


        <div class="summary-line">

          <span>
            Envío
          </span>

          <strong
            v-if="deliveryMethod === 'city'"
            class="shipping-paid"
          >
            Por pagar
          </strong>

          <strong v-else>
            A coordinar
          </strong>

        </div>


        <div class="summary-divider"></div>


        <div class="summary-total">

          <span>
            Total
          </span>

          <strong>
            Bs {{ total.toFixed(2) }}
          </strong>

        </div>


        <p class="summary-note">

          El total corresponde únicamente
          a los productos seleccionados.

          <span v-if="deliveryMethod === 'city'">
            El costo de transporte se paga
            directamente al recoger el paquete.
          </span>

        </p>


        <button
          class="confirm-order"
          :disabled="!shippingDataValid"
          @click="confirmOrder"
        >
          Confirmar pedido
        </button>


        <button
          class="back-cart"
          @click="router.push('/carrito')"
        >
          ← Volver al carrito
        </button>

      </aside>

    </section>

  </main>

</template>
```
