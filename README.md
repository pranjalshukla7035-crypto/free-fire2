# free-fire2<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>3D Multiplayer Battle Royale</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; -webkit-touch-callout: none; }
  body { background: #000; overflow: hidden; font-family: -apple-system, sans-serif; color: #fff; touch-action: none; height: 100vh; }
  #canvas-container { width: 100vw; height: 100vh; position: absolute; top: 0; left: 0; }

  /* Minimap */
  #minimap-container {
    position: absolute; top: 16px; right: 16px; width: 130px; height: 130px;
    background: rgba(15, 23, 42, 0.85); border: 2px solid #38bdf8;
    border-radius: 50%; overflow: hidden; z-index: 20; box-shadow: 0 4px 12px rgba(0,0,0,0.5);
  }
  #minimap { width: 100%; height: 100%; }

  /* HUD */
  #top-hud {
    position: absolute; top: 16px; left: 16px; display: flex; flex-direction: column; gap: 6px;
    z-index: 10; pointer-events: none;
  }
  .hud-badge {
    background: rgba(15, 23, 42, 0.8); padding: 6px 12px; border-radius: 6px;
    font-size: 0.85rem; font-weight: bold; border: 1px solid rgba(255,255,255,0.15);
  }

  /* Crosshair */
  #crosshair {
    position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%);
    width: 14px; height: 14px; pointer-events: none; z-index: 5;
  }
  #crosshair::before, #crosshair::after { content: ''; position: absolute; background: rgba(255,255,255,0.8); }
  #crosshair::before { top: 6px; left: 0; width: 14px; height: 2px; }
  #crosshair::after { top: 0; left: 6px; width: 2px; height: 14px; }

  /* Bottom Controls / Status */
  #bottom-hud {
    position: absolute; bottom: 16px; left: 16px; right: 16px;
    display: flex; justify-content: space-between; align-items: flex-end;
    pointer-events: none; z-index: 10;
  }
  .hp-card { width: 160px; background: rgba(15, 23, 42, 0.8); padding: 8px; border-radius: 8px; }
  .hp-bar-bg { width: 100%; height: 12px; background: #334155; border-radius: 3px; overflow: hidden; margin-top: 4px; }
  .hp-bar-fill { width: 100%; height: 100%; background: #22c55e; transition: width 0.1s; }
  .ammo-tag { font-size: 1.3rem; color: #f59e0b; background: rgba(15, 23, 42, 0.8); padding: 8px 16px; border-radius: 8px; font-weight: bold; }

  /* Mobile Touch Joystick (Left Side) */
  #joystick-zone {
    position: absolute; bottom: 30px; left: 30px; width: 120px; height: 120px;
    background: rgba(255, 255, 255, 0.1); border: 2px dashed rgba(255,255,255,0.3);
    border-radius: 50%; z-index: 15; touch-action: none;
  }
  #joystick-knob {
    position: absolute; top: 35px; left: 35px; width: 50px; height: 50px;
    background: #38bdf8; border-radius: 50%; opacity: 0.8; pointer-events: none;
    box-shadow: 0 0 10px rgba(56, 189, 248, 0.6);
  }

  /* Fire Button (Right Side) */
  #btn-shoot {
    position: absolute; bottom: 40px; right: 35px; width: 75px; height: 75px;
    background: rgba(239, 68, 68, 0.85); border: 3px solid #fff; border-radius: 50%;
    color: #fff; font-weight: bold; font-size: 1rem; display: flex; justify-content: center;
    align-items: center; z-index: 15; box-shadow: 0 4px 15px rgba(239, 68, 68, 0.5);
    cursor: pointer;
  }
  #btn-shoot:active { transform: scale(0.92); background: #dc2626; }

  /* Room / Overlay */
  #overlay {
    position: absolute; inset: 0; background: rgba(15, 23, 42, 0.92);
    display: flex; flex-direction: column; justify-content: center; align-items: center; z-index: 30; padding: 20px;
  }
  #overlay h1 { font-size: 2rem; color: #f59e0b; margin-bottom: 8px; }
  #overlay p { color: #94a3b8; font-size: 0.9rem; text-align: center; max-width: 420px; line-height: 1.5; margin-bottom: 20px; }
  .input-room {
    padding: 10px 16px; border-radius: 8px; border: 1px solid #334155; background: #0f172a;
    color: #fff; font-size: 1rem; width: 220px; text-align: center; margin-bottom: 16px; outline: none;
  }
  .btn-join {
    background: #38bdf8; color: #0f172a; font-weight: bold; font-size: 1.1rem;
    padding: 12px 32px; border: none; border-radius: 8px; cursor: pointer;
  }
</style>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://unpkg.com/peerjs@1.5.2/dist/peerjs.min.js"></script>
</head>
<body>

<div id="crosshair"></div>

<!-- Top HUD -->
<div id="top-hud">
  <div class="hud-badge" id="playerList">PLAYERS: 1 (Online)</div>
  <div class="hud-badge" id="killsDisplay" style="color: #ef4444;">KILLS: 0</div>
  <div class="hud-badge" id="zoneDisplay" style="color: #38bdf8;">SAFE ZONE: 100%</div>
</div>

<!-- MiniMap -->
<div id="minimap-container">
  <canvas id="minimap"></canvas>
</div>

<!-- Bottom HUD -->
<div id="bottom-hud">
  <div class="hp-card">
    <div style="font-size: 0.75rem; color: #94a3b8;">HEALTH</div>
    <div class="hp-bar-bg"><div class="hp-bar-fill" id="hpFill"></div></div>
  </div>
  <div class="ammo-tag" id="ammoDisplay">30 / ∞</div>
</div>

<!-- Virtual Joystick -->
<div id="joystick-zone">
  <div id="joystick-knob"></div>
</div>

<!-- Action Fire Button -->
<div id="btn-shoot">FIRE</div>

<!-- Room Selection -->
<div id="overlay">
  <h1 id="overlayTitle">3D BATTLE MULTIPLAYER</h1>
  <p id="overlayDesc">Use the on-screen Joystick to move & touch drag on right side to aim. Features 3D character with gun, live radar minimap, multiplayer sync, and shrinking zone.</p>
  <input type="text" class="input-room" id="roomIdInput" value="freefire-room-1" placeholder="Enter Room ID">
  <button class="btn-join" onclick="joinRoom()">JOIN ROOM & PLAY</button>
</div>

<div id="canvas-container"></div>

<script>
let scene, camera, renderer;
let isPlaying = false;
let kills = 0;
let bullets = [];
let otherPlayers = {};

const MAP_LIMIT = 200;
let zoneRadius = 180;
let zoneMesh;

const myId = 'p_' + Math.floor(Math.random() * 100000);
const player = {
  pos: new THREE.Vector3((Math.random() - 0.5) * 60, 1.2, (Math.random() - 0.5) * 60),
  mesh: null,
  hp: 100,
  ammo: 30,
  reloading: false,
  yaw: 0,
  pitch: 0,
  speed: 0.35
};

let joystickActive = false;
let joystickVector = { x: 0, y: 0 };
const joystickZone = document.getElementById('joystick-zone');
const joystickKnob = document.getElementById('joystick-knob');

let touchLookId = null;
let lastTouchX = 0, lastTouchY = 0;

const minimapCanvas = document.getElementById('minimap');
const minimapCtx = minimapCanvas.getContext('2d');
minimapCanvas.width = 130;
minimapCanvas.height = 130;

function createCharacterMesh(color = 0x38bdf8) {
  const group = new THREE.Group();

  const bodyGeo = new THREE.BoxGeometry(1.2, 1.6, 0.8);
  const bodyMat = new THREE.MeshLambertMaterial({ color: color });
  const body = new THREE.Mesh(bodyGeo, bodyMat);
  body.position.y = 0.8;
  body.castShadow = true;
  group.add(body);

  const headGeo = new THREE.BoxGeometry(0.8, 0.8, 0.8);
  const headMat = new THREE.MeshLambertMaterial({ color: 0xfde047 });
  const head = new THREE.Mesh(headGeo, headMat);
  head.position.y = 2.0;
  head.castShadow = true;
  group.add(head);

  const gunGeo = new THREE.BoxGeometry(0.2, 0.3, 1.4);
  const gunMat = new THREE.MeshLambertMaterial({ color: 0x1e293b });
  const gun = new THREE.Mesh(gunGeo, gunMat);
  gun.position.set(0.8, 0.9, -0.6);
  gun.castShadow = true;
  group.add(gun);

  return group;
}

function initWorld() {
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0x87ceeb);
  scene.fog = new THREE.FogExp2(0x87ceeb, 0.012);

  camera = new THREE.PerspectiveCamera(70, window.innerWidth / window.innerHeight, 0.1, 1000);

  renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  
