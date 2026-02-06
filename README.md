
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Happy Rose Day My Jalebi</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
html,body{
  margin:0;
  padding:0;
  height:100%;
  overflow:hidden;
  font-family:"Segoe UI",sans-serif;
  background:radial-gradient(circle at top,#2a001f,#070009);
  color:#fff;
}
canvas{display:block}

#overlay{
  position:absolute;
  inset:0;
  display:flex;
  flex-direction:column;
  justify-content:flex-end;
  align-items:center;
  padding:24px;
  pointer-events:none;
}

h1{
  font-size:2.3rem;
  margin-bottom:14px;
  color:#ff9ac2;
  text-shadow:0 0 22px #ff9ac2;
}

#textBox{
  max-width:720px;
  min-height:180px;
  font-size:1.05rem;
  line-height:1.8;
  text-align:center;
  background:rgba(0,0,0,0.45);
  padding:22px;
  border-radius:22px;
  backdrop-filter:blur(10px);
  box-shadow:0 0 40px rgba(255,154,194,0.35);
}

#finalLine{
  margin-top:14px;
  font-size:1.15rem;
  color:#ffd1e6;
  opacity:0;
  transition:opacity 2s ease;
}
</style>
</head>

<body>
<canvas id="c"></canvas>

<div id="overlay">
  <h1>Happy Rose Day, My Jalebi 😚💗</h1>
  <div id="textBox"></div>
  <div id="finalLine">— Yours, always. Rabbit</div>
</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.152.2/build/three.min.js"></script>
<script>
const canvas=document.getElementById("c");
const scene=new THREE.Scene();

const camera=new THREE.PerspectiveCamera(45,innerWidth/innerHeight,0.1,1000);
camera.position.z=9;

const renderer=new THREE.WebGLRenderer({canvas,antialias:true,alpha
