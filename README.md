<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SSHHHTT</title>
<script src="https://cdn.jsdelivr.net/npm/peerjs@1.5.2/dist/peerjs.min.js"></script>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Segoe UI,sans-serif}

body{
  background:#0f0f0f;
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
}

.app{
  width:100%;
  max-width:480px;
  height:100vh;
  background:#121212;
  display:flex;
  flex-direction:column;
}

.header{
  background:#00ffaa;
  color:black;
  padding:15px;
  text-align:center;
  font-weight:bold;
}

.join{
  padding:20px;
}

.join input, .join button{
  width:100%;
  padding:12px;
  margin-top:10px;
  border:none;
  border-radius:12px;
}

.join button{
  background:#00ffaa;
  font-weight:bold;
}

.chat{
  flex:1;
  display:flex;
  flex-direction:column;
}

.messages{
  flex:1;
  overflow-y:auto;
  padding:15px;
  display:flex;
  flex-direction:column;
}

.bubble{
  max-width:75%;
  padding:10px 14px;
  margin:5px 0;
  border-radius:18px;
  word-wrap:break-word;
}

.me{
  align-self:flex-end;
  background:#00ffaa;
  color:black;
}

.other{
  align-self:flex-start;
  background:#2a2a2a;
}

img{
  max-width:100%;
  border-radius:12px;
  margin-top:5px;
}

.bottom{
  padding:10px;
  background:#1a1a1a;
  display:flex;
  gap:5px;
}

.bottom input[type=text]{
  flex:1;
  padding:10px;
  border:none;
  border-radius:20px;
}

.bottom button{
  padding:10px 15px;
  border:none;
  border-radius:20px;
  background:#00ffaa;
  font-weight:bold;
}

.file{
  background:#1a1a1a;
  padding:5px 10px 10px;
}
</style>
</head>
<body>

<div class="app">

<div class="header">SHHHTCHAT</div>

<div class="join" id="joinBox">
  <input id="roomCode" placeholder="Masukkan Kode">
  <button onclick="createCode()">Buat Kode Random</button>
  <button onclick="joinRoom()">Masuk</button>
</div>

<div class="chat" id="chatBox" style="display:none;">
  <div class="messages" id="messages"></div>

  <div class="bottom">
    <input type="text" id="textInput" placeholder="Tulis pesan...">
    <button onclick="sendMessage()">Kirim</button>
  </div>

  <div class="file">
    <input type="file" id="imageInput" accept="image/*">
  </div>
</div>

</div>

<script>
let peer;
let conn;

function createCode(){
  const code=Math.random().toString(36).substring(2,8);
  document.getElementById("roomCode").value=code;
}

function joinRoom(){
  const code=document.getElementById("roomCode").value;
  if(!code) return alert("Isi kode dulu");

  peer=new Peer(code);

  peer.on("open",()=>{
    conn=peer.connect(code);
    setupConn();
    startChat();
  });

  peer.on("connection",(connection)=>{
    conn=connection;
    setupConn();
    startChat();
  });
}

function setupConn(){
  conn.on("data",(data)=>{
    if(data.type==="text") addBubble(data.content,false);
    if(data.type==="image") addImage(data.content,false);
  });
}

function startChat(){
  document.getElementById("joinBox").style.display="none";
  document.getElementById("chatBox").style.display="flex";
}

function sendMessage(){
  const input=document.getElementById("textInput");
  if(!input.value) return;
  conn.send({type:"text",content:input.value});
  addBubble(input.value,true);
  input.value="";
}

document.getElementById("imageInput").addEventListener("change",function(){
  const file=this.files[0];
  if(!file) return;
  const reader=new FileReader();
  reader.onload=(e)=>{
    conn.send({type:"image",content:e.target.result});
    addImage(e.target.result,true);
  };
  reader.readAsDataURL(file);
});

function addBubble(text,isMe){
  const div=document.createElement("div");
  div.className="bubble "+(isMe?"me":"other");
  div.textContent=text;
  document.getElementById("messages").appendChild(div);
  scrollDown();
}

function addImage(src,isMe){
  const div=document.createElement("div");
  div.className="bubble "+(isMe?"me":"other");
  const img=document.createElement("img");
  img.src=src;
  div.appendChild(img);
  document.getElementById("messages").appendChild(div);
  scrollDown();
}

function scrollDown(){
  const box=document.getElementById("messages");
  box.scrollTop=box.scrollHeight;
}
</script>

</body>
</html>
