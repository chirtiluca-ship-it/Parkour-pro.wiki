<!DOCTYPE html>
<html lang="ro">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Luca Parkour 3D</title>
<style>
  body { margin:0; overflow:hidden; background:#87CEEB; }
  canvas { display:block; }
  #level { position:absolute; top:10px; left:10px; font-size:20px; color:white; font-family:Arial; }
</style>
</head>
<body>
<div id="level">Nivel: 1 (Ușor)</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r152/three.min.js"></script>
<script>
// Scene, camera, renderer
const scene = new THREE.Scene();
scene.fog = new THREE.Fog(0x87CEEB, 0, 50);

const camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
camera.position.set(0,2,5);

const renderer = new THREE.WebGLRenderer({antialias:true});
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

// Player (cub)
const playerGeometry = new THREE.BoxGeometry(1,1,1);
const playerMaterial = new THREE.MeshStandardMaterial({color:0x00ff00});
const player = new THREE.Mesh(playerGeometry, playerMaterial);
scene.add(player);
player.position.y = 0.5;

// Ground
const groundGeometry = new THREE.BoxGeometry(100,0.5,5);
const groundMaterial = new THREE.MeshStandardMaterial({color:0x654321});
const ground = new THREE.Mesh(groundGeometry, groundMaterial);
ground.position.z = 0;
ground.position.y = -0.25;
scene.add(ground);

// Obstacole
let obstacles = [];
function addObstacle(x, z){
    const geo = new THREE.BoxGeometry(1,1,1);
    const mat = new THREE.MeshStandardMaterial({color:0xff0000});
    const obs = new THREE.Mesh(geo, mat);
    obs.position.set(x,0.5,z);
    scene.add(obs);
    obstacles.push(obs);
}

// Lights
const light = new THREE.DirectionalLight(0xffffff,1);
light.position.set(5,10,5);
scene.add(light);
scene.add(new THREE.AmbientLight(0xffffff,0.5));

// Controls
let moveLeft = false, moveRight = false;
document.addEventListener('touchstart', e => {
    if(e.touches[0].clientX < window.innerWidth/2) moveLeft = true;
    else moveRight = true;
});
document.addEventListener('touchend', e => {
    moveLeft = false; moveRight = false;
});

// Jump
let velocityY = 0;
let onGround = true;
document.addEventListener('touchstart', e => {
    if(onGround){
        velocityY = 0.15;
        onGround = false;
    }
});

// Game variables
let speed = 0.05;
let level = 1;

// Add initial obstacles
for(let i=5;i<50;i+=5){
    addObstacle((Math.random()-0.5)*4, -i);
}

// Animation
function animate(){
    requestAnimationFrame(animate);

    // Player movement
    if(moveLeft) player.position.x -= 0.1;
    if(moveRight) player.position.x += 0.1;

    // Gravity
    velocityY -= 0.01;
    player.position.y += velocityY;
    if(player.position.y < 0.5){
        player.position.y = 0.5;
        velocityY = 0;
        onGround = true;
    }

    // Move obstacles towards player
    obstacles.forEach(o => {
        o.position.z += speed;
        if(o.position.z > 5){
            o.position.z = -50 + Math.random()*-20;
            o.position.x = (Math.random()-0.5)*4;
            // Increase level every 10 obstacles
            level = Math.min(4, level + 0.01);
            document.getElementById("level").innerText = "Nivel: " + Math.ceil(level) + 
                (level<=1?" (Ușor)":level<=2?" (Mediu)":level<=3?" (Greu)":" (Hardcore)");
            speed = 0.05 + (level-1)*0.02;
        }
    });

    // Collision
    obstacles.forEach(o => {
        if(Math.abs(player.position.x-o.position.x)<0.75 &&
           Math.abs(player.position.y-o.position.y)<0.75 &&
           Math.abs(player.position.z-o.position.z)<0.75){
            alert("Game Over! Nivel atins: "+Math.ceil(level));
            location.reload();
        }
    });

    camera.position.z = player.position.z + 5;
    camera.position.x = player.position.x;
    camera.lookAt(player.position);

    renderer.render(scene,camera);
}
animate();
</script>
</body>
</html>