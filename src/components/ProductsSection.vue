<template>
  <section id="productos" class="py-20 px-6 bg-background">
    <div class="max-w-7xl mx-auto">
      <div class="text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-bold text-foreground mb-6">Productos Destacados</h2>
        <p class="text-xl text-muted-foreground max-w-2xl mx-auto">
          Descubre nuestra selección de camisetas y polos con los diseños más populares y de alta calidad.
        </p>
      </div>
      
      <div class="flex flex-wrap justify-center gap-8">
        <div 
          v-for="product in products" 
          :key="product.id"
          class="bg-card rounded-xl shadow-lg overflow-hidden hover:shadow-xl transition-all duration-300 transform hover:-translate-y-2 max-w-sm"
        >
          <div class="aspect-square overflow-hidden">
            <img 
              :src="product.image" 
              :alt="product.name"
              class="w-full h-full object-cover hover:scale-110 transition-transform duration-500"
            />
          </div>
          <div class="p-6">
            <h3 class="text-xl font-semibold text-card-foreground mb-2">{{ product.name }}</h3>
            <p class="text-muted-foreground mb-4">{{ product.description }}</p>
            <div class="flex items-center justify-between">
              <span class="text-2xl font-bold text-primary">${{ product.price }}</span>
              <button class="px-4 py-2 bg-primary text-primary-foreground rounded-lg hover:bg-primary/90 transition-colors">
                Ver Más
              </button>
            </div>
          </div>
        </div>
      </div>
      
      <div class="text-center mt-12">
        <button class="px-8 py-4 bg-primary text-primary-foreground font-semibold rounded-lg hover:bg-primary/90 transition-colors">
          Ver Todo el Catálogo
        </button>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const products = [
  {
    id: 1,
    name: "Camiseta Vintage Rock",
    description: "Diseño retro con estampado de alta calidad",
    price: 25,
    image: "https://images.pexels.com/photos/8532616/pexels-photo-8532616.jpeg?auto=compress&cs=tinysrgb&w=500"
  },
  {
    id: 2,
    name: "Polo Corporate",
    description: "Elegante polo para eventos corporativos",
    price: 35,
    image: "https://images.pexels.com/photos/8532609/pexels-photo-8532609.jpeg?auto=compress&cs=tinysrgb&w=500"
  },
  {
    id: 3,
    name: "Camiseta Gráfica",
    description: "Diseños creativos y modernos",
    price: 28,
    image: "https://images.pexels.com/photos/8532613/pexels-photo-8532613.jpeg?auto=compress&cs=tinysrgb&w=500"
  },
  {
    id: 4,
    name: "Polo Deportivo",
    description: "Perfecto para actividades deportivas",
    price: 32,
    image: "https://images.pexels.com/photos/8532612/pexels-photo-8532612.jpeg?auto=compress&cs=tinysrgb&w=500"
  },
  {
    id: 5,
    name: "Camiseta Minimalista",
    description: "Diseño elegante y sencillo",
    price: 22,
    image: "https://images.pexels.com/photos/8532617/pexels-photo-8532617.jpeg?auto=compress&cs=tinysrgb&w=500"
  },
  {
    id: 6,
    name: "Polo Premium",
    description: "Calidad superior para ocasiones especiales",
    price: 45,
    image: "https://images.pexels.com/photos/8532618/pexels-photo-8532618.jpeg?auto=compress&cs=tinysrgb&w=500"
  }
]
</script>