<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<title>Eu Te Amo ❤️</title>

<style>
body {
    margin: 0;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #ff4d6d, #c9184a);
    color: white;
    text-align: center;
}

.container {
    padding: 30px;
}

h1 {
    font-size: 40px;
    margin-bottom: 10px;
}

p {
    font-size: 20px;
    max-width: 700px;
    margin: auto;
}

.fotos {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    margin-top: 30px;
    gap: 15px;
}

.fotos img {
    width: 250px;
    height: 250px;
    object-fit: cover;
    border-radius: 20px;
    box-shadow: 0 0 20px rgba(0,0,0,0.3);
    transition: 0.3s;
}

.fotos img:hover {
    transform: scale(1.05);
}

footer {
    margin-top: 40px;
    font-size: 18px;
    opacity: 0.8;
}

button {
    margin-top: 20px;
    padding: 12px 20px;
    font-size: 18px;
    border: none;
    border-radius: 10px;
    background: white;
    color: #c9184a;
    cursor: pointer;
}

button:hover {
    background: #ffe5ec;
}
</style>

</head>

<body>

<div class="container">

<h1>❤️ Eu Te Amo ❤️</h1>

<p>
Amor, eu só queria te lembrar o quanto você é importante pra mim.  
Você é a melhor coisa que já me aconteceu, a pessoa que faz meus dias mais leves  
e minha vida muito mais feliz.  
<br><br>
Eu te amo mais do que palavras conseguem explicar. 💖
</p>

<button onclick="mensagem()">Clique aqui ❤️</button>

<div class="fotos">
    <!-- TROQUE AS IMAGENS ABAIXO -->
    <img src="foto1.jpg">
    <img src="foto2.jpg">
    <img src="foto3.jpg">
    <img src="foto4.jpg">
</div>

<footer>
Feito com amor 💕
</footer>

</div>

<script>
function mensagem() {
    alert("Eu te amo muito ❤️ Nunca esquece disso!");
}
</script>

</body>
</html>
