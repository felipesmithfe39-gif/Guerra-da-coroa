# Guerra-da-coroa<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>Guerra da Coroa — Protótipo</title>
<style>
  *{box-sizing:border-box} html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#101820;font-family:system-ui,Arial;color:#fff;touch-action:none}
  #game{position:fixed;inset:0} canvas{display:block}
  #hud{position:fixed;inset:0;pointer-events:none}
  .panel{background:rgba(10,18,24,.72);border:1px solid rgba(255,255,255,.18);border-radius:12px;padding:10px 13px;backdrop-filter:blur(5px)}
  #brand{position:absolute;top:12px;left:12px;font-weight:900;letter-spacing:.08em;font-size:14px}
  #mission{position:absolute;top:58px;left:12px;max-width:260px;font-size:13px}
  #stats{position:absolute;top:12px;right:12px;text-align:right;font-size:12px}
  #health{height:7px;width:130px;background:#542d2d;border-radius:8px;margin-top:5px;overflow:hidden}
  #healthFill{height:100%;width:100%;background:#c84d45}
  #hint{position:absolute;bottom:16px;left:50%;transform:translateX(-50%);font-size:11px;white-space:nowrap;color:#e6e6e6}
  #controls{position:absolute;inset:0;pointer-events:none}
  #stick{position:absolute;left:22px;bottom:34px;width:116px;height:116px;border-radius:50%;background:rgba(255,255,255,.12);border:2px solid rgba(255,255,255,.25);pointer-events:auto}
  #nub{position:absolute;width:48px;height:48px;border-radius:50%;background:rgba(230,230,230,.72);left:32px;top:32px}
  #attack{position:absolute;right:25px;bottom:45px;width:78px;height:78px;border-radius:50%;border:2px solid #e6c16a;background:rgba(132,75,31,.82);color:#fff;font-weight:800;pointer-events:auto}
  #interact{position:absolute;right:38px;bottom:137px;width:62px;height:42px;border-radius:12px;border:1px solid #b9d5a2;background:rgba(46,95,54,.85);color:#fff;font-weight:700;pointer-events:auto}
  #upgrade{position:absolute;right:116px;bottom:58px;width:78px;height:48px;border-radius:12px;border:1px solid #e6c16a;background:rgba(65,75,91,.9);color:#fff;font-weight:800;pointer-events:auto;font-size:11px}
  #allyInfo{position:absolute;left:12px;bottom:145px;max-width:190px;font-size:11px}
  #toast{position:absolute;left:50%;top:43%;transform:translate(-50%,-50%);font-size:20px;font-weight:800;text-shadow:0 2px 8px #000;opacity:0;transition:opacity .25s;text-align:center}
  #start{position:fixed;inset:0;background:linear-gradient(#101820dd,#101820ee);display:flex;align-items:center;justify-content:center;padding:24px;text-align:center}
  #start .card{max-width:420px}
  #start h1{font-size:30px;margin:0 0 8px;color:#e6c16a}
  #start p{line-height:1.45;color:#d6dce0}
  #start button{border:0;border-radius:12px;padding:14px 24px;background:#a66b32;color:white;font-size:16px;font-weight:800}
</style>
</head>
<body>
<div id="game"></div>
<div id="hud">
  <div id="brand" class="panel">⚔ GUERRA DA COROA</div>
  <div id="mission" class="panel">MISSÃO 01 · O CAMINHO DO REINO<br><span style="color:#d9c28a">Fale com o Rei Aldric e proteja o acampamento.</span></div>
  <div id="stats" class="panel">GUERREIRO · NÍVEL <span id="level">1</span><br><span id="coins">MOEDAS 0</span><div id="health"><div id="healthFill"></div></div><span id="hpText">VIDA 100/100</span></div>
  <div id="allyInfo" class="panel">👑 REI ALDRIC · Aliados: 3<br>Fale com o rei para receber uma missão.</div>
  <div id="hint" class="panel">Aproxime-se do rei e toque em AÇÃO para conversar</div>
  <div id="toast"></div>
</div>
<div id="controls">
  <div id="stick"><div id="nub"></div></div>
  <button id="interact">AÇÃO</button>\n  <button id="upgrade">MELHORAR</button>
  <button id="attack">ATACAR</button>
</div>
<div id="start"><div class="card">
  <h1>GUERRA DA COROA</h1>
  <p>Um reino caiu. Um guerreiro se ergue.<br>Explore a clareira, encontre o estandarte e prepare-se para recuperar a Coroa.</p>
  <p><small>Protótipo inicial 3D · câmera em terceira pessoa · controles para toque</small></p>
  <button id="play">INICIAR JORNADA</button>
</div></div>
<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js';

const root=document.querySelector('#game');
const scene=new THREE.Scene();
scene.background=new THREE.Color(0x9bb5c0);
scene.fog=new THREE.Fog(0x9bb5c0,24,75);
const camera=new THREE.PerspectiveCamera(62,innerWidth/innerHeight,.1,150);
const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setPixelRatio(Math.min(devicePixelRatio,1.7));
renderer.setSize(innerWidth,innerHeight);
renderer.shadowMap.enabled=true; renderer.shadowMap.type=THREE.PCFSoftShadowMap;
root.appendChild(renderer.domElement);
scene.add(new THREE.HemisphereLight(0xdcecff,0x46513b,2.0));
const sun=new THREE.DirectionalLight(0xffe1b0,2.5); sun.position.set(-12,22,10); sun.castShadow=true; sun.shadow.mapSize.set(1024,1024); scene.add(sun);

const mat=(color,roughness=.9)=>new THREE.MeshStandardMaterial({color,roughness});
const ground=new THREE.Mesh(new THREE.PlaneGeometry(180,180),mat(0x536b42)); ground.rotation.x=-Math.PI/2; ground.receiveShadow=true; scene.add(ground);
// subtle terrain patches
for(let i=0;i<65;i++){const r=1+Math.random()*4;const p=new THREE.Mesh(new THREE.CircleGeometry(r,12),mat(i%2?0x5d7548:0x4c633e));p.rotation.x=-Math.PI/2;p.position.set((Math.random()-.5)*100,.012,(Math.random()-.5)*100);scene.add(p)}
// distant hills
for(let i=0;i<18;i++){const h=8+Math.random()*13;const hill=new THREE.Mesh(new THREE.ConeGeometry(9+Math.random()*7,h,7),mat(0x526a59));hill.position.set((Math.random()-.5)*105,h/2-1,-48-Math.random()*30);scene.add(hill)}
// trees
function tree(x,z,s=1){const g=new THREE.Group();const trunk=new THREE.Mesh(new THREE.CylinderGeometry(.22*s,.34*s,2.4*s,7),mat(0x59412b));trunk.position.y=1.2*s;trunk.castShadow=true;g.add(trunk);for(let j=0;j<3;j++){const crown=new THREE.Mesh(new THREE.ConeGeometry((1.35-j*.18)*s,2.6*s,7),mat(j===1?0x31533a:0x3d6742));crown.position.y=(2.6+j*.85)*s;crown.castShadow=true;g.add(crown)}g.position.set(x,0,z);scene.add(g)}
for(let i=0;i<45;i++){let x=(Math.random()-.5)*76,z=(Math.random()-.5)*76;if(Math.hypot(x,z)>10)tree(x,z,.7+Math.random()*.8)}
// path
const path=new THREE.Mesh(new THREE.PlaneGeometry(5,55),mat(0x887b5e));path.rotation.x=-Math.PI/2;path.position.set(0,.025,-13);scene.add(path);
// player group
const player=new THREE.Group();scene.add(player);
const armor=mat(0x59636a,.55), dark=mat(0x28343a), skin=mat(0xc28e69), gold=mat(0xc49a42,.45);
function box(parent,w,h,d,m,x,y,z){const o=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),m);o.position.set(x,y,z);o.castShadow=true;parent.add(o);return o}
const torso=box(player,.85,1.05,.48,armor,0,1.55,0);
box(player,.9,.18,.52,gold,0,1.98,0);
const head=new THREE.Mesh(new THREE.SphereGeometry(.28,16,12),skin);head.position.y=2.32;head.castShadow=true;player.add(head);
const helmet=new THREE.Mesh(new THREE.SphereGeometry(.31,16,10,0,Math.PI*2,0,Math.PI/2),dark);helmet.position.y=2.43;helmet.castShadow=true;player.add(helmet);
const legs=[];
for(const x of [-.23,.23]){const leg=box(player,.28,.8,.34,dark,x,.48,0);legs.push(leg)}
for(const x of [-.55,.55]){box(player,.28,.82,.3,armor,x,1.55,0)}
// sword in right hand
const sword=new THREE.Group();sword.position.set(.72,1.45,.05);player.add(sword);
const blade=box(sword,.12,1.05,.08,mat(0xcbd4d7,.25),0,.65,0);box(sword,.5,.12,.14,gold,0,.12,0);box(sword,.16,.32,.16,dark,0,-.08,0);
player.position.set(0,0,7);
// objective banner
const objective=new THREE.Group();objective.position.set(0,0,-23);scene.add(objective);
const pole=new THREE.Mesh(new THREE.CylinderGeometry(.07,.09,4.2,8),mat(0x5a4027));pole.position.y=2.1;objective.add(pole);
const flag=new THREE.Mesh(new THREE.PlaneGeometry(1.8,1.1),new THREE.MeshStandardMaterial({color:0xb68a35,side:THREE.DoubleSide}));flag.position.set(.9,3.35,0);objective.add(flag);
const ring=new THREE.Mesh(new THREE.TorusGeometry(1.35,.09,8,40),new THREE.MeshBasicMaterial({color:0xffd45a}));ring.rotation.x=Math.PI/2;ring.position.y=.12;objective.add(ring);
// rocks
for(let i=0;i<18;i++){const rock=new THREE.Mesh(new THREE.DodecahedronGeometry(.4+Math.random()*.7,0),mat(0x68716a));rock.position.set((Math.random()-.5)*32,.35,(Math.random()-.5)*38);rock.castShadow=true;scene.add(rock)}
let joy={x:0,y:0},moving=false,missionDone=false,attacking=false,attackTime=0;
let playerHP=100, coins=0, level=1, armorLevel=0, enemiesDefeated=0, lastEnemyHit=0, gameOver=false;
const enemyList=[];
function makeEnemy(x,z){
  const g=new THREE.Group(); g.position.set(x,0,z); scene.add(g);
  const red=mat(0x783b35), iron=mat(0x3d454b,.55), enemySkin=mat(0x986c50);
  box(g,.78,1,.45,red,0,1.5,0); box(g,.88,.16,.5,iron,0,1.98,0);
  const h=new THREE.Mesh(new THREE.SphereGeometry(.26,12,10),enemySkin);h.position.y=2.25;g.add(h);
  const helm=new THREE.Mesh(new THREE.SphereGeometry(.29,12,8,0,Math.PI*2,0,Math.PI/2),iron);helm.position.y=2.36;g.add(helm);
  box(g,.25,.75,.3,iron,-.48,1.48,0);box(g,.25,.75,.3,iron,.48,1.48,0);
  const blade=box(g,.1,.9,.08,mat(0xb9c3c5),.7,1.35,0);g.userData={hp:3,alive:true,blade};
  const bar=new THREE.Group();const bg=new THREE.Mesh(new THREE.PlaneGeometry(1,.1),mat(0x351b1b));bg.position.y=2.8;bar.add(bg);g.add(bar);g.userData.bar=bar;
  enemyList.push(g);return g;
}

makeEnemy(-5,-9);makeEnemy(5,-15);makeEnemy(-3,-20);
// Rei Aldric e guardas aliados no acampamento inicial.
const allies=[];
function makeFriendly(x,z,kind='guard'){
 const g=new THREE.Group();g.position.set(x,0,z);scene.add(g);
 const cloth=mat(kind==='king'?0x6b2934:0x355a72), steel=mat(0x66747c,.5), face=mat(0xc28e69), trim=mat(0xd4ad55,.45);
 box(g,.78,1.02,.45,cloth,0,1.5,0);
 box(g,.86,.15,.5,trim,0,1.98,0);
 const head=new THREE.Mesh(new THREE.SphereGeometry(.25,14,10),face);head.position.y=2.22;g.add(head);
 box(g,.25,.78,.3,steel,-.48,1.48,0);box(g,.25,.78,.3,steel,.48,1.48,0);
 for(const lx of [-.22,.22])box(g,.26,.78,.32,steel,lx,.43,0);
 if(kind==='king'){
   const crown=new THREE.Mesh(new THREE.CylinderGeometry(.2,.27,.2,6),trim);crown.position.y=2.52;g.add(crown);
   for(let i=0;i<5;i++){const spike=new THREE.Mesh(new THREE.ConeGeometry(.055,.22,5),trim);const a=i*Math.PI*2/5;spike.position.set(Math.cos(a)*.18,2.7,Math.sin(a)*.18);g.add(spike)}
   const cape=box(g,.68,.95,.12,mat(0x4b2029),0,1.48,-.29);
   g.userData={kind:'king',name:'Rei Aldric'};
 }else{
   const helm=new THREE.Mesh(new THREE.SphereGeometry(.29,12,8,0,Math.PI*2,0,Math.PI/2),steel);helm.position.y=2.34;g.add(helm);
   const spear=box(g,.07,1.7,.07,mat(0x76502b),.72,1.55,0);g.userData={kind:'guard',name:'Guarda aliado'};
 }
 allies.push(g);return g;
}
const king=makeFriendly(-3,5,'king');
const guard1=makeFriendly(-5,3),guard2=makeFriendly(-1,3),guard3=makeFriendly(2,5);

const stick=document.querySelector('#stick'),nub=document.querySelector('#nub');
function setJoy(e){const r=stick.getBoundingClientRect(),cx=r.left+r.width/2,cy=r.top+r.height/2;let dx=e.clientX-cx,dy=e.clientY-cy;const max=37,len=Math.hypot(dx,dy)||1;if(len>max){dx=dx/len*max;dy=dy/len*max}joy.x=dx/max;joy.y=dy/max;nub.style.left=(34+dx)+'px';nub.style.top=(34+dy)+'px'}
stick.addEventListener('pointerdown',e=>{moving=true;stick.setPointerCapture(e.pointerId);setJoy(e)});
stick.addEventListener('pointermove',e=>{if(moving)setJoy(e)});
function release(){moving=false;joy={x:0,y:0};nub.style.left='32px';nub.style.top='32px'}
stick.addEventListener('pointerup',release);stick.addEventListener('pointercancel',release);
function updateHud(){
 document.querySelector('#healthFill').style.width=playerHP+'%';
 document.querySelector('#hpText').textContent='VIDA '+playerHP+'/100';
 document.querySelector('#coins').textContent='MOEDAS '+coins;
 document.querySelector('#level').textContent=level;
}
function damagePlayer(n){playerHP=Math.max(0,playerHP-n);updateHud();if(playerHP===0){gameOver=true;toast('VOCÊ FOI DERROTADO!');setTimeout(()=>{playerHP=100;gameOver=false;player.position.set(0,0,7);updateHud();toast('Você voltou ao acampamento.');},2200)}}
document.querySelector('#attack').addEventListener('pointerdown',()=>{
 if(gameOver)return;
 attacking=true;attackTime=performance.now();sword.rotation.z=-1.5;
 const now=performance.now();
 if(now-lastEnemyHit>420){
   let target=null,dist=3.1;
   for(const e of enemyList){if(!e.userData.alive)continue;const d=player.position.distanceTo(e.position);if(d<dist){dist=d;target=e}}
   if(target){
     lastEnemyHit=now;target.userData.hp--;target.userData.bar.scale.x=Math.max(.05,target.userData.hp/3);
     toast('ACERTOU O INIMIGO!');
     if(target.userData.hp<=0){target.userData.alive=false;scene.remove(target);coins+=5;enemiesDefeated++;updateHud();toast('+5 MOEDAS · INIMIGO DERROTADO');}
   }else toast('Aproxime-se de um inimigo!');
 }
});
document.querySelector('#attack').addEventListener('pointerup',()=>{attacking=false});
function toast(t){const el=document.querySelector('#toast');el.textContent=t;el.style.opacity=1;clearTimeout(window.toastTimer);window.toastTimer=setTimeout(()=>el.style.opacity=0,1400)}
document.querySelector('#interact').addEventListener('click',()=>{
 if(player.position.distanceTo(king.position)<4.2){talkToKing();return;}
 if(player.position.distanceTo(objective.position)<4){
   if(enemiesDefeated<3){toast('Derrote os 3 soldados inimigos primeiro!');return;}
   missionDone=true;document.querySelector('#mission').innerHTML='MISSÃO CONCLUÍDA ✓<br><span style="color:#d9c28a">O estandarte foi recuperado. O caminho para o castelo está aberto!</span>';toast('ESTANDARTE RECUPERADO!');
 }else toast('Aproxime-se do rei ou do estandarte.');
});

let kingQuestStarted=false, kingQuestComplete=false;
function talkToKing(){
 const d=player.position.distanceTo(king.position);
 if(d>4.2){toast('Aproxime-se do Rei Aldric no acampamento.');return}
 if(!kingQuestStarted){kingQuestStarted=true;document.querySelector('#mission').innerHTML='MISSÃO DO REI · DEFESA DO ACAMPAMENTO<br><span style="color:#d9c28a">Derrote os soldados inimigos para proteger o reino.</span>';toast('REI ALDRIC: Guerreiro, proteja nosso reino!');}
 else if(enemiesDefeated>=3&&!kingQuestComplete){kingQuestComplete=true;coins+=15;updateHud();document.querySelector('#mission').innerHTML='MISSÃO DO REI CONCLUÍDA ✓<br><span style="color:#d9c28a">O rei agradece. Você recebeu 15 moedas!</span>';toast('RECOMPENSA DO REI: +15 MOEDAS');}
 else if(kingQuestComplete){toast('REI ALDRIC: Você é a esperança do reino!');}
 else toast('REI ALDRIC: Derrote os soldados que ameaçam o acampamento.');
}
document.querySelector('#interact').addEventListener('contextmenu',e=>e.preventDefault());
document.querySelector('#interact').addEventListener('dblclick',talkToKing);
document.querySelector('#upgrade').addEventListener('click',()=>{
 if(coins<10){toast('Você precisa de 10 moedas para melhorar a armadura.');return;}
 if(armorLevel>=3){toast('Sua armadura já está no nível máximo!');return;}
 coins-=10;armorLevel++;playerHP=Math.min(100,playerHP+25);level++;torso.material=mat([0x59636a,0x8a7045,0x637b88,0xb28b43][armorLevel],.5);
 updateHud();toast('ARMADURA MELHORADA · NÍVEL '+armorLevel);
});
document.querySelector('#play').addEventListener('click',()=>document.querySelector('#start').style.display='none');
const clock=new THREE.Clock();
function animate(){requestAnimationFrame(animate);const dt=Math.min(clock.getDelta(),.04);
  const forward=-joy.y, side=joy.x;const speed=5.2;
  if(!gameOver && Math.abs(forward)+Math.abs(side)>.08){const angle=Math.atan2(side,forward);player.rotation.y=angle;player.position.x+=Math.sin(angle)*speed*dt;player.position.z-=Math.cos(angle)*speed*dt;legs[0].rotation.x=Math.sin(performance.now()*.012)*.45;legs[1].rotation.x=-legs[0].rotation.x}else{legs.forEach(l=>l.rotation.x=0)}
  player.position.x=THREE.MathUtils.clamp(player.position.x,-36,36);player.position.z=THREE.MathUtils.clamp(player.position.z,-39,20);
  for(const e of enemyList){if(!e.userData.alive)continue;const d=e.position.distanceTo(player.position);if(d>1.65){const dx=player.position.x-e.position.x,dz=player.position.z-e.position.z;e.position.x+=dx/d*1.25*dt;e.position.z+=dz/d*1.25*dt;e.rotation.y=Math.atan2(dx,-dz)}else if(performance.now()-(e.userData.lastHit||0)>1450){e.userData.lastHit=performance.now();damagePlayer(8);toast('O INIMIGO ATACOU!')}}
  // Guardas acompanham o herói quando ele se afasta do acampamento.
  allies.filter(a=>a.userData.kind==='guard').forEach((a,i)=>{
    const offsets=[[-2.2,1.7],[2.2,1.7],[0,3.2]][i];
    const tx=player.position.x+offsets[0],tz=player.position.z+offsets[1];
    const dx=tx-a.position.x,dz=tz-a.position.z,dist=Math.hypot(dx,dz);
    if(dist>2.4){a.position.x+=dx/dist*3.1*dt;a.position.z+=dz/dist*3.1*dt;a.rotation.y=Math.atan2(dx,-dz)}
  });
  sword.rotation.z=attacking?Math.sin(performance.now()*.025)*1.4:THREE.MathUtils.damp(sword.rotation.z,0,9,dt);
  objective.rotation.y=Math.sin(performance.now()*.0007)*.08;
  const desired=new THREE.Vector3(player.position.x,player.position.y+5.2,player.position.z+9.5);camera.position.lerp(desired,1-Math.exp(-5*dt));camera.lookAt(player.position.x,1.4,player.position.z-2.5);
  renderer.render(scene,camera);
}
animate();
addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)});
</script>
</body></html>
