<!DOCTYPE html>  
<html lang="es">  
<head>  
<meta charset="UTF-8">  
<title>Alas de Ciencias 🦋</title>  
<style>  
body {  
    font-family: Arial, sans-serif;  
    background: #f0f8ff;  
    text-align: center;  
    margin: 0;  
}  
  
header {  
    background: #8ecae6;  
    padding: 20px;  
    color: white;  
}  
  
section {  
    margin: 20px;  
    padding: 20px;  
    background: white;  
    border-radius: 10px;  
}  
  
button {  
    padding: 10px 15px;  
    margin: 5px;  
    border: none;  
    background: #ffb703;  
    cursor: pointer;  
    border-radius: 5px;  
}  
  
button:hover {  
    background: #fb8500;  
}  
  
.correcto {  
    color: green;  
}  
  
.incorrecto {  
    color: red;  
}  
</style>  
</head>  
  
<body>  
  
<header>  
    <h1>🦋 Alas de Ciencias</h1>  
    <p>Aprendemos sobre mariposas jugando</p>  
</header>  
  
<section>  
    <h2>🎮 Trivia de Mariposas</h2>  
    <p>¿Las mariposas son insectos?</p>  
  
    <button onclick="respuesta('correcto')">Sí</button>  
    <button onclick="respuesta('incorrecto')">No</button>  
  
    <p id="resultado"></p>  
</section>  
  
<section>  
    <h2>🧠 Verdadero o Falso</h2>  
    <p>Las mariposas sienten el sabor con sus patas</p>  
  
    <button onclick="vf(true)">Verdadero</button>  
    <button onclick="vf(false)">Falso</button>  
  
    <p id="vfResultado"></p>  
</section>  
  
<section>  
    <h2>🔄 Ordená el ciclo de vida</h2>  
    <p>¿Cuál es el orden correcto?</p>  
  
    <button onclick="ciclo(false)">Mariposa → Oruga → Huevo → Crisálida</button>  
    <button onclick="ciclo(true)">Huevo → Oruga → Crisálida → Mariposa</button>  
  
    <p id="cicloResultado"></p>  
</section>  
  
<script>  
function respuesta(valor) {  
    let res = document.getElementById("resultado");  
    if (valor === "correcto") {  
        res.innerHTML = "✔️ Correcto, son insectos";  
        res.className = "correcto";  
    } else {  
        res.innerHTML = "❌ Incorrecto, sí son insectos";  
        res.className = "incorrecto";  
    }  
}  
  
function vf(valor) {  
    let res = document.getElementById("vfResultado");  
    if (valor === true) {  
        res.innerHTML = "✔️ Correcto, usan sus patas para sentir sabores";  
        res.className = "correcto";  
    } else {  
        res.innerHTML = "❌ Incorrecto, sí lo hacen";  
        res.className = "incorrecto";  
    }  
}  
  
function ciclo(valor) {  
    let res = document.getElementById("cicloResultado");  
    if (valor === true) {  
        res.innerHTML = "✔️ Muy bien, ese es el orden correcto";  
        res.className = "correcto";  
    } else {  
        res.innerHTML = "❌ Intentá de nuevo";  
        res.className = "incorrecto";  
    }  
}  
</script>  
  
</body>  
</html>  
- [ ]   
```
index.html

```
