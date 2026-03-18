

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cloud Password Manager + Edit + Popup Center</title>
<style>
body { margin:0; font-family: Arial; background:#ccc; color:black; overflow:hidden; height:100vh;}
.container { max-width:400px; padding:20px; background: rgba(255,255,255,0); border-radius:20px; color:black; }
input { width:100%; padding:12px; margin:8px 0; border:2px solid #555; border-radius:12px; background:transparent; color:black;}
button { width:100%; padding:12px; margin-top:10px; border:2px solid black; background:transparent; border-radius:12px; color:black; cursor:pointer; transition:0.3s;}
button:hover { background:black; color:white;}
button:active { transform:scale(0.92);}
table { width:100%; margin-top:10px; border-collapse:collapse;}
td, th { border:1px solid #666; padding:5px; font-size:12px; text-align:center;}
.center-screen { position:absolute; top:50%; left:50%; transform:translate(-50%,-50%); z-index:10; }
#particleCanvas { position:fixed; top:0; left:0; width:100%; height:100%; z-index:-1;}
.popup { position:fixed; top:50%; left:50%; transform:translate(-50%,-50%); padding:20px 30px; background:#000; color:#fff; font-weight:bold; font-size:16px; border-radius:12px; display:none; z-index:100; box-shadow:0 0 15px #000; text-align:center; }
.hidden { display:none; }
img { border-radius:6px; max-width:50px; max-height:50px; object-fit:cover; }
.backBtn { background:red; border:none; color:white; margin-top:5px; }
</style>
</head>
<body>

<canvas id="particleCanvas"></canvas>
<div class="popup" id="popup"></div>

<div id="loginScreen" class="container center-screen">
  <h2>Login / Register</h2>
  <input id="loginUser" placeholder="Username">
  <input id="loginPass" type="password" placeholder="Password">
  <button onclick="register()">Register</button>
  <button onclick="login()">Login</button>
</div>

<div id="otpScreen" class="container center-screen hidden">
  <h2>Enter 6-Digit Code</h2>
  <input id="otpInput" placeholder="Enter Code">
  <button onclick="verifyCode()">Verify Code</button>
  <button class="backBtn" onclick="goBack('loginScreen')">Back</button>
  <div id="otpDisplay"></div>
</div>

<div id="appScreen" class="container hidden">
  <h2>Cloud Password Manager ☁️</h2>
  <input id="search" placeholder="Search Password" onkeyup="render()">
  <input id="appName" placeholder="App Name">
  <input id="username" placeholder="Username">
  <input id="password" placeholder="Password">
  <input type="file" id="photoInput" accept="image/*">
  <button onclick="saveData()">Save / Update Entry</button>

  <table>
    <thead>
      <tr><th>App</th><th>User</th><th>Pass</th><th>Photo</th><th>Saved At</th><th>Action</th></tr>
    </thead>
    <tbody id="tableData"></tbody>
  </table>
  <button onclick="logout()">Logout</button>
  <button class="backBtn" onclick="goBack('otpScreen')">Back</button>
</div>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
import { getFirestore, doc, setDoc, getDoc, updateDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

const firebaseConfig = {
  apiKey: "AIzaSyDJRU35lYdLIqoZVV5VwmCb9Vnpgy48BfM",
  authDomain: "password-app-a2927.firebaseapp.com",
  projectId: "password-app-a2927",
  storageBucket: "password-app-a2927.appspot.com",
  messagingSenderId: "92728310868",
  appId: "1:92728310868:web:f7b5cb81af5c8539b501c1"
};

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

let currentUser="", liveData=[], currentCode="", editIndex=null;

const popup=document.getElementById('popup');
function showPopup(msg){
  popup.innerText=msg;
  popup.style.display='block';
  setTimeout(()=>{ popup.style.display='none'; },2000);
}

function goBack(screenId){
  loginScreen.classList.add("hidden");
  otpScreen.classList.add("hidden");
  appScreen.classList.add("hidden");
  document.getElementById(screenId).classList.remove("hidden");
}

// REGISTER / LOGIN / OTP
window.register=async function(){
  let u=loginUser.value,p=loginPass.value;
  if(!u||!p)return alert("Fill all fields");
  let snap=await getDoc(doc(db,"users",u));
  if(snap.exists()){ return alert("ID already registered"); }
  currentCode=Math.floor(100000+Math.random()*900000).toString();
  await setDoc(doc(db,"users",u),{password:p,data:[],code:currentCode});
  showPopup("✅ Registered Successfully!");
}

window.login=async function(){
  let u=loginUser.value,p=loginPass.value;
  let snap=await getDoc(doc(db,"users",u));
  if(snap.exists() && snap.data().password===p){
    currentUser=u; currentCode=snap.data().code||"";
    showPopup("✅ Login Successful!");
    if(localStorage.getItem("verified_"+u)){
      loginScreen.classList.add("hidden"); appScreen.classList.remove("hidden");
      onSnapshot(doc(db,"users",currentUser),(docSnap)=>{ liveData=docSnap.data().data||[]; render(); });
    } else {
      loginScreen.classList.add("hidden"); otpScreen.classList.remove("hidden");
      otpDisplay.innerText="Code: "+currentCode;
    }
  }else{ alert("Wrong login"); }
}

window.verifyCode=async function(){
  if(otpInput.value===currentCode){
    otpScreen.classList.add("hidden"); appScreen.classList.remove("hidden");
    localStorage.setItem("verified_"+currentUser,"true");
    showPopup("✅ OTP Verified!");
    onSnapshot(doc(db,"users",currentUser),(docSnap)=>{ liveData=docSnap.data().data||[]; render(); });
  } else { alert("Wrong code"); }
}

// SAVE / EDIT ENTRY
window.saveData=async function(){
  let dt=new Date().toLocaleString();
  let photoFile=document.getElementById('photoInput').files[0];
  const saveEntry=async(photoData)=>{
    let obj={app:appName.value,user:username.value,pass:password.value,photo:photoData,savedAt:dt};
    if(editIndex!==null){
      liveData[editIndex]=obj; editIndex=null; showPopup("✏️ Entry Updated!");
    } else {
      liveData.push(obj); showPopup("💾 Entry Saved!");
    }
    await updateDoc(doc(db,"users",currentUser),{data:liveData});
    appName.value=""; username.value=""; password.value=""; photoInput.value="";
    render();
  }
  if(photoFile){
    const reader=new FileReader();
    reader.onload=function(){ saveEntry(reader.result); }
    reader.readAsDataURL(photoFile);
  } else { saveEntry(null); }
}

// RENDER TABLE + EDIT
window.render=function(){
  let s=search.value.toLowerCase();
  tableData.innerHTML="";
  liveData.forEach((d,i)=>{
    if(d.app.toLowerCase().includes(s)){
      tableData.innerHTML+=`<tr>
        <td>${d.app}</td>
        <td>${d.user}</td>
        <td>${d.pass}</td>
        <td>${d.photo?'<img src="'+d.photo+'">':''}</td>
        <td>${d.savedAt}</td>
        <td>
          <button onclick="edit(${i})">Edit</button>
          <button onclick="del(${i})">Delete</button>
        </td>
      </tr>`;
    }
  });
}

window.edit=function(i){
  appName.value=liveData[i].app;
  username.value=liveData[i].user;
  password.value=liveData[i].pass;
  editIndex=i;
  showPopup("✏️ Editing Entry");
}

window.del=async function(i){
  liveData.splice(i,1);
  await updateDoc(doc(db,"users",currentUser),{data:liveData});
  render();
  showPopup("🗑️ Entry Deleted!");
}

window.logout=function(){ location.reload(); }

// PARTICLES
const canvas=document.getElementById('particleCanvas'); const ctx=canvas.getContext('2d'); canvas.width=window.innerWidth; canvas.height=window.innerHeight;
const colors=["#ff3f3f","#ff9f1c","#ffd60a","#0aff99","#00ffff","#0096ff","#be00ff","#ff00d4"];
const particles=[]; for(let i=0;i<100;i++){ particles.push({x:Math.random()*canvas.width,y:Math.random()*canvas.height,vx:(Math.random()-0.5)*1.5,vy:(Math.random()-0.5)*1.5,size:2+Math.random()*3,color:colors[Math.floor(Math.random()*colors.length)]}); }
function animate(){ ctx.clearRect(0,0,canvas.width,canvas.height);
for(let i=0;i<particles.length;i++){ for(let j=i+1;j<particles.length;j++){
let dx=particles[i].x-particles[j].x, dy=particles[i].y-particles[j].y, dist=Math.sqrt(dx*dx+dy*dy);
if(dist<100){ ctx.strokeStyle=particles[i].color; ctx.lineWidth=0.5; ctx.beginPath(); ctx.moveTo(particles[i].x,particles[i].y); ctx.lineTo(particles[j].x,particles[j].y); ctx.stroke(); }
}}
particles.forEach(p=>{ p.x+=p.vx; p.y+=p.vy; if(p.x<0||p.x>canvas.width)p.vx*=-1; if(p.y<0||p.y>canvas.height)p.vy*=-1; ctx.fillStyle=p.color; ctx.beginPath(); ctx.arc(p.x,p.y,p.size,0,Math.PI*2); ctx.fill(); });
requestAnimationFrame(animate);}
animate(); window.addEventListener('resize',()=>{canvas.width=window.innerWidth; canvas.height=window.innerHeight;});
</script>

</body>
</html>
