* Welcome to the School wiki!
* <!DOCTYPE html>
* <html>
* <head>
* <script>
* function printContent(el) {
  * var restorepage = document.body.innerhtml;
  * var printcontent = document.getElementById(el).innerHTML;
  * document.body.innerHTML = printcontent;
  * window.print();
  * document.body.innerHTML = restorepage;
* }
* </script>
