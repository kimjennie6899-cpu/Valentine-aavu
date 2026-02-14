# Valentine-aavu
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Love Letter 💌</title>

<style>
body{
    margin:0;
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#ff9acb,#ff4da6);
    font-family:'Segoe UI',sans-serif;
    overflow:hidden;
}

/* Floating Hearts */
.heart{
    position:fixed;
    animation:float 6s linear infinite;
    pointer-events:none;
}
@keyframes float{
    0%{transform:translateY(100vh) scale(0.5);opacity:1;}
    100%{transform:translateY(-10vh) scale(1.3);opacity:0;}
}

/* Envelope container */
.container{
    position:relative;
    width:320px;
    height:220px;
    cursor:pointer;
}

/* Envelope body */
.envelope{
    position:absolute;
    width:100%;
    height:100%;
    background:#ff4da6;
    border-radius:10px;
    box-shadow:0 10px 30px rgba(0,0,0,0.3);
    overflow:hidden;
}

/* Flap */
.flap{
    position:absolute;
    top:0;
    left:0;
    width:0;
    height:0;
    border-left:160px solid transparent;
    border-right:160px solid transparent;
    border-bottom:110px solid #ff66b3;
    transform-origin:top;
    transition:0.8s;
}

/* Letter */
.letter{
    position:absolute;
    width:280px;
    height:190px;
    background:white;
    top:15px;
    left:20px;
    border-radius:10px;
    padding:15px;
    box-sizing:border-box;
    transform:translateY(120%);
    transition:0.8s;
    overflow:auto;
}

.letter p{
    font-size:14px;
    color:#ff1493;
    line-height:1.5;
}

/* Open Animation */
.open .flap{
    transform:rotateX(180deg);
}

.open .letter{
    transform:translateY(-10px);
}
</style>
</head>

<body>

<div class="container" onclick="openEnvelope(this)">
    <div class="envelope"></div>
    <div class="flap"></div>
    <div class="letter">
        <p>
Dear my bunny 🐰💕<br><br>
Sorry mai shyd achi gf nhi hu<br>
But I'll promise mai ache se rahugi aur ache se banugi achi gf<br><br>
I loveeeeeeeeeeeeeeeeeeeeeeeeee youuuuuuuuuuuuuuuuuu soo soo much<br><br>
Aur gusse mai nikaljata h kuch bhi ushr serious mat lo
        </p>
    </div>
</div>

<script>
function openEnvelope(el){
    el.classList.toggle("open");
}

/* Floating hearts */
function createHeart(){
    let h=document.createElement("div");
    h.className="heart";
    h.innerHTML=Math.random()>0.5?"💖":"💗";
    h.style.left=Math.random()*100+"vw";
    h.style.fontSize=(Math.random()*25+20)+"px";
    document.body.appendChild(h);
    setTimeout(()=>h.remove(),6000);
}
setInterval(createHeart,400);
</script>

</body>
</html>
