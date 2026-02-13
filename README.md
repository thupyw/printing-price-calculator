# printing-price-calculator[print.html](https://github.com/user-attachments/files/25297494/print.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Printing Calculator</title>
<link rel="stylesheet" href="print.css">
</head>
<body>

<div class="calculator">
<h2>printing calculator</h2>

<label>Number of Pages</label>
<input type="number" id="pages" value="1">

<label>Print Type</label>
<select id="type">
<option value="bw">Black & White ($0.10)</option>
<option value="color">Color ($0.25)</option>
</select>

<label>Paper size</label>
<select id="size">
<option value="a4">A4</option>
<option value="a3">A3 (+0.15)</option>
</select>

<button onclick="calculatePrice()">Calculate</button>

<div id="result"></div>
</div>

<script>
function calculatePrice(){
let pages = parseInt(document.getElementById("pages").value)
const type = document.getElementById("type").value
const size = document.getElementById("size").value

let pricePerPage = 0

if(type=="bw"){
pricePerPage=0.10
}else{
pricePerPage=0.25
}

if(size=="a3"){
pricePerPage = pricePerPage + 0.15
}

let total = pages * pricePerPage

document.getElementById("result").innerHTML="Total: $"+ total.toFixed(2)
}
</script>

</body>
</html>

[print.css](https://github.com/user-attachments/files/25297501/print.css)
body {
font-family: Arial, sans-serif;
background: linear-gradient(135deg, #667eea, #764ba2);
display: flex;
justify-content: center;
align-items: center;
height: 100vh;
margin: 0;
}

.calculator {
background: white;
padding: 30px;
border-radius: 10px;
width: 340px;
box-shadow: 0 10px 20px rgba(0,0,0,0.2);
}

h2 {
text-align: center;
margin-bottom: 18px;
}

label {
display: block;
margin-top: 14px;
font-weight: bold;
}

input, select {
width: 100%;
padding: 7px;
margin-top: 4px;
border-radius: 5px;
border: 1px solid #ccc;
font-size: 14px;
}

button {
width: 100%;
margin-top: 18px;
padding: 9px;
border: none;
border-radius: 5px;
background: #667eea;
color: white;
font-size: 15px;
cursor: pointer;
}

button:hover {
background: #5a67d8;
}

.result {
margin-top: 18px;
font-size: 17px;
text-align: center;
font-weight: bold;
color: #333;
}
