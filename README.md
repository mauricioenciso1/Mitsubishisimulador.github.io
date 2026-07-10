<!DOCTYPE html>
<html lang="es">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Simulador de Seguridad TPP2</title>

.5.1/jspdf.umd.min.js"></script>
://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Segoe UI',sans-serif;
}

body{
background:#f4f6f8;
padding:20px;
}

.container{
max-width:1000px;
margin:auto;
}

.header{

background:#d71920;
color:white;
padding:30px;
border-radius:15px;
margin-bottom:20px;
box-shadow:0 5px 15px rgba(0,0,0,.2);

}

.header h1{
font-size:30px;
margin-bottom:10px;
}

.card{

background:white;
padding:25px;
border-radius:15px;
margin-bottom:20px;
box-shadow:0 3px 12px rgba(0,0,0,.08);

}

.question{
font-weight:bold;
font-size:18px;
margin-bottom:15px;
color:#333;
}

.option{
display:block;
padding:12px;
margin:8px 0;
border-radius:8px;
cursor:pointer;
transition:.3s;
}

.option:hover{
background:#eef5ff;
}

input[type=text],
input[type=date]{

width:100%;
padding:12px;
border:1px solid #ccc;
border-radius:8px;
margin-top:5px;
margin-bottom:15px;

}

button{

width:100%;
padding:15px;
font-size:18px;
border:none;
border-radius:10px;
background:#005bac;
color:white;
cursor:pointer;

}

button:hover{
background:#00458a;
}

.result{
margin-top:20px;
text-align:center;
font-size:25px;
font-weight:bold;
}

.progress{
width:100%;
height:15px;
background:#ddd;
border-radius:20px;
margin-top:20px;
overflow:hidden;
}

.progress-bar{
height:100%;
width:0%;
background:#00b050;
transition:.5s;
}

.aprobado{
color:#00b050;
}

.observacion{
color:#ff9900;
}

.reentrenar{
color:#d71920;
}

#certificado{
display:none;
background:white;
}

@media(max-width:768px){

.header h1{
font-size:24px;
}

.question{
font-size:16px;
}

button{
font-size:16px;
}

}

</style>

</head>

<body>

<div class="container">

<div class="header">

<h1>🦺 Simulador de Seguridad - Punzonadora TPP2</h1>

<p>
Evaluación de conocimientos sobre estándares de seguridad,
listas de chequeo, ATS, químicos y controles operacionales.
</p>

</div>

<div class="card">

<h2>Datos del Participante</h2>

<br>

<label>Nombre Completo</label>
<input type="text" id="nombre">

<label>Área / Proceso</label>
<input type="text" id="area" value="TPP2">

<label>Fecha</label>
<input type="date" id="fecha">

</div>

<form id="quiz">

<div class="card">
<div class="question">
1. ¿Debe verificarse la presencia de rebabas aunque normalmente la pieza no las genere?
</div>

<label class="option">
<input type="radio" name="q1" value="1">
Sí, siempre según el estándar.
</label>

<label class="option">
<input type="radio" name="q1" value="0">
No, si el operador tiene experiencia.
</label>

</div>

<div class="card">
<div class="question">
2. ¿Qué debe registrarse en la lista de chequeo?
</div>

<label class="option">
<input type="radio" name="q2" value="0">
Un rango aproximado.
</label>

<label class="option">
<input type="radio" name="q2" value="1">
La lectura real observada.
</label>

</div>

<div class="card">
<div class="question">
3. ¿Cuál es el propósito principal del ATS?
</div>

<label class="option">
<input type="radio" name="q3" value="1">
Identificar riesgos específicos de la tarea.
</label>

<label class="option">
<input type="radio" name="q3" value="0">
Cumplir únicamente un requisito documental.
</label>

</div>

<div class="card">
<div class="question">
4. Ante una emergencia química el trabajador debe:
</div>

<label class="option">
<input type="radio" name="q4" value="1">
Conocer la FDS y los procedimientos de respuesta.
</label>

<label class="option">
<input type="radio" name="q4" value="0">
Llamar a un compañero y esperar instrucciones.
</label>

</div>

<div class="card">
<div class="question">
5. Un kit de derrames debe incluir:
</div>

<label class="option">
<input type="radio" name="q5" value="1">
Material absorbente, pala y EPP adecuados.
</label>

<label class="option">
<input type="radio" name="q5" value="0">
Únicamente arena.
</label>

</div>

<div class="card">
<div class="question">
6. Las charlas de seguridad más efectivas son:
</div>

<label class="option">
<input type="radio" name="q6" value="1">
Específicas para el proceso y los riesgos del día.
</label>

<label class="option">
<input type="radio" name="q6" value="0">
Generales para todos los procesos.
</label>

</div>

<div class="card">
<div class="question">
7. Las guardas de una máquina deben:
</div>

<label class="option">
<input type="radio" name="q7" value="1">
Impedir el acceso a zonas peligrosas.
</label>

<label class="option">
<input type="radio" name="q7" value="0">
Servir únicamente como referencia visual.
</label>

</div>

<button type="button" onclick="evaluar()">
Finalizar Evaluación
</button>

</form>

<div id="resultado" class="result"></div>

<div class="progress">
<div id="barra" class="progress-bar"></div>
</div>

</div>

<div id="certificado">

<div style="width:1000px; padding:60px; border:12px solid #005bac; text-align:center;">

<h1 style="color:#d71920;">
CERTIFICADO DE APROBACIÓN
</h1>

<br><br>

<p>Se certifica que</p>

<h2 id="certNombre"></h2>

<br>

<p>Completó satisfactoriamente la formación</p>

<h2>SEGURIDAD PUNZONADORA TPP2</h2>

<br>

<p>Con una calificación de</p>

<h1 id="certNota"></h1>

<br>

<p id="certFecha"></p>

<br><br><br>

___________________________

<p>Instructor SST</p>

</div>

</div>

<script>

window.onload = function(){

document.getElementById("fecha").value =
new Date().toISOString().split('T')[0];

}

async function evaluar(){

let total = 7;
let score = 0;

for(let i=1;i<=total;i++){

let respuesta =
document.querySelector(
'input[name="q'+i+'"]:checked'
);

if(respuesta){
score += Number(respuesta.value);
}

}

let porcentaje =
Math.round((score/total)*100);

let nombre =
document.getElementById("nombre").value;

let fecha =
document.getElementById("fecha").value;

if(nombre.trim()==""){

alert("Ingrese el nombre del participante.");
return;

}

let resultado =
document.getElementById("resultado");

let barra =
document.getElementById("barra");

barra.style.width =
porcentaje + "%";

if(porcentaje >= 90){

resultado.innerHTML =
"✅ EXCELENTE - " +
porcentaje + "%";

resultado.className =
"result aprobado";

await generarCertificado(
nombre,
porcentaje,
fecha
);

}
else if(porcentaje >= 80){

resultado.innerHTML =
"✅ APROBADO - " +
porcentaje + "%";

resultado.className =
"result aprobado";

await generarCertificado(
nombre,
porcentaje,
fecha
);

}
else if(porcentaje >= 70){

resultado.innerHTML =
"🟡 REQUIERE REFUERZO - " +
porcentaje + "%";

resultado.className =
"result observacion";

}
else{

resultado.innerHTML =
"🔴 REENTRENAMIENTO REQUERIDO - " +
porcentaje + "%";

resultado.className =
"result reentrenar";

}

}

async function generarCertificado(
nombre,
nota,
fecha
){

document
.getElementById("certNombre")
.innerText = nombre;

document
.getElementById("certNota")
.innerText = nota + "%";

document
.getElementById("certFecha")
.innerText = "Fecha: " + fecha;

let cert =
document.getElementById(
"certificado"
);

cert.style.display="block";

const canvas =
await html2canvas(cert);

const img =
canvas.toDataURL("image/png");

const { jsPDF } = window.jspdf;

let pdf =
new jsPDF(
'landscape',
'mm',
'a4'
);

pdf.addImage(
img,
'PNG',
5,
5,
287,
200
);

pdf.save(
'Certificado_TPP2.pdf'
);

cert.style.display="none";

}

</script>

</body>
</html># Mitsubishisimulador.github.io
Evaluación de conocimientos sobre estándares de seguridad, listas de chequeo, ATS, químicos y controles operacionales.
