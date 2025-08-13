<template>
  <section id="testimonios" class="py-20 px-6 bg-background">
    <div class="max-w-6xl mx-auto">
      <div class="text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-bold text-foreground mb-6">Lo que Dicen Nuestros Clientes</h2>
        <p class="text-xl text-muted-foreground max-w-2xl mx-auto">
          La satisfacción de nuestros clientes es nuestra mejor carta de presentación.
        </p>
      </div>
      
      <div class="flex flex-wrap justify-center gap-8">
        <div 
          v-for="testimonial in testimonials" 
          :key="testimonial.id"
          class="bg-card rounded-xl shadow-lg p-8 max-w-sm hover:shadow-xl transition-all duration-300"
        >
          <div class="flex items-center mb-6">
            <img 
              :src="testimonial.avatar" 
              :alt="testimonial.name"
              class="w-12 h-12 rounded-full mr-4 object-cover"
            />
            <div>
              <h4 class="font-semibold text-card-foreground">{{ testimonial.name }}</h4>
              <p class="text-sm text-muted-foreground">{{ testimonial.position }}</p>
            </div>
          </div>
          
          <div class="flex mb-4">
            <svg 
              v-for="i in 5" 
              :key="i"
              class="w-5 h-5"
              :class="i <= testimonial.rating ? 'text-yellow-400' : 'text-gray-300'"
              fill="currentColor" 
              viewBox="0 0 20 20"
            >
              <path d="M9.049 2.927c.3-.921 1.603-.921 1.902 0l1.07 3.292a1 1 0 00.95.69h3.462c.969 0 1.371 1.24.588 1.81l-2.8 2.034a1 1 0 00-.364 1.118l1.07 3.292c.3.921-.755 1.688-1.54 1.118l-2.8-2.034a1 1 0 00-1.175 0l-2.8 2.034c-.784.57-1.838-.197-1.539-1.118l1.07-3.292a1 1 0 00-.364-1.118L2.98 8.72c-.783-.57-.38-1.81.588-1.81h3.461a1 1 0 00.951-.69l1.07-3.292z"/>
            </svg>
          </div>
          
          <p class="text-muted-foreground italic">{{ testimonial.comment }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const testimonials = [
  {
    id: 1,
    name: "María González",
    position: "Gerente de Marketing",
    rating: 5,
    comment: "Excelente calidad y servicio. Los estampados quedaron perfectos y la entrega fue súper rápida.",
    avatar: "https://images.pexels.com/photos/774909/pexels-photo-774909.jpeg?auto=compress&cs=tinysrgb&w=150"
  },
  {
    id: 2,
    name: "Carlos Ruiz",
    position: "Dueño de Tienda",
    rating: 5,
    comment: "Trabajamos con ellos hace 2 años. Siempre cumplen con los plazos y la calidad es excepcional.",
    avatar: "https://images.pexels.com/photos/1239291/pexels-photo-1239291.jpeg?auto=compress&cs=tinysrgb&w=150"
  },
  {
    id: 3,
    name: "Ana Martínez",
    position: "Organizadora de Eventos",
    rating: 5,
    comment: "Perfectos para nuestros eventos corporativos. El equipo es muy profesional y creativo.",
    avatar: "https://images.pexels.com/photos/415829/pexels-photo-415829.jpeg?auto=compress&cs=tinysrgb&w=150"
  }
]
</script>