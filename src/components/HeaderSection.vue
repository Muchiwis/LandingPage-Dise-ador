<template>
  <header class="flex items-center justify-between px-6 py-4 bg-background/95 backdrop-blur-sm border-b border-border sticky top-0 z-50">
    <div class="flex items-center space-x-2">
      <div class="w-10 h-10 bg-primary rounded-lg flex items-center justify-center">
        <span class="text-primary-foreground font-bold text-lg">E</span>
      </div>
      <span class="text-xl font-bold text-foreground">EstampadosPro</span>
    </div>
    
    <nav class="hidden md:flex items-center space-x-8">
      <a href="#productos" class="text-muted-foreground hover:text-foreground transition-colors">Productos</a>
      <a href="#nosotros" class="text-muted-foreground hover:text-foreground transition-colors">Nosotros</a>
      <a href="#testimonios" class="text-muted-foreground hover:text-foreground transition-colors">Testimonios</a>
      <a href="#contacto" class="text-muted-foreground hover:text-foreground transition-colors">Contacto</a>
    </nav>
    
    <button class="md:hidden p-2 text-muted-foreground hover:text-foreground">
      <svg width="24" height="24" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
      </svg>
    </button>
  </header>
</template>