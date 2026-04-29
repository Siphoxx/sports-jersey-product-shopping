<script setup>
// Import Vue functions - ref creates reactive variables, computed creates calculated values
import { ref, computed } from "vue";

// Import images - these become variables containing file paths
import cityBlueImage from "@/assets/images/red-pexels-anderson-martinsz-17991180.jpg";
import cityGoldImage from "@/assets/images/blue-pexels-adarsh-mp-28752279.jpg";

// ============ PROPS ============
// Props are data passed FROM parent component (App.vue) TO this child component
// 'premium' comes from App.vue's :premium="premium"
const props = defineProps({
  premium: {
    type: Boolean,     // Must be true/false
    required: true,    // Parent MUST provide this value
  },
});

// ============ EMITS ============
// Emits send events FROM this child component TO parent (App.vue)
// 'add-to-cart' will be caught by @add-to-cart in App.vue
const emit = defineEmits(["add-to-cart"]);

// ============ DATA ============
// ref() creates reactive variables - Vue watches these for changes
const product = ref("Style");        // Product name
const brand = ref("Street Sports");  // Brand name

// Which variant (red or blue) is currently selected (0 = first item in array)
const selectedVariant = ref(0);

// Product details - will be displayed as a bullet list
const details = ref(["50% cotton", "30% wool", "20% polyester"]);

// ============ VARIANTS ============
// Array of product variants (different colors/options)
const variants = ref([
  { 
    id: 2234,           // Unique identifier
    color: "red",       // CSS color name (for the circle)
    image: cityGoldImage,  // Image file for this variant
    quantity: 50        // How many in stock
  },
  { 
    id: 2235, 
    color: "blue", 
    image: cityBlueImage, 
    quantity: 10 
  },
]);

// ============ COMPUTED PROPERTIES ============
// computed() caches values and only recalculates when dependencies change

// Combines brand and product into one string (e.g., "Street Sports Style")
const title = computed(() => {
  return brand.value + " " + product.value;
});

// Gets the image of the currently selected variant
const image = computed(() => {
  return variants.value[selectedVariant.value].image;
});

// Checks if the selected variant is in stock (quantity > 0)
const inStock = computed(() => {
  return variants.value[selectedVariant.value].quantity > 0;
});

// Calculates shipping cost based on premium status from parent
const shipping = computed(() => {
  if (props.premium) {
    return "Free";      // Premium members get free shipping
  } else {
    return 2.99;        // Non-premium pay $2.99
  }
});

// ============ METHODS ============

// When called, emits 'add-to-cart' event with the product ID to parent component
const addToCart = () => {
  emit("add-to-cart", variants.value[selectedVariant.value].id);
};

// Changes which variant is selected when user hovers over a color circle
// 'index' is the position in the variants array (0 for red, 1 for blue)
const updateVariant = (index) => {
  selectedVariant.value = index;
};
</script>

<template>
  <!-- Main product display container -->
  <div class="product-display">
    <div class="product-container">
      
      <!-- LEFT SIDE: Product Image -->
      <div class="product-image">
        <!-- :src binds to the computed 'image' property (changes when variant changes) -->
        <img :src="image" alt="Product image" />
      </div>
      
      <!-- RIGHT SIDE: Product Information -->
      <div class="product-info">
        
        <!-- Display product title (brand + name) -->
        <h1>{{ title }}</h1>
        
        <!-- Conditional stock message - changes based on inStock value -->
        <p v-if="inStock">Enjoy The City</p>   <!-- Shows if inStock = true -->
        <p v-else>Love The City</p>            <!-- Shows if inStock = false -->
        
        <!-- Display shipping cost (Free or $2.99) -->
        <p>Shipping: {{ shipping }}</p>
        
        <!-- Bullet list of product details -->
        <ul>
          <!-- v-for loops through details array, creating an <li> for each -->
          <!-- :key helps Vue track which items changed for efficient updates -->
          <li v-for="(detail, index) in details" :key="index">{{ detail }}</li>
        </ul>
        
        <!-- Color selection circles - hover changes the displayed image -->
        <div
          v-for="(variant, index) in variants"
          :key="variant.id"
          @mouseover="updateVariant(index)"    
          class="color-circle"
          :style="{ backgroundColor: variant.color }"  
        ></div>
        
        <!-- Add to Cart button -->
        <button
          class="button"
          :class="{ disabledButton: !inStock }"  
          :disabled="!inStock"                    
          @click="addToCart"                     
        >
          Add to cart
        </button>
        
      </div>
    </div>
  </div>
</template>