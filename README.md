<!DOCTYPE html>
<html>
<head>
<title>FairHire AI</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>
body {
  margin:0;
  font-family:'Poppins',sans-serif;
  background: linear-gradient(135deg,#020617,#0f172a,#1e1b4b);
  color:white;
}

/* Header */
.header {
  display:flex;
  justify-content:space-between;
  padding:20px 40px;
  align-items:center;
}

.title {
  font-size:38px;  /* 🔥 increased */
  font-weight:700;
  background: linear-gradient(90deg,#8b5cf6,#22c55e);
  -webkit-background-clip:text;
  color:transparent;
}

/* Layout */
.container {
  display:flex;
  gap:20px;
  padding:20px;
}

/* Cards */
.card {
  background: rgba(255,255,255,0.05);
  border-radius:15px;
  padding:20px;
  flex:1;
  box-shadow:0 0 25px rgba(0,0,0,0.7);
}

/* Inputs */
input, select {
  width:100%;
  padding:10px;
  margin:10px 0;
  border:none;
  border-radius:8px;
  background:#020617;
  color:white;
}

/* Button */
button {
  width:100%;
  padding:12px;
  background:linear-gradient(90deg,#8b5cf6,#3b82f6);
  border:none;
  border-radius:10px;
  color:white;
  cursor:pointer;
  transition:0.3s;
}

button:hover {
  transform:scale(1.05);
}

/* Result styles */
.result {
  padding:20px;
  text-align:center;
}

.rejected { color:#ef4444; font-size:26px; }
.selected { color:#22c55e; font-size:26px; }

/* Circle */
.circle {
  width:130px;
  height:130px;
  border-radius:50%;
  display:flex;
  align-items:center;
  justify-content:center;
  font-size:22px;
  margin:20px auto;
}

/* Boxes */
.box {
  margin-top:15px;
  padding:15px;
  border-radius:10px;
}

.bias { background:#3f1d1d; color:#facc15; }
.nobias { background:#052e1a; color:#22c55e; }

</style>
</head>

<body>

<div class="header">
  <div class="title">⚖️ FairHire AI</div>
  <div>AI-Powered Fair Hiring Assistant</div>
</div>

<div class="container">

<!-- LEFT -->
<div class="card">
<h3>Candidate Details</h3>

<input id="name" placeholder="Full Name">
<input id="skills" type="number" placeholder="Skill Score (0-10)">
<input id="exp" type="number" placeholder="Experience (years)">

<select id="gender">
<option value="M">Male</option>
<option value="F">Female</option>
</select>

<button onclick="analyze()">Analyze Candidate</button>

</div>

<!-- RIGHT -->
<div class="card">

<h3>Analysis Result</h3>

<div id="output" class="result">
Enter data and click analyze
</div>

</div>

</div>

<script>
function analyze(){

let name = document.getElementById("name").value;
let skills = parseInt(document.getElementById("skills").value);
let exp = parseInt(document.getElementById("exp").value);
let gender = document.getElementById("gender").value;

let decision, decisionClass, biasText, biasClass, score, circleColor, reason;

// Decision logic
if(skills >= 7 && exp >= 2){
  decision = "SELECTED ✅";
  decisionClass = "selected";
  score = 92;
  circleColor = "#22c55e"; // green

  reason = "The candidate demonstrates strong skills and sufficient experience, meeting the hiring criteria effectively.";
} 
else {
  decision = "REJECTED ❌";
  decisionClass = "rejected";
  score = 62;
  circleColor = "#ef4444"; // 🔴 red

  reason = "The candidate does not meet the required skill level or experience, so the profile does not satisfy hiring standards.";
}

// Bias check
if(gender=="F" && decision.includes("REJECTED") && skills>=7){
  biasText = "⚠️ Bias Detected";
  biasClass = "bias";
} else {
  biasText = "✔ No Bias Detected";
  biasClass = "nobias";
}

// Update UI
document.getElementById("output").innerHTML = `
<h3>${name}</h3>

<div class="${decisionClass}">${decision}</div>

<div class="circle" style="background:conic-gradient(${circleColor} ${score}%, #1e293b ${score}%);">
${score}%
</div>

<div class="box ${biasClass}">
${biasText}
</div>

<div class="box">
<b>Why this decision?</b><br><br>
${reason}
</div>
`;

}
</script>

</body>
</html>
