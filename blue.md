`Welcome to the School wiki!
<!DOCTYPE html>
<html>
<head>
<script>
function printContent(el) {
  var restorepage = document.body.innerhtml;
  var printcontent = document.getElementById(el).innerHTML;
  document.body.innerHTML = printcontent;
  window.print();
  document.body.innerHTML = restorepage;
}
</script>
</head>
<body>
<h1>My page</h1>
<div id="div1">DIV 1 content...</div>
<button onclick="printContent('div1')">Print Content</button>
<div id="div2">DIV 2 content...</div>
<button onclick="printContent('div2')">Print Content</button>
<div id="div3">DIV 3 content...</div>
<button onclick="printContent('div3')">Print Content</button>
</body>
</html>`