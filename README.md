
<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Modern Chess</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#101014;color:#f5e8c5;
 font-family:Arial,sans-serif;text-align:center;
}
header{padding:22px 10px 12px}
h1{margin:5px;font-size:30px;color:#e5bd62}
.sub{color:#aaa;font-size:13px}
.player{
 margin:12px auto;padding:12px;
 width:92%;max-width:440px;
 background:#1d1d22;border:1px solid #80652e;
 border-radius:13px;display:flex;
 justify-content:space-between;align-items:center;
}
.avatar{font-size:27px}
.name{font-weight:bold}
.status{font-size:12px;color:#c9a957}
.board{
 width:min(92vw,440px);
 aspect-ratio:1/1;margin:14px auto;
 display:grid;grid-template-columns:repeat(8,1fr);
 border:4px solid #b18a3b;
 border-radius:5px;overflow:hidden;
 box-shadow:0 0 25px #000;
}
.square{
 display:flex;align-items:center;justify-content:center;
 aspect-ratio:1/1;font-size:clamp(25px,8vw,43px);
 cursor:pointer;user-select:none;
}
.light{background:#e8d6a8}
.dark{background:#76552d}
.white-piece{
 color:#fffaf0;
 text-shadow:1px 2px 2px #333,0 0 4px #222;
}
.black-piece{
 color:#171717;
 text-shadow:1px 2px 2px #c9a85e;
}
.selected{outline:3px solid #f4d16f;outline-offset:-3px}
.controls{
 display:flex;justify-content:center;gap:9px;
 flex-wrap:wrap;margin:15px auto;padding:0 10px;
}
button{
 background:#b48b3c;color:#17130b;
 border:0;border-radius:9px;padding:12px 17px;
 font-size:14px;font-weight:bold;cursor:pointer;
}
button.secondary{background:#29282b;color:#f3d994;border:1px solid #8e713b}
.info{color:#c5b68f;font-size:13px;margin:14px}
footer{color:#777;font-size:11px;padding:15px}
</style>
</head>
<body>
<header>
 <h1>♛ MODERN CHESS</h1>
 <div class="sub">THE ROYAL GAME</div>
</header>

<div class="player">
 <span class="avatar">🤖</span>
 <span class="name">هوش مصنوعی</span>
 <span class="status">سطح متوسط</span>
</div>

<div class="board" id="board"></div>

<div class="player">
 <span class="avatar">♟</span>
 <span class="name">بازیکن</span>
 <span class="status" id="colorLabel">مهره سفید</span>
</div>

<div class="controls">
 <button onclick="chooseColor()">تغییر رنگ مهره</button>
 <button class="secondary" onclick="resetBoard()">شروع مجدد</button>
</div>

<div class="info" id="message">صفحه شطرنج آماده است</div>
<footer>MODERN CHESS · BLACK & GOLD EDITION</footer>

<script>
const initial=[
"♜","♞","♝","♛","♚","♝","♞","♜",
"♟","♟","♟","♟","♟","♟","♟","♟",
"","","","","","","","",
"","","","","","","","",
"","","","","","","","",
"","","","","","","","",
"♙","♙","♙","♙","♙","♙","♙","♙",
"♖","♘","♗","♕","♔","♗","♘","♖"
];
let pieces=[...initial];
let flipped=false;
let selected=-1;

function draw(){
 const board=document.getElementById("board");
 board.innerHTML="";
 for(let r=0;r<8;r++){
  for(let c=0;c<8;c++){
   let index=r*8+c;
   let actual=flipped?63-index:index;
   let sq=document.createElement("div");
   sq.className="square "+((r+c)%2===0?"light":"dark");
   if(selected===actual)sq.classList.add("selected");
   let p=pieces[actual];
   if(p){
    sq.textContent=p;
    sq.classList.add("piece");
    sq.classList.add("♙♖♘♗♕♔".includes(p)?"white-piece":"black-piece");
   }
   sq.onclick=()=>tap(actual);
   board.appendChild(sq);
  }
 }
}
function tap(i){
 if(selected===-1){
  if(pieces[i]){
   selected=i;
   document.getElementById("message").textContent="مهره انتخاب شد";
  }
 }else{
  if(i!==selected){
   document.getElementById("message").textContent=
   "انتخاب خانه انجام شد؛ قوانین حرکت در مرحله بعد اضافه می‌شود.";
  }
  selected=-1;
 }
 draw();
}
function chooseColor(){
 flipped=!flipped;
 document.getElementById("colorLabel").textContent=
 flipped?"مهره سیاه":"مهره سفید";
 draw();
}
function resetBoard(){
 pieces=[...initial];
 selected=-1;
 document.getElementById("message").textContent="صفحه از نو آماده شد";
 draw();
}
draw();
</script>
</body>
</html>
