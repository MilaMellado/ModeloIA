<script setup>
import { ref, onMounted } from 'vue'
import * as faceapi from 'face-api.js'

const videoElement = ref(null)
const cargandoModelos = ref(true)
const nombre = ref('')
const mensaje = ref('')

// 1. Cargar los modelos neuronales
const cargarModelos = async () => {
  try {
    // Apuntamos a la carpeta public/models/
    await Promise.all([
      faceapi.nets.ssdMobilenetv1.loadFromUri('/models'),
      faceapi.nets.faceLandmark68Net.loadFromUri('/models'),
      faceapi.nets.faceRecognitionNet.loadFromUri('/models')
    ])
    cargandoModelos.value = false
  } catch (error) {
    console.error("Error al cargar los modelos: ", error)
    mensaje.value = "Error al inicializar la Inteligencia Artificial."
  }
}

// 2. Iniciar la webcam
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

// 3. Capturar y analizar el rostro
const registrarRostro = async () => {
  if (!nombre.value) {
    mensaje.value = "Por favor, ingresa un nombre primero."
    return
  }

  mensaje.value = "Analizando rostro... no te muevas."
  
  // Detecta un rostro, obtiene sus puntos clave y extrae el "descriptor"
  const deteccion = await faceapi.detectSingleFace(videoElement.value)
                                 .withFaceLandmarks()
                                 .withFaceDescriptor()

  if (!deteccion) {
    mensaje.value = "No se detectó ningún rostro. Asegúrate de estar de frente y bien iluminado."
    return
  }

  // El descriptor es un Float32Array de 128 valores que representa el rostro de forma única.
  // Lo convertimos a un Array normal para poder guardarlo fácilmente como JSON.
  const descriptorArray = Array.from(deteccion.descriptor)
  
  // Simulamos una base de datos guardando la información en el LocalStorage
  const usuario = {
    nombre: nombre.value,
    rostro: descriptorArray
  }
  
  localStorage.setItem('usuarioBiometrico', JSON.stringify(usuario))
  mensaje.value = `¡Registro exitoso para ${nombre.value}! 🎉 Ya puedes iniciar sesión.`
  nombre.value = ''
}

// Inicializamos todo al montar el componente en el cliente
onMounted(async () => {
  await cargarModelos()
  iniciarCamara()
})
</script>

<template>
  <div class="flex flex-col items-center justify-center min-h-screen p-6">
    <div class="bg-gray-800 p-8 rounded-xl shadow-2xl w-full max-w-2xl text-center">
      <h1 class="text-3xl font-bold mb-2 text-teal-400">Nuevo Registro Facial</h1>
      
      <div v-if="cargandoModelos" class="text-yellow-400 mb-4 animate-pulse">
        Cargando motores de IA (esto puede tomar unos segundos)...
      </div>
      <p v-else class="text-green-400 mb-4">Sistema listo. Mira a la cámara.</p>

      <div class="relative w-full aspect-video bg-gray-900 rounded-lg overflow-hidden border-2 border-gray-700 mx-auto mb-6">
        <video 
          ref="videoElement" 
          autoplay 
          muted 
          playsinline 
          class="w-full h-full object-cover transform scale-x-[-1]"
        ></video>
      </div>

      <div class="flex flex-col gap-4 max-w-md mx-auto">
        <input 
          v-model="nombre" 
          type="text" 
          placeholder="Ingresa tu nombre completo" 
          class="w-full px-4 py-2 rounded-lg bg-gray-700 text-white border border-gray-600 focus:outline-none focus:border-teal-400"
        />
        
        <button 
          @click="registrarRostro" 
          :disabled="cargandoModelos"
          class="w-full bg-teal-500 hover:bg-teal-400 text-gray-900 font-bold py-3 px-4 rounded-lg transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
        >
          Capturar y Registrar
        </button>
        
        <p v-if="mensaje" class="text-sm mt-2 text-gray-300 font-medium">{{ mensaje }}</p>
      </div>
    </div>
  </div>
</template>