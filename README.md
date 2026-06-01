# controle-material-usinagem
sistema de controle de materiais para o setor de usinagem
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Controle de Materiais</title>
</head>
<body>

<h1>Controle de Materiais da Usinagem</h1>

<label>Material:</label>
<input type="text" id="material">

<button onclick="salvar()">Salvar</button>

<ul id="lista"></ul>

<script>
function salvar() {
    let material = document.getElementById("material").value;
    let lista = document.getElementById("lista");
    let item=document.createElement("li");
    item.textecontent = material;
    lista.appendchild(item);
    /script>
    /body>
    /html>
