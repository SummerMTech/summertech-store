<script setup>
import { computed, ref } from 'vue'

import ProductCard from '../components/ProductCard.vue'
import ProductModal from '../components/ProductModal.vue'

import { products } from '../data/products'


const search = ref('')
const selectedCategory = ref('Todos')


// Producto seleccionado
const selectedProduct = ref(null)


// Abrir producto
function openProduct(product) {
  selectedProduct.value = product
}


// Cerrar producto
function closeProduct() {
  selectedProduct.value = null
}


// Solo gadgets
const gadgets = computed(() => {
  return products.filter(
    product => product.type === 'gadget'
  )
})


// Categorías de gadgets
const categories = computed(() => [
  'Todos',
  ...new Set(
    gadgets.value.map(product => product.category)
  )
])


// Gadgets filtrados
const filteredGadgets = computed(() => {

  const query = search.value
    .toLowerCase()
    .trim()

  return gadgets.value.filter(product => {

    const categoryMatch =
      selectedCategory.value === 'Todos' ||
      product.category === selectedCategory.value

    const searchMatch =
      product.name
        .toLowerCase()
        .includes(query) ||

      product.description
        .toLowerCase()
        .includes(query)

    return categoryMatch && searchMatch
  })
})
</script>


<template>

  <main class="store">

    <!-- =========================
         HEADER
    ========================== -->

    <section class="store-header">

      <div class="store-title">

        <span class="eyebrow">
          SUMMERTECH GADGETS
        </span>

        <h1>
          Tecnología que no sabías que necesitabas.
        </h1>

        <p>
          Gadgets, accesorios y cosas curiosas para
          tu escritorio, tu hogar y tu día a día.
        </p>

      </div>


      <div class="search-box">

        <span>⌕</span>

        <input
          v-model="search"
          type="search"
          placeholder="Buscar gadgets..."
        />

      </div>

    </section>


    <!-- =========================
         CATÁLOGO
    ========================== -->

    <section class="catalog">


      <!-- CATEGORÍAS -->

      <aside class="filters">

        <h3>
          Categorías
        </h3>


        <button
          v-for="category in categories"
          :key="category"

          @click="selectedCategory = category"

          :class="{
            active: selectedCategory === category
          }"
        >
          {{ category }}
        </button>

      </aside>


      <!-- PRODUCTOS -->

      <section class="products-section">


        <!-- CABECERA -->

        <div class="products-header">

          <div>

            <strong>
              {{ filteredGadgets.length }}
            </strong>

            gadgets

          </div>


          <span v-if="search">

            Resultados para
            "{{ search }}"

          </span>

        </div>


        <!-- GRID -->

        <div
          v-if="filteredGadgets.length"
          class="product-grid"
        >

          <ProductCard
            v-for="product in filteredGadgets"

            :key="product.id"

            :product="product"

            @select="openProduct"
          />

        </div>


        <!-- SIN RESULTADOS -->

        <div
          v-else
          class="no-results"
        >

          <div class="no-results-icon">
            🔍
          </div>

          <h3>
            No encontramos ese gadget
          </h3>

          <p>
            Prueba con otra búsqueda o categoría.
          </p>

        </div>

      </section>

    </section>

  </main>


  <!-- =========================
       MODAL
  ========================== -->

  <ProductModal
    v-if="selectedProduct"

    :product="selectedProduct"

    @close="closeProduct"
  />

</template>