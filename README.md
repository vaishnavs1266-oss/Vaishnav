
<!DOCTYPE html>
<html>
<head>
<title>OrbitMatrix.com | Global Climate Reversal Grid</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body{
font-family: Arial, sans-serif;
margin:0;
background:#0f172a;
color:white;
}

header{
background:linear-gradient(90deg,#065f46,#16a34a);
padding:25px;
text-align:center;
}

section{
padding:40px;
text-align:center;
}

button{
padding:12px 25px;
margin:10px;
border:none;
border-radius:8px;
background:#16a34a;
color:white;
cursor:pointer;
font-weight:bold;
}

button:hover{
background:#22c55e;
}

.company-section{
display:none;
margin-top:20px;
}

table{
width:90%;
margin:20px auto;
border-collapse:collapse;
background:#1e293b;
}

th,td{
padding:12px;
border:1px solid #334155;
}

th{
background:#065f46;
}

input{
padding:10px;
width:250px;
border-radius:6px;
border:none;
margin:10px;
}

footer{
background:#065f46;
padding:20px;
text-align:center;
margin-top:40px;
}
</style>

<script>
function showSection(id){
document.getElementById("green").style.display="none";
document.getElementById("steel").style.display="none";
document.getElementById(id).style.display="block";
}

function calculateCredits(){
let emission = document.getElementById("emission").value;
let price = document.getElementById("price").value;

if(emission=="" || price==""){
document.getElementById("result").innerHTML="Please enter all values.";
return;
}

let credits = emission;
let revenue = credits * price;
let perHour = credits / 24;

document.getElementById("result").innerHTML=
"<p>Carbon Credits Required: <b>"+credits+"</b></p>"+
"<p>Per Hour Carbon Offset Needed: <b>"+perHour.toFixed(2)+"</b></p>"+
"<p>Estimated Revenue if Sold: <b>$"+revenue+"</b></p>";
}
</script>
</head>

<body>

<header>
<h1>OrbitMatrix.com</h1>
<h2>Global Climate Reversal Grid</h2>
<p><b>"We are not building a company. We are building Earth's recovery system."</b></p>
</header>

<section>
<h2>Select Industry</h2>
<button onclick="showSection('green')">Green Energy</button>
<button onclick="showSection('steel')">Steel Companies</button>

<!-- GREEN ENERGY -->
<div id="green" class="company-section">
<h2>Green Energy Companies</h2>

<h3>Microsoft Renewable Division</h3>
<table>
<tr><th>Allowed</th><th>Used</th><th>Remaining</th><th>Contact</th></tr>
<tr><td>50000</td><td>32000</td><td>18000</td><td>contact@microsoft.com</td></tr>
</table>

<h3>Google Sustainability Wing</h3>
<table>
<tr><th>Allowed</th><th>Used</th><th>Remaining</th><th>Contact</th></tr>
<tr><td>45000</td><td>28000</td><td>17000</td><td>sustainability@google.com</td></tr>
</table>

<h3>Amazon Climate Initiative</h3>
<table>
<tr><th>Allowed</th><th>Used</th><th>Remaining</th><th>Contact</th></tr>
<tr><td>60000</td><td>41000</td><td>19000</td><td>climate@amazon.com</td></tr>
</table>
</div>

<!-- STEEL -->
<div id="steel" class="company-section">
<h2>Steel Industry Companies</h2>

<h3>Tata Steel</h3>
<table>
<tr><th>Allowed</th><th>Used</th><th>Remaining</th><th>Contact</th></tr>
<tr><td>70000</td><td>52000</td><td>18000</td><td>info@tatasteel.com</td></tr>
</table>

<h3>ArcelorMittal</h3>
<table>
<tr><th>Allowed</th><th>Used</th><th>Remaining</th><th>Contact</th></tr>
<tr><td>85000</td><td>60000</td><td>25000</td><td>corporate@arcelormittal.com</td></tr>
</table>

<h3>JSW Steel</h3>
<table>
<tr><th>Allowed</th><th>Used</th><th>Remaining</th><th>Contact</th></tr>
<tr><td>65000</td><td>43000</td><td>22000</td><td>contact@jsw.in</td></tr>
</table>
</div>
</section>

<!-- CARBON CREDIT ESTIMATOR -->
<section style="background:#111827;">
<h2>Carbon Credit Estimator</h2>
<p>Calculate required credits and revenue.</p>

<input type="number" id="emission" placeholder="Enter CO₂ Emission (tons)">
<br>
<input type="number" id="price" placeholder="Enter Market Price per Credit ($)">
<br>
<button onclick="calculateCredits()">Estimate</button>

<div id="result" style="margin-top:20px;font-size:18px;"></div>
</section>

<footer>
<p><b>Founder:</b> Vaishnav S Rao</p>
<p><b>CEO:</b> Muskan</p>
<p><b>Contact:</b> 7411450482</p>
<p>© 2026 OrbitMatrix.com</p>
</footer>

</body>
</html>
