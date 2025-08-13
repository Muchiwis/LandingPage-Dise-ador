<template>
  <section id="nosotros" class="py-20 px-6 bg-muted">
    <div class="max-w-6xl mx-auto">
      <div class="flex flex-col lg:flex-row items-center gap-12">
        <div class="lg:w-1/2">
          <img 
            src="https://images.pexels.com/photos/7679720/pexels-photo-7679720.jpeg?auto=compress&cs=tinysrgb&w=600" 
            alt="Equipo trabajando"
            class="rounded-xl shadow-xl w-full"
          />
        </div>
        
        <div class="lg:w-1/2">
          <h2 class="text-4xl md:text-5xl font-bold text-foreground mb-6">Quiénes Somos</h2>
          <p class="text-xl text-muted-foreground mb-6">
            Somos una empresa especializada en estampados de alta calidad con más de 10 años de experiencia en el mercado.
          </p>
          <p class="text-muted-foreground mb-8">
            Nos dedicamos a transformar ideas en realidad a través de diseños únicos y personalizados. 
            Utilizamos tecnología de vanguardia y materiales de primera calidad para garantizar que cada 
            producto supere las expectativas de nuestros clientes.
          </p>
          
          <div class="flex flex-col sm:flex-row gap-8 mb-8">
            <div class="text-center sm:text-left">
              <div class="w-16 h-16 bg-primary rounded-lg flex items-center justify-center mx-auto sm:mx-0 mb-4">
                <svg class="w-8 h-8 text-primary-foreground" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>
                </svg>
              </div>
              <h3 class="text-lg font-semibold text-foreground mb-2">Calidad Garantizada</h3>
              <p class="text-sm text-muted-foreground">Materiales premium y procesos certificados</p>
            </div>
            
            <div class="text-center sm:text-left">
              <div class="w-16 h-16 bg-accent rounded-lg flex items-center justify-center mx-auto sm:mx-0 mb-4">
                <svg class="w-8 h-8 text-accent-foreground" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>
                </svg>
              </div>
              <h3 class="text-lg font-semibold text-foreground mb-2">Entrega Rápida</h3>
              <p class="text-sm text-muted-foreground">Procesamos y entregamos en tiempo récord</p>
            </div>
          </div>
          
          <button class="px-8 py-4 bg-primary text-primary-foreground font-semibold rounded-lg hover:bg-primary/90 transition-colors">
            Conoce Más
          </button>
        </div>
      </div>
    </div>
  </section>
</template>