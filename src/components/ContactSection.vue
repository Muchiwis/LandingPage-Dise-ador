<template>
  <section id="contacto" class="py-20 px-6 bg-muted">
    <div class="max-w-6xl mx-auto">
      <div class="text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-bold text-foreground mb-6">Contáctanos</h2>
        <p class="text-xl text-muted-foreground max-w-2xl mx-auto">
          ¿Listo para crear algo increíble? Envíanos tu idea y te ayudaremos a hacerla realidad.
        </p>
      </div>
      
      <div class="flex flex-col lg:flex-row gap-12">
        <!-- Formulario de contacto -->
        <div class="lg:w-1/2">
          <div class="bg-card rounded-xl shadow-lg p-8">
            <form @submit.prevent="submitForm" class="space-y-6">
              <div>
                <label class="block text-sm font-medium text-card-foreground mb-2">Nombre Completo</label>
                <input 
                  v-model="form.name"
                  type="text" 
                  required
                  class="w-full px-4 py-3 border border-border rounded-lg focus:ring-2 focus:ring-primary focus:border-primary outline-none transition-colors bg-input"
                  placeholder="Tu nombre completo"
                />
              </div>
              
              <div>
                <label class="block text-sm font-medium text-card-foreground mb-2">Email</label>
                <input 
                  v-model="form.email"
                  type="email" 
                  required
                  class="w-full px-4 py-3 border border-border rounded-lg focus:ring-2 focus:ring-primary focus:border-primary outline-none transition-colors bg-input"
                  placeholder="tu@email.com"
                />
              </div>
              
              <div>
                <label class="block text-sm font-medium text-card-foreground mb-2">Teléfono</label>
                <input 
                  v-model="form.phone"
                  type="tel" 
                  class="w-full px-4 py-3 border border-border rounded-lg focus:ring-2 focus:ring-primary focus:border-primary outline-none transition-colors bg-input"
                  placeholder="+1 (555) 123-4567"
                />
              </div>
              
              <div>
                <label class="block text-sm font-medium text-card-foreground mb-2">Tipo de Producto</label>
                <select 
                  v-model="form.product"
                  class="w-full px-4 py-3 border border-border rounded-lg focus:ring-2 focus:ring-primary focus:border-primary outline-none transition-colors bg-input"
                >
                  <option value="">Selecciona una opción</option>
                  <option value="camisetas">Camisetas</option>
                  <option value="polos">Polos</option>
                  <option value="ambos">Ambos</option>
                  <option value="otro">Otro</option>
                </select>
              </div>
              
              <div>
                <label class="block text-sm font-medium text-card-foreground mb-2">Mensaje</label>
                <textarea 
                  v-model="form.message"
                  required
                  rows="4"
                  class="w-full px-4 py-3 border border-border rounded-lg focus:ring-2 focus:ring-primary focus:border-primary outline-none transition-colors resize-none bg-input"
                  placeholder="Cuéntanos sobre tu proyecto..."
                ></textarea>
              </div>
              
              <button 
                type="submit"
                class="w-full px-8 py-4 bg-primary text-primary-foreground font-semibold rounded-lg hover:bg-primary/90 transition-colors"
              >
                Enviar Mensaje
              </button>
            </form>
          </div>
        </div>
        
        <!-- Información de contacto -->
        <div class="lg:w-1/2">
          <div class="space-y-8">
            <div class="bg-card rounded-xl shadow-lg p-8">
              <h3 class="text-2xl font-semibold text-card-foreground mb-6">Información de Contacto</h3>
              
              <div class="space-y-4">
                <div class="flex items-center">
                  <div class="w-12 h-12 bg-primary rounded-lg flex items-center justify-center mr-4">
                    <svg class="w-6 h-6 text-primary-foreground" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                    </svg>
                  </div>
                  <div>
                    <p class="text-card-foreground font-medium">Teléfono</p>
                    <p class="text-muted-foreground">+1 (555) 123-4567</p>
                  </div>
                </div>
                
                <div class="flex items-center">
                  <div class="w-12 h-12 bg-accent rounded-lg flex items-center justify-center mr-4">
                    <svg class="w-6 h-6 text-accent-foreground" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                    </svg>
                  </div>
                  <div>
                    <p class="text-card-foreground font-medium">Email</p>
                    <p class="text-muted-foreground">info@estampados.com</p>
                  </div>
                </div>
                
                <div class="flex items-center">
                  <div class="w-12 h-12 bg-chart-3 rounded-lg flex items-center justify-center mr-4">
                    <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                    </svg>
                  </div>
                  <div>
                    <p class="text-card-foreground font-medium">Dirección</p>
                    <p class="text-muted-foreground">123 Calle Principal, Ciudad</p>
                  </div>
                </div>
              </div>
            </div>
            
            <!-- Botón de WhatsApp -->
            <div class="bg-green-500 rounded-xl shadow-lg p-8 text-center">
              <h3 class="text-2xl font-semibold text-white mb-4">¡Chatea con Nosotros!</h3>
              <p class="text-green-100 mb-6">Respuesta inmediata por WhatsApp</p>
              <a 
                href="https://wa.me/1234567890?text=Hola,%20me%20interesa%20conocer%20más%20sobre%20sus%20servicios%20de%20estampados"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center px-8 py-4 bg-white text-green-500 font-semibold rounded-lg hover:bg-green-50 transition-colors"
              >
                <svg class="w-6 h-6 mr-2" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.569-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.890-5.335 11.893-11.893A11.821 11.821 0 0020.885 3.488"/>
                </svg>
                Abrir WhatsApp
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { reactive } from 'vue'

const form = reactive({
  name: '',
  email: '',
  phone: '',
  product: '',
  message: ''
})

const submitForm = () => {
  // Aquí iría la lógica para enviar el formulario
  console.log('Formulario enviado:', form)
  alert('¡Gracias por tu mensaje! Te contactaremos pronto.')
  
  // Resetear formulario
  Object.keys(form).forEach(key => {
    form[key as keyof typeof form] = ''
  })
}
</script>