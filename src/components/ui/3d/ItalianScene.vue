<template>
  <div ref="sceneContainer" class="fixed inset-0 z-0 pointer-events-none"></div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import * as THREE from 'three'

const sceneContainer = ref<HTMLDivElement | null>(null)
let scene: THREE.Scene
let camera: THREE.PerspectiveCamera
let renderer: THREE.WebGLRenderer
let particles: THREE.Points
let clouds: THREE.Mesh[] = []
let animationId: number

onMounted(() => {
  if (!sceneContainer.value) return

  // Scene setup
  scene = new THREE.Scene()
  scene.fog = new THREE.FogExp2(0xffefd5, 0.0008)

  // Camera
  camera = new THREE.PerspectiveCamera(
    75,
    window.innerWidth / window.innerHeight,
    0.1,
    1000
  )
  camera.position.z = 5
  camera.position.y = 2

  // Renderer
  renderer = new THREE.WebGLRenderer({
    alpha: true,
    antialias: true
  })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(window.devicePixelRatio)
  sceneContainer.value.appendChild(renderer.domElement)

  // Lighting
  const ambientLight = new THREE.AmbientLight(0xffd700, 0.6)
  scene.add(ambientLight)

  const directionalLight = new THREE.DirectionalLight(0xffa500, 0.8)
  directionalLight.position.set(5, 10, 5)
  scene.add(directionalLight)

  const pointLight = new THREE.PointLight(0xffaa00, 1, 100)
  pointLight.position.set(-10, 10, -10)
  scene.add(pointLight)

  // Particles (Warm Italian colors)
  const particleGeometry = new THREE.BufferGeometry()
  const particleCount = 3000
  const positions = new Float32Array(particleCount * 3)
  const colors = new Float32Array(particleCount * 3)

  const italianColors = [
    new THREE.Color(0xFFD700), // Gold
    new THREE.Color(0xFFA500), // Orange
    new THREE.Color(0xFF8C00), // Dark orange
    new THREE.Color(0xCE2B37), // Italian red
    new THREE.Color(0xFFFFFF), // White
  ]

  for (let i = 0; i < particleCount; i++) {
    const i3 = i * 3
    positions[i3] = (Math.random() - 0.5) * 100
    positions[i3 + 1] = (Math.random() - 0.5) * 100
    positions[i3 + 2] = (Math.random() - 0.5) * 100

    const color = italianColors[Math.floor(Math.random() * italianColors.length)]
    colors[i3] = color.r
    colors[i3 + 1] = color.g
    colors[i3 + 2] = color.b
  }

  particleGeometry.setAttribute('position', new THREE.BufferAttribute(positions, 3))
  particleGeometry.setAttribute('color', new THREE.BufferAttribute(colors, 3))

  const particleMaterial = new THREE.PointsMaterial({
    size: 0.1,
    vertexColors: true,
    transparent: true,
    opacity: 0.8,
    blending: THREE.AdditiveBlending,
  })

  particles = new THREE.Points(particleGeometry, particleMaterial)
  scene.add(particles)

  // Clouds
  const cloudGeometry = new THREE.SphereGeometry(1, 16, 16)
  const cloudMaterial = new THREE.MeshPhongMaterial({
    color: 0xffffff,
    transparent: true,
    opacity: 0.4,
    shininess: 10,
  })

  for (let i = 0; i < 15; i++) {
    const cloud = new THREE.Mesh(cloudGeometry, cloudMaterial)
    cloud.position.set(
      (Math.random() - 0.5) * 50,
      Math.random() * 20 + 5,
      (Math.random() - 0.5) * 50
    )
    cloud.scale.set(
      Math.random() * 2 + 1,
      Math.random() * 0.5 + 0.5,
      Math.random() * 2 + 1
    )
    clouds.push(cloud)
    scene.add(cloud)
  }

  // Animation
  const animate = () => {
    animationId = requestAnimationFrame(animate)

    // Rotate particles
    particles.rotation.y += 0.0005
    particles.rotation.x += 0.0002

    // Animate particles
    const positions = particles.geometry.attributes.position.array as Float32Array
    for (let i = 0; i < positions.length; i += 3) {
      positions[i + 1] += Math.sin(Date.now() * 0.001 + i) * 0.002
    }
    particles.geometry.attributes.position.needsUpdate = true

    // Animate clouds
    clouds.forEach((cloud, index) => {
      cloud.position.x += Math.sin(Date.now() * 0.0001 + index) * 0.01
      cloud.rotation.z += 0.0002
    })

    // Camera movement
    camera.position.x = Math.sin(Date.now() * 0.0001) * 2
    camera.position.y = 2 + Math.cos(Date.now() * 0.00015) * 1
    camera.lookAt(0, 0, 0)

    renderer.render(scene, camera)
  }

  animate()

  // Handle resize
  const handleResize = () => {
    camera.aspect = window.innerWidth / window.innerHeight
    camera.updateProjectionMatrix()
    renderer.setSize(window.innerWidth, window.innerHeight)
  }

  window.addEventListener('resize', handleResize)

  onUnmounted(() => {
    window.removeEventListener('resize', handleResize)
    if (animationId) {
      cancelAnimationFrame(animationId)
    }
    if (sceneContainer.value && renderer.domElement) {
      sceneContainer.value.removeChild(renderer.domElement)
    }
    renderer.dispose()
  })
})

onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
})
</script>

<style scoped>
div {
  background: linear-gradient(180deg, #87CEEB 0%, #FFE4B5 50%, #FFDAB9 100%);
}
</style>
