# https-Abijit roy.github.io-love-page-
<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Love ❤️</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    overflow:hidden;
    font-family:Arial, sans-serif;
    background:linear-gradient(-45deg,#ff4d6d,#ff758f,#ff8fa3,#ffb3c1);
    background-size:400% 400%;
    animation:bg 10s ease infinite;
}

@keyframes bg{
    0%{background-position:0% 50%;}
    50%{background-position:100% 50%;}
    100%{background-position:0% 50%;}
}

.card{
    background:rgba(255,255,255,0.15);
    backdrop-filter:blur(12px);
    padding:40px;
    border-radius:25px;
    text-align:center;
    width:90%;
    max-width:700px;
    color:white;
    box-shadow:0 0 30px rgba(0,0,0,0.2);
}

h1{
    font-size:45px;
    margin-bottom:20px;
}

p{
    font-size:24px;
    line-height:1.8;
}

.heart{
    position:absolute;
    color:white;
    font-size:25px;
    animation:float 8s linear infinite;
}

@keyframes float{
    from{
        transform:translateY(100vh);
        opacity:1;
    }
    to{
        transform:translateY(-100px);
        opacity:0;
    }
}
</style>

</head>

<body>

<div class="card">
    <h1>❤️My princess❤️</h1>

```
<p>
    Priyo tumi amar sei bhalobasa,<br>
    jake pele ami amar ar kichui lagbe na.<br><br>
    I LOVE YOU ❤️
</p>
```

</div>

<script>
function createHeart(){
    const heart=document.createElement('div');
    heart.classList.add('heart');
    heart.innerHTML='❤️';
    heart.style.left=Math.random()*100+'vw';
    heart.style.fontSize=(20+Math.random()*30)+'px';
    document.body.appendChild(heart);

    setTimeout(()=>{
        heart.remove();
    },8000);
}

setInterval(createHeart,300);
</script>

</body>
</html>
