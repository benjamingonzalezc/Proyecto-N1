<template>
  <div>
    <Hijo mensaje="Hola desde el padre" />
    <Hijo2 mensaje="Hola soy el hijo2" />
    <Hijo3 mensaje="Hola Hermanos soy el hijo 3" />

    <HijoBoton @saludo="mostrarSaludo" />
    <p v-if="mensaje">{{ mensaje }}</p>
 
    <Contacto />
   
  </div>
</template>

<script>
import Hijo from './Hijo.vue'
import Hijo2 from './Hijo2.vue'
import Hijo3 from './Hijo3.vue'
import HijoBoton from './HijoBoton.vue'
import Contacto from './Contacto.vue'

export default {
  components: {
    Hijo,
    Hijo2,
    Hijo3,
    HijoBoton,
    Contacto
  },
  
    
  data() {
    return { 
      mensaje: '' 
    }
  },
  
  methods: {
    mostrarSaludo() {
      this.mensaje = 'Hola desde el hijo';
    }
  }
}
</script>