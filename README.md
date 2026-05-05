<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CAT'S CRADLE</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&display=swap');
*{margin:0;padding:0;box-sizing:border-box}
body{background:#030b1a;color:#00ffff;font-family:monospace;overflow:hidden;width:100vw;height:100vh}
body::after{content:'';position:fixed;inset:0;background:repeating-linear-gradient(0deg,transparent,transparent 2px,rgba(0,255,255,0.015) 2px,rgba(0,255,255,0.015) 4px);pointer-events:none;z-index:100}
body::before{content:'';position:fixed;inset:0;background:radial-gradient(ellipse at center,transparent 40%,rgba(0,0,0,0.85) 100%);pointer-events:none;z-index:99}
#webcam{position:absolute;width:1px;height:1px;opacity:0;pointer-events:none}
#main-canvas{position:absolute;inset:0;width:100%;height:100%}
#hud{position:fixed;top:0;left:0;right:0;z-index:50;display:flex;justify-content:space-between;align-items:flex-start;padding:18px 24px;pointer-events:none}
.hud-block{background:rgba(0,10,30,0.85);border:1px solid rgba(0,255,255,0.2);padding:10px 16px;clip-path:polygon(0 0,calc(100% - 12px) 0,100% 12px,100% 100%,12px 100%,0 calc(100% - 12px))}
.hud-title{font-family:'Orbitron',monospace;font-weight:900;font-size:18px;letter-spacing:4px;color:#00ffff;text-shadow:0 0 20px #00ffff,0 0 40px #00ffff;line-height:1}
.hud-sub{font-size:9px;letter-spacing:3px;color:rgba(0,255,255,0.5);margin-top:4px}
.hud-status{font-size:11px;letter-spacing:1px}
.status-row{display:flex;align-items:center;gap:8px;margin-bottom:4px}
.dot{width:6px;height:6px;border-radius:50%;background:#333;transition:background 0.3s,box-shadow 0.3s}
.dot.active{background:#00ffff;box-shadow:0 0 8px #00ffff}
.dot.magenta.active{background:#ff00ff;box-shadow:0 0 8px #ff00ff}
#bottom-hud{position:fixed;bottom:0;left:0;right:0;z-index:50;display:flex;justify-content:center;padding:14px;pointer-events:none}
.bottom-msg{background:rgba(0,10,30,0.85);border:1px solid rgba(0,255,255,0.15);padding:8px 20px;font-size:10px;letter-spacing:2px;color:rgba(0,255,255,0.4)}
#loading-screen{position:fixed;inset:0;background:#030b1a;z-index:200;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:24px;transition:opacity 0.8s ease}
#loading-screen.fade-out{opacity:0;pointer-events:none}
.load-title{font-family:'Orbitron',monospace;font-size:32px;font-weight:900;letter-spacing:8px;color:#00ffff;text-shadow:0 0 30px #00ffff}
.load-bar-wrap{width:300px;height:2px;background:rgba(0,255,255,0.1);overflow:hidden}
.load-bar{height:100%;background:linear-gradient(90deg,#00ffff,#ff00ff);box-shadow:0 0 10px #00ffff;width:0;transition:width 0.3s ease}
.load-text{font-size:11px;letter-spacing:3px;color:rgba(0,255,255,0.5)}
#touch-alert{position:fixed;top:50%;left:50%;transform:translate(-50%,-50%) scale(0);font-family:'Orbitron',monospace;font-size:48px;font-weight:900;color:#fff;text-shadow:0 0 40px #ffff00,0 0 80px #ffff00;letter-spacing:6px;z-index:60;pointer-events:none;transition:transform 0.15s ease,opacity 0.3s ease;opacity:0}
#touch-alert.show{transform:translate(-50%,-50%) scale(1);opacity:1}
</style>
</head>
<body>
<div id="loading-screen">
<div class="load-title">CAT'S CRADLE</div>
<div class="load-bar-wrap"><div class="load-bar" id="load-bar"></div></div>
<div class="load-text" id="load-text">INITIALIZING...</div>
</div>
<div id="touch-alert">RESONANCE!</div>
<video id="webcam" autoplay playsinline muted></video>
<canvas id="main-canvas"></canvas>
<div id="hud">
<div class="hud-block"><div class="hud-title">CAT'S CRADLE</div><div class="hud-sub">NEURAL STRING INTERFACE</div></div>
<div class="hud-block hud-status">
<div class="status-row"><div class="dot active"></div><span>CAM ACTIVE</span></div>
<div class="status-row"><div class="dot" id="lh-dot"></div><span id="lh-status">LEFT: —</span></div>
<div class="status-row"><div class="dot magenta" id="rh-dot"></div><span id="rh-status">RIGHT: —</span></div>
<div class="status-row" style="margin-top:6px;border-top:1px solid rgba(0,255,255,0.1);padding-top:6px"><span id="string-tension" style="color:rgba(0,255,255,0.5);font-size:10px">TENSION: —</span></div>
</div>
</div>
<div id="bottom-hud"><div class="bottom-msg">SHOW BOTH HANDS — TOUCH FINGERTIPS FOR RESONANCE!</div></div>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4.1646424915/hands.js" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils@0.3.1675466862/camera_utils.js" crossorigin="anonymous"></script>
<script>
const canvas=document.getElementById('main-canvas');
const ctx=canvas.getContext('2d');
const video=document.getElementById('webcam');
const loadScreen=document.getElementById('loading-screen');
const loadBar=document.getElementById('load-bar');
const touchAlert=document.getElementById('touch-alert');
let W,H,handsData=[],particles=[],time=0,prevTouching=[false,false,false,false,false];
function resize(){W=canvas.width=window.innerWidth;H=canvas.height=window.innerHeight}
window.addEventListener('resize',resize);resize();
function hslStr(h,s,l,a=1){return`hsla(${h},${s}%,${l}%,${a})`}
function lerpColor(t){const colors=[[180,100,60],[300,100,60],[60,100,60],[180,100,60]];t=((t%1)+1)%1;const idx=t*(colors.length-1);const i=Math.floor(idx);const f=idx-i;const c1=colors[i],c2=colors[i+1];return[c1[0]+(c2[0]-c1[0])*f,c1[1]+(c2[1]-c1[1])*f,c1[2]+(c2[2]-c1[2])*f]}
class Particle{constructor(x,y,hue){this.x=x;this.y=y;this.hue=hue;const angle=Math.random()*Math.PI*2;const speed=2+Math.random()*8;this.vx=Math.cos(angle)*speed;this.vy=Math.sin(angle)*speed;this.life=1;this.decay=0.025+Math.random()*0.04;this.size=2+Math.random()*4}update(){this.vx*=0.94;this.vy*=0.94;this.vy+=0.15;this.x+=this.vx;this.y+=this.vy;this.life-=this.decay}draw(ctx){if(this.life<=0)return;ctx.shadowBlur=20;ctx.shadowColor=hslStr(this.hue,100,70,1);ctx.fillStyle=hslStr(this.hue,100,90,this.life);ctx.beginPath();ctx.arc(this.x,this.y,this.size*this.life,0,Math.PI*2);ctx.fill()}}
function spawnExplosion(x,y,hue){for(let i=0;i<40;i++)particles.push(new Particle(x,y,hue+Math.random()*60-30));particles.push({type:'ring',x,y,r:0,maxR:120,hue,life:1})}
const FINGERTIPS=[4,8,12,16,20];
const CONNECTIONS=[[0,1],[1,2],[2,3],[3,4],[0,5],[5,6],[6,7],[7,8],[5,9],[9,10],[10,11],[11,12],[9,13],[13,14],[14,15],[15,16],[13,17],[17,18],[18,19],[19,20],[0,17]];
function lmToCanvas(lm){return{x:(1-lm.x)*W,y:lm.y*H}}
function drawHand(landmarks,isLeft){const hue=isLeft?180:300;ctx.shadowBlur=8;ctx.shadowColor=hslStr(hue,100,60,0.6);ctx.strokeStyle=hslStr(hue,80,40,0.35);ctx.lineWidth=1.5;for(const[a,b]of CONNECTIONS){const pa=lmToCanvas(landmarks[a]);const pb=lmToCanvas(landmarks[b]);ctx.beginPath();ctx.moveTo(pa.x,pa.y);ctx.lineTo(pb.x,pb.y);ctx.stroke()}for(let i=0;i<landmarks.length;i++){const pt=lmToCanvas(landmarks[i]);const isTip=FINGERTIPS.includes(i);const r=isTip?7:4;ctx.shadowBlur=isTip?24:10;ctx.shadowColor=hslStr(hue,100,70,1);ctx.beginPath();ctx.arc(pt.x,pt.y,r,0,Math.PI*2);const grad=ctx.createRadialGradient(pt.x,pt.y,0,pt.x,pt.y,r);grad.addColorStop(0,hslStr(hue,100,95,1));grad.addColorStop(1,hslStr(hue,100,60,0.6));ctx.fillStyle=grad;ctx.fill()}}
function drawStrings(leftLMs,rightLMs){const leftTips=FINGERTIPS.map(i=>lmToCanvas(leftLMs[i]));const rightTips=FINGERTIPS.map(i=>lmToCanvas(rightLMs[i]));let totalDist=0;for(let i=0;i<5;i++){const dx=rightTips[i].x-leftTips[i].x;const dy=rightTips[i].y-leftTips[i].y;totalDist+=Math.sqrt(dx*dx+dy*dy)}const tension=Math.min(totalDist/5/600,1);const pct=Math.round(tension*100);document.getElementById('string-tension').textContent=`TENSION: ${pct}%`;for(let i=0;i<5;i++){const lp=leftTips[i];const rp=rightTips[i];const dx=rp.x-lp.x;const dy=rp.y-lp.y;const dist=Math.sqrt(dx*dx+dy*dy);const colorT=(tension+i*0.2+time*0.002)%1;const[ch,cs,cl]=lerpColor(colorT);const thickness=Math.max(1,5-tension*3.5);const midX=(lp.x+rp.x)/2;const midY=(lp.y+rp.y)/2+Math.min(dist*0.15,80)*(1-tension*0.5);const glowPasses=[{blur:30,alpha:0.3,wm:4},{blur:15,alpha:0.6,wm:2},{blur:5,alpha:0.9,wm:1},{blur:0,alpha:1.0,wm:0.4}];for(const pass of glowPasses){ctx.shadowBlur=pass.blur;ctx.shadowColor=hslStr(ch,cs,cl,1);const grad=ctx.createLinearGradient(lp.x,lp.y,rp.x,rp.y);grad.addColorStop(0,'hsla(180,100%,65%,'+pass.alpha+')');grad.addColorStop(0.5,hslStr(ch,cs,cl+10,pass.alpha));grad.addColorStop(1,'hsla(60,100%,65%,'+pass.alpha+')');ctx.strokeStyle=grad;ctx.lineWidth=thickness*pass.wm;ctx.lineCap='round';ctx.beginPath();ctx.moveTo(lp.x,lp.y);ctx.quadraticCurveTo(midX,midY,rp.x,rp.y);ctx.stroke()}const bt=((time*0.003+i*0.2)%1);const bx=(1-bt)*(1-bt)*lp.x+2*(1-bt)*bt*midX+bt*bt*rp.x;const by=(1-bt)*(1-bt)*lp.y+2*(1-bt)*bt*midY+bt*bt*rp.y;ctx.shadowBlur=20;ctx.shadowColor='white';ctx.fillStyle='rgba(255,255,255,0.9)';ctx.beginPath();ctx.arc(bx,by,3,0,Math.PI*2);ctx.fill();const touching=dist<40;if(touching&&!prevTouching[i]){spawnExplosion((lp.x+rp.x)/2,(lp.y+rp.y)/2,ch);showTouchAlert()}prevTouching[i]=touching}}
let touchAlertTimeout=null;
function showTouchAlert(){touchAlert.classList.add('show');if(touchAlertTimeout)clearTimeout(touchAlertTimeout);touchAlertTimeout=setTimeout(()=>touchAlert.classList.remove('show'),400)}
function drawBackground(){ctx.fillStyle='#030b1a';ctx.fillRect(0,0,W,H);for(let i=0;i<3;i++){const t=time*0.0003+i*2.1;const nx=W*(0.2+0.6*((Math.sin(t*0.7)+1)/2));const ny=H*(0.2+0.6*((Math.cos(t*0.5)+1)/2));const r=200+100*Math.sin(t*0.3);const hues=[200,280,180];const grad=ctx.createRadialGradient(nx,ny,0,nx,ny,r);grad.addColorStop(0,hslStr(hues[i],80,20,0.08));grad.addColorStop(1,'transparent');ctx.fillStyle=grad;ctx.fillRect(0,0,W,H)}}
function drawIdlePrompt(){const cx=W/2,cy=H/2;const pulse=(Math.sin(time*0.04)+1)/2;ctx.shadowBlur=20+pulse*20;ctx.shadowColor=`rgba(0,255,255,${0.3+pulse*0.3})`;ctx.strokeStyle=`rgba(0,255,255,${0.2+pulse*0.3})`;ctx.lineWidth=1;for(let r=60;r<200;r+=40){const rr=r+pulse*10;ctx.beginPath();for(let a=0;a<6;a++){const angle=(a/6)*Math.PI*2-Math.PI/6;const x=cx+Math.cos(angle)*rr;const y=cy+Math.sin(angle)*rr;a===0?ctx.moveTo(x,y):ctx.lineTo(x,y)}ctx.closePath();ctx.stroke()}ctx.shadowBlur=30;ctx.shadowColor='rgba(0,255,255,0.8)';ctx.fillStyle=`rgba(0,255,255,${0.4+pulse*0.4})`;ctx.font="bold 14px 'Orbitron',monospace";ctx.textAlign='center';ctx.fillText('SHOW BOTH HANDS',cx,cy+6);ctx.shadowBlur=0}
function render(){requestAnimationFrame(render);time++;drawBackground();ctx.shadowBlur=0;ctx.shadowColor='transparent';for(let i=particles.length-1;i>=0;i--){const p=particles[i];if(p.type==='ring'){p.r+=6;p.life-=0.04;if(p.life<=0){particles.splice(i,1);continue}ctx.beginPath();ctx.arc(p.x,p.y,p.r,0,Math.PI*2);ctx.strokeStyle=hslStr(p.hue,100,70,p.life*0.8);ctx.lineWidth=2*p.life;ctx.shadowBlur=20;ctx.shadowColor=hslStr(p.hue,100,70);ctx.stroke();if(p.r>=p.maxR)particles.splice(i,1)}else{p.update();if(p.life<=0){particles.splice(i,1);continue}p.draw(ctx)}}ctx.shadowBlur=0;if(handsData.length===2){let leftHand=null,rightHand=null;for(const h of handsData){if(h.label==='Left')leftHand=h.landmarks;else rightHand=h.landmarks}if(!leftHand||!rightHand){leftHand=handsData[0].landmarks;rightHand=handsData[1].landmarks}drawHand(leftHand,true);drawHand(rightHand,false);drawStrings(leftHand,rightHand);document.getElementById('lh-dot').classList.add('active');document.getElementById('rh-dot').classList.add('active');document.getElementById('lh-status').textContent='LEFT: ONLINE';document.getElementById('rh-status').textContent='RIGHT: ONLINE'}else if(handsData.length===1){const h=handsData[0];drawHand(h.landmarks,h.label==='Left');if(h.label==='Left'){document.getElementById('lh-dot').classList.add('active');document.getElementById('rh-dot').classList.remove('active');document.getElementById('lh-status').textContent='LEFT: ONLINE';document.getElementById('rh-status').textContent='RIGHT: —'}else{document.getElementById('rh-dot').classList.add('active');document.getElementById('lh-dot').classList.remove('active');document.getElementById('rh-status').textContent='RIGHT: ONLINE';document.getElementById('lh-status').textContent='LEFT: —'}document.getElementById('string-tension').textContent='TENSION: NEED 2ND HAND'}else{document.getElementById('lh-dot').classList.remove('active');document.getElementById('rh-dot').classList.remove('active');document.getElementById('lh-status').textContent='LEFT: —';document.getElementById('rh-status').textContent='RIGHT: —';document.getElementById('string-tension').textContent='TENSION: —';drawIdlePrompt()}}
async function initMediaPipe(){loadBar.style.width='20%';document.getElementById('load-text').textContent='LOADING MODEL...';const hands=new Hands({locateFile:(file)=>`https://cdn.jsdelivr.net/npm/@mediapipe/hands@0.4.1646424915/${file}`});hands.setOptions({maxNumHands:2,modelComplexity:1,minDetectionConfidence:0.7,minTrackingConfidence:0.6});hands.onResults((results)=>{handsData=[];if(results.multiHandLandmarks&&results.multiHandedness){for(let i=0;i<results.multiHandLandmarks.length;i++){handsData.push({landmarks:results.multiHandLandmarks[i],label:results.multiHandedness[i].label})}}});loadBar.style.width='50%';document.getElementById('load-text').textContent='REQUESTING CAMERA...';try{const stream=await navigator.mediaDevices.getUserMedia({video:{width:1280,height:720,facingMode:'user'}});video.srcObject=stream;await new Promise(r=>video.onloadedmetadata=r);video.play()}catch(e){loadBar.style.width='100%';document.getElementById('load-text').textContent='CAMERA DENIED';setTimeout(()=>{loadScreen.classList.add('fade-out');setTimeout(()=>loadScreen.style.display='none',900)},1000);return}loadBar.style.width='100%';document.getElementById('load-text').textContent='SYSTEM ONLINE';const camera=new Camera(video,{onFrame:async()=>{await hands.send({image:video})},width:1280,height:720});camera.start();setTimeout(()=>{loadScreen.classList.add('fade-out');setTimeout(()=>loadScreen.style.display='none',900)},600)}
render();initMediaPipe();
</script>
</body>
</html>
