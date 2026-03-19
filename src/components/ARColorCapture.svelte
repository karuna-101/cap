<script>
  import { onMount } from 'svelte';

  let color = '#ff0000'; // default color
  let showAR = false; // control AR scene visibility
  let scene;
  let marker;
  let canvas;
  let ctx;

  onMount(() => {
    // Initialize canvas for color capture
    canvas = document.createElement('canvas');
    ctx = canvas.getContext('2d');
  });

  function startScan() {
    showAR = true;
    // Wait for A-Frame scene to load after showing
    setTimeout(() => {
      const sceneEl = document.querySelector('a-scene');
      if (sceneEl) {
        sceneEl.addEventListener('loaded', () => {
          marker = document.querySelector('a-marker');
          if (marker) {
            marker.addEventListener('markerFound', () => {
              captureColorFromMarker();
            });
          }
        });
      }
    }, 100);
  }

  function stopScan() {
    showAR = false;
  }

  function captureColorFromMarker() {
    // Get the video element from AR.js
    const video = document.querySelector('video');
    if (!video) return;

    // Set canvas size to video size
    canvas.width = video.videoWidth;
    canvas.height = video.videoHeight;

    // Draw video frame to canvas
    ctx.drawImage(video, 0, 0);

    // Assume marker is at center for simplicity, get color from center
    const centerX = canvas.width / 2;
    const centerY = canvas.height / 2;
    const imageData = ctx.getImageData(centerX, centerY, 1, 1);
    const [r, g, b] = imageData.data;
    color = `rgb(${r}, ${g}, ${b})`;

    // Update all 3D objects' colors
    const objects = document.querySelectorAll('a-box, a-sphere, a-cylinder, a-obj-model');
    objects.forEach(obj => {
      const currentMaterial = obj.getAttribute('material');
      obj.setAttribute('material', `src: /line-art.png; color: ${color}`);
    });
  }
</script>

<svelte:head>
  <script src="https://aframe.io/releases/1.7.1/aframe.min.js"></script>
  <script src="https://raw.githack.com/AR-js-org/AR.js/master/aframe/build/aframe-ar.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/aframe-extras@7.6.1/dist/aframe-extras.min.js"></script>
</svelte:head>

<div class="ui-overlay">
  <header class="header">
    <h1>🎨 AR Color Capture</h1>
    <p>Scan the Hiro marker to capture colors and see them on 3D objects!</p>
  </header>
  {#if !showAR}
    <button on:click={startScan} class="scan-btn">Start Scan</button>
  {:else}
    <button on:click={stopScan} class="stop-btn">Stop Scan</button>
    <div class="color-display">
      <span class="color-label">Captured Color:</span>
      <div class="color-box" style="background-color: {color};"></div>
      <span class="color-value">{color}</span>
    </div>
  {/if}
  <div class="instructions">
    <h2>How to Use:</h2>
    <ul>
      <li>Allow camera access</li>
      <li>Point camera at Hiro marker</li>
      <li>Watch colors change in real-time!</li>
    </ul>
  </div>
</div>

{#if showAR}
  <a-scene embedded arjs="sourceType: webcam; debugUIEnabled: false;">
    <a-marker preset="hiro">
      <a-box id="colorBox" position="-0.5 0.5 0" material="color: {color}" scale="0.3 0.3 0.3"></a-box>
      <a-sphere position="0 0.5 0" material="color: {color}" radius="0.2"></a-sphere>
      <a-cylinder position="0.5 0.5 0" material="color: {color}" radius="0.2" height="0.4"></a-cylinder>
      <!-- Custom object with line art texture -->
      <a-obj-model src="/object.obj" position="0 1 0" scale="0.1 0.1 0.1" material="src: /line-art.png; color: {color}"></a-obj-model>
    </a-marker>
    <a-entity camera></a-entity>
  </a-scene>
{/if}

<style>
  :global(body) {
    margin: 0;
    padding: 0;
    overflow: hidden;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  }

  a-scene {
    width: 100vw;
    height: 100vh;
    display: block;
  }

  .ui-overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
    z-index: 10;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 20px;
    box-sizing: border-box;
  }

  .header {
    background: rgba(0, 0, 0, 0.7);
    backdrop-filter: blur(10px);
    border-radius: 15px;
    padding: 20px;
    text-align: center;
    color: white;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
    border: 1px solid rgba(255, 255, 255, 0.1);
  }

  .header h1 {
    margin: 0 0 10px 0;
    font-size: 2rem;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
  }

  .header p {
    margin: 0;
    font-size: 1rem;
    opacity: 0.9;
  }

  .color-display {
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(255, 255, 255, 0.9);
    backdrop-filter: blur(10px);
    border-radius: 25px;
    padding: 15px 25px;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
    border: 1px solid rgba(255, 255, 255, 0.3);
    pointer-events: auto;
  }

  .color-label {
    font-weight: bold;
    margin-right: 10px;
    color: #333;
  }

  .color-box {
    width: 30px;
    height: 30px;
    border-radius: 50%;
    border: 2px solid #fff;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
    margin: 0 10px;
  }

  .color-value {
    font-family: monospace;
    font-weight: bold;
    color: #333;
  }

  .scan-btn, .stop-btn {
    background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
    color: white;
    border: none;
    padding: 15px 30px;
    font-size: 18px;
    border-radius: 25px;
    cursor: pointer;
    transition: all 0.3s ease;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
    margin: 10px;
  }

  .scan-btn:hover, .stop-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
  }

  .stop-btn {
    background: linear-gradient(45deg, #ff4757, #ff3838);
  }

  .instructions {
    background: rgba(0, 0, 0, 0.7);
    backdrop-filter: blur(10px);
    border-radius: 15px;
    padding: 20px;
    color: white;
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
    border: 1px solid rgba(255, 255, 255, 0.1);
    max-width: 300px;
  }

  .instructions h2 {
    margin: 0 0 10px 0;
    font-size: 1.2rem;
    text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
  }

  .instructions ul {
    margin: 0;
    padding-left: 20px;
  }

  .instructions li {
    margin-bottom: 5px;
    opacity: 0.9;
  }

  @media (max-width: 768px) {
    .header h1 {
      font-size: 1.5rem;
    }

    .header p {
      font-size: 0.9rem;
    }

    .color-display {
      padding: 10px 20px;
      font-size: 0.9rem;
    }

    .instructions {
      padding: 15px;
      font-size: 0.9rem;
    }
  }

  /* AR-themed animations */
  @keyframes glow {
    0%, 100% { box-shadow: 0 0 20px rgba(255, 255, 255, 0.5); }
    50% { box-shadow: 0 0 30px rgba(255, 255, 255, 0.8); }
  }

  .color-box {
    animation: glow 2s ease-in-out infinite;
  }
</style>