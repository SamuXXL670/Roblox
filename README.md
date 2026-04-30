<script>
let scene = new THREE.Scene();
scene.background = new THREE.Color(0x87CEEB);

let camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);

let renderer = new THREE.WebGLRenderer();
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Player
let player = new THREE.Mesh(
  new THREE.BoxGeometry(1,1,1),
  new THREE.MeshBasicMaterial({ color: 0x00ff00 })
);
scene.add(player);

// Pavimento
let floor = new THREE.Mesh(
  new THREE.BoxGeometry(50,1,50),
  new THREE.MeshBasicMaterial({ color: 0x555555 })
);
floor.position.y = -1;
scene.add(floor);

// Ostacoli
let blocks = [];

function createBlock(x,y,z) {
  let block = new THREE.Mesh(
    new THREE.BoxGeometry(2,0.5,2),
    new THREE.MeshBasicMaterial({ color: 0xff0000 })
  );
  block.position.set(x,y,z);
  scene.add(block);
  blocks.push(block);
}

createBlock(0,0,-5);
createBlock(2,1,-8);
createBlock(-2,2,-12);
createBlock(0,3,-16);

// Controlli
let keys = {};
document.addEventListener("keydown", e => keys[e.key.toLowerCase()] = true);
document.addEventListener("keyup", e => keys[e.key.toLowerCase()] = false);

// Fisica
let velocityY = 0;
let gravity = -0.01;
let canJump = true;

function resetGame() {
  player.position.set(0,0,0);
  velocityY = 0;
}

// Collisione semplice
function isColliding(a, b) {
  return (
    Math.abs(a.position.x - b.position.x) < 1 &&
    Math.abs(a.position.y - b.position.y) < 1 &&
    Math.abs(a.position.z - b.position.z) < 1
  );
}

function animate() {
  requestAnimationFrame(animate);

  // Movimento
  if (keys["w"]) player.position.z -= 0.1;
  if (keys["s"]) player.position.z += 0.1;
  if (keys["a"]) player.position.x -= 0.1;
  if (keys["d"]) player.position.x += 0.1;

  // Salto
  if (keys[" "] && canJump) {
    velocityY = 0.2;
    canJump = false;
  }

  velocityY += gravity;
  player.position.y += velocityY;

  // Pavimento
  if (player.position.y < 0) {
    player.position.y = 0;
    velocityY = 0;
    canJump = true;
  }

  // Collisione con blocchi
  for (let b of blocks) {
    if (isColliding(player, b)) {
      resetGame();
      alert("💀 Hai perso!");
      break;
    }
  }

  // Camera follow
  camera.position.x = player.position.x;
  camera.position.y = player.position.y + 3;
  camera.position.z = player.position.z + 5;
  camera.lookAt(player.position);

  renderer.render(scene, camera);
}

animate();
</script>
