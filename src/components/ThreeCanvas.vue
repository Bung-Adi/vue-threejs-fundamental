<script setup>
import { ref, shallowRef, onMounted, onUnmounted } from 'vue';
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls';
import * as THREE from 'three';

const canvasContainer = ref(null);

// Use shallowRef for Three.js objects to save performance
const state = shallowRef({
  scene: null,
  camera: null,
  renderer: null,
  cube: null,
  animationId: null
});

const initExperience = () => {
  // 1. THE SCENE
  const scene = new THREE.Scene();
  scene.background = new THREE.Color('#0b0e14');

  // 2. THE CAMERA (Field of View, Aspect Ratio, Near, Far)
  const camera = new THREE.PerspectiveCamera(
    75, 
    window.innerWidth / window.innerHeight, 
    0.1, 
    1000
  );
  camera.position.z = 5;

  // 3. THE RENDERER
  const renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  
  // Attach the canvas to our Vue template ref
  canvasContainer.value.appendChild(renderer.domElement);

  // 4. THE ACTOR (A simple "Planet")
  const geometry = new THREE.SphereGeometry(1, 32, 32);
  const material = new THREE.MeshStandardMaterial({ 
    color: '#42b883', // Vue Green!
    roughness: 0.3,
    metalness: 0.6
  });
  const planet = new THREE.Mesh(geometry, material);
  scene.add(planet);

  // 5. LIGHTING (Required for StandardMaterial)
  const light = new THREE.DirectionalLight(0xffffff, 2);
  light.position.set(2, 2, 5);
  scene.add(light);
  scene.add(new THREE.AmbientLight(0xffffff, 0.5));

  state.value = { scene, camera, renderer, planet };

  // 6. CONTROLS
  const controls = new OrbitControls(camera, renderer.domElement);
  controls.enableDamping = true; // Makes the movement feel "smooth" and heavy
};

const animate = () => {
  const { scene, camera, renderer, planet } = state.value;
  
  if (planet) {
    planet.rotation.y += 0.005;
    planet.rotation.x += 0.002;
  }
  
  renderer.render(scene, camera);
  state.value.animationId = requestAnimationFrame(animate);

  // Required for enableDamping to work
  controls.update();
};

// Handle Window Resize
const handleResize = () => {
  const { camera, renderer } = state.value;
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
};

onMounted(() => {
  initExperience();
  animate();
  window.addEventListener('resize', handleResize);
});

onUnmounted(() => {
  window.removeEventListener('resize', handleResize);
  cancelAnimationFrame(state.value.animationId);
  state.value.renderer.dispose();
});
</script>

<template>
  <div ref="canvasContainer" class="three-container">
    <div class="ui-overlay">
      <h1>Vue + Three.js</h1>
      <p>Fundamentals: Scene, Camera, Mesh, Light</p>
    </div>
  </div>
</template>

<style scoped>
.three-container {
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}
.ui-overlay {
  position: absolute;
  top: 20px;
  left: 20px;
  color: white;
  pointer-events: none; /* Allows clicking "through" text to the 3D scene */
  font-family: sans-serif;
}
</style>