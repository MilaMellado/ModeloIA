<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import * as faceapi from 'face-api.js'

const videoElement = ref(null)
const canvasElement = ref(null)
const cargandoModelos = ref(true)
const mensaje = ref('')
const usuarioAutenticado = ref(null)

// Variable para guardar y limpiar el ciclo continuo
let intervaloEscaneo = null

const cargarModelos = async () => {
  try {
    await Promise.all([
      faceapi.nets.ssdMobilenetv1.loadFromUri('/models'),
      faceapi.nets.faceLandmark68Net.loadFromUri('/models'),
      faceapi.nets.faceRecognitionNet.loadFromUri('/models')
    ])
    cargandoModelos.value = false
  } catch (error) {
    console.error("Error al cargar modelos: ", error)
    mensaje.value = "Error al inicializar la IA."
  }
}

const iniciarCamara = async () => {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ video: true })
    if (videoElement.value) {
      videoElement.value.srcObject = stream
    }
  } catch (error) {
    console.error("Error al acceder a la cámara: ", error)
    mensaje.value = "No se pudo acceder a la cámara."
  }
}

// Lógica automática de escaneo
const iniciarEscaneoContinuo = () => {
  const datosGuardados = localStorage.getItem('usuarioBiometrico')
  if (!datosGuardados) {
    mensaje.value = "No hay usuarios en el sistema. Ve a Registro."
    return
  }

  const usuario = JSON.parse(datosGuardados)
  const descriptorGuardado = new Float32Array(usuario.rostro)

  // Ajustamos el canvas al tamaño del video
  const displaySize = { width: videoElement.value.videoWidth, height: videoElement.value.videoHeight }
  faceapi.matchDimensions(canvasElement.value, displaySize)

  // Ejecuta la detección cada 800 milisegundos
  intervaloEscaneo = setInterval(async () => {
    const deteccion = await faceapi.detectSingleFace(videoElement.value)
                                   .withFaceLandmarks()
                                   .withFaceDescriptor()

    // Limpiamos el dibujo anterior del canvas
    const contexto = canvasElement.value.getContext('2d')
    contexto.clearRect(0, 0, canvasElement.value.width, canvasElement.value.height)

    if (deteccion) {
      const deteccionesRedimensionadas = faceapi.resizeResults(deteccion, displaySize)
      const distancia = faceapi.euclideanDistance(deteccion.descriptor, descriptorGuardado)
      
      // Imprimimos la distancia en consola para monitorear la precisión
      console.log("Distancia biométrica actual: ", distancia)
      
      // Límite ajustado a 0.60 para mayor flexibilidad
      if (distancia < 0.60) {
        mensaje.value = "¡Autenticación exitosa!"
        usuarioAutenticado.value = usuario.nombre
        
        // Dibuja recuadro verde
        const recuadro = new faceapi.draw.DrawBox(deteccionesRedimensionadas.detection.box, { 
          label: usuario.nombre, 
          boxColor: '#10B981' // Verde
        })
        recuadro.draw(canvasElement.value)
      } else {
        mensaje.value = "Acceso denegado. Rostro no reconocido."
        usuarioAutenticado.value = null 
        
        // Dibuja recuadro rojo
        const recuadro = new faceapi.draw.DrawBox(deteccionesRedimensionadas.detection.box, { 
          label: 'Desconocido', 
          boxColor: '#EF4444' // Rojo
        })
        recuadro.draw(canvasElement.value)
      }
    } else {
      mensaje.value = "Buscando rostro... mira a la cámara."
      usuarioAutenticado.value = null
    }
  }, 800)
}

// Inicializar al montar
onMounted(async () => {
  await cargarModelos()
  iniciarCamara()
})

// Limpiar intervalo al desmontar el componente (cambiar de página)
onUnmounted(() => {
  if (intervaloEscaneo) clearInterval(intervaloEscaneo)
})
</script>

<template>
  <div class="flex flex-col items-center justify-center min-h-screen p-6">
    <div class="bg-gray-800 p-8 rounded-xl shadow-2xl w-full max-w-2xl text-center border-t-4 border-blue-500">
      <h1 class="text-3xl font-bold mb-2 text-blue-400">Escáner Biométrico Activo</h1>
      
      <div v-if="cargandoModelos" class="text-yellow-400 mb-4 animate-pulse">
        Preparando motores de inteligencia artificial...
      </div>
      <p v-else class="text-gray-400 mb-6">El sistema está analizando continuamente</p>

      <div class="relative w-full aspect-video bg-gray-900 rounded-lg overflow-hidden border-2 border-gray-700 mx-auto mb-6 shadow-inner">
        <video 
          ref="videoElement" 
          autoplay 
          muted 
          playsinline 
          @play="iniciarEscaneoContinuo"
          class="absolute top-0 left-0 w-full h-full object-cover transform scale-x-[-1]"
        ></video>
        <canvas 
          ref="canvasElement" 
          class="absolute top-0 left-0 w-full h-full object-cover transform scale-x-[-1]"
        ></canvas>
      </div>

      <div class="flex flex-col mx-auto min-h-[120px]">
        <div class="flex items-center justify-center gap-3">
          <span v-if="!cargandoModelos" class="relative flex h-3 w-3">
            <span :class="usuarioAutenticado ? 'bg-green-500' : 'bg-red-500'" class="animate-ping absolute inline-flex h-full w-full rounded-full opacity-75"></span>
            <span :class="usuarioAutenticado ? 'bg-green-500' : 'bg-red-500'" class="relative inline-flex rounded-full h-3 w-3"></span>
          </span>
          <p :class="usuarioAutenticado ? 'text-green-400' : 'text-red-400'" class="font-bold text-lg transition-colors duration-300">
            {{ mensaje || 'Esperando cámara...' }}
          </p>
        </div>

        <div 
          class="mt-4 p-4 rounded-lg border transition-all duration-500"
          :class="usuarioAutenticado ? 'bg-gray-700 border-green-500 opacity-100' : 'opacity-0 h-0 overflow-hidden'"
        >
          <h2 class="text-xl text-white font-bold">Acceso Autorizado</h2>
          <p class="text-gray-300 mt-2">Bienvenida, <span class="text-teal-300 font-semibold">{{ usuarioAutenticado }}</span></p>
          <p class="text-sm text-gray-400 mt-2">Credenciales validadas vía reconocimiento facial</p>
        </div>
      </div>
      
      <div class="mt-4 flex gap-4 justify-center">
         <NuxtLink to="/" class="text-gray-400 hover:text-white underline text-sm">Inicio</NuxtLink>
         <NuxtLink to="/registro" class="text-gray-400 hover:text-white underline text-sm">Registro</NuxtLink>
      </div>
    </div>
  </div>
</template>