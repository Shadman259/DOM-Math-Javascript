# DOM-Math-Javascript
<!DOCTYPE html>
<html>
<head>
    <title>Math Operations by Sakib</title>
</head>

<body>

<h1>Math Operations</h1>

<!-- input section -->
<label>Number A:</label>
<input type="number" id="num1"><br><br>

<label>Number B:</label>
<input type="number" id="num2"><br><br>

<!-- operation checkboxes -->
<input type="checkbox" id="addition"> Add<br>
<input type="checkbox" id="subtraction"> Subtract<br>
<input type="checkbox" id="multiplication"> Multiply<br>
<input type="checkbox" id="division"> Divide<br><br>

<!-- buttons -->
<button onclick="doMath()">Calculate</button>
<button onclick="resetFields()">Reset</button>

<p id="results">Results will appear here.</p>

<!-- slider -->
<label>Slider Value is: </label>
<span id="slideText">0</span><br>

<input type="range" id="slider" min="0" max="100" value="0">

<script>
// global variables
var g_numA = document.getElementById("num1");
var g_numB = document.getElementById("num2");

var addCheck = document.getElementById("addition");
var subCheck = document.getElementById("subtraction");
var multCheck = document.getElementById("multiplication");
var divCheck = document.getElementById("division");

var results = document.getElementById("results");

// perform selected operations
function doMath() {
    var a = Number(g_numA.value);
    var b = Number(g_numB.value);
    var output = "";

    if (addCheck.checked) {
        var sum = a + b;
        output += a + " + " + b + " = " + sum + "<br>";
    }

    if (subCheck.checked) {
        var diff = a - b;
        output += a + " - " + b + " = " + diff + "<br>";
    }

    if (multCheck.checked) {
        var mult = a * b;
        output += a + " × " + b + " = " + mult + "<br>";
    }

    if (divCheck.checked) {
        if (b == 0) {
            output += "Error: Cannot divide by zero.<br>";
        } else {
            var div = a / b;
            output += a + " ÷ " + b + " = " + div + "<br>";
        }
    }

    results.innerHTML = output;
}

// reset values
function resetFields() {
    g_numA.value = "";
    g_numB.value = "";
    addCheck.checked = false;
    subCheck.checked = false;
    multCheck.checked = false;
    divCheck.checked = false;

    results.innerHTML = "Results will appear here.";
}

// slider function
document.getElementById("slider").oninput = function () {
    document.getElementById("slideText").innerHTML = this.value;
};
</script>

</body>
</html>
