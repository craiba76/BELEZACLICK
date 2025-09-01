<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BelezaClick - Serviços Profissionais</title>
<style>
body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; margin:0; padding:20px; background:#f8f9fa; }
header { text-align:center; padding:20px; background:#d63384; color:white; border-radius:8px; margin-bottom:20px; }
h1,h2 { margin:0 0 10px; }
.form-container { background:#fff; padding:20px; border-radius:10px; margin-bottom:20px; box-shadow:0 4px 10px rgba(0,0,0,0.1); max-width:400px; margin-left:auto; margin-right:auto; }
.form-container input, .form-container button { width:100%; padding:10px; margin:8px 0; border-radius:6px; }
.form-container input { border:1px solid #ccc; }
.form-container button { background:#d63384; color:white; font-size:16px; border:none; cursor:pointer; }
.form-container button:hover { background:#b0256a; }
.product-list { display:grid; grid-template-columns:repeat(auto-fit,minmax(240px,1fr)); gap:20px; }
.product-card { background:white; padding:15px; border-radius:10px; box-shadow:0 2px 6px rgba(0,0,0,0.1); text-align:center; transition:transform 0.2s ease; }
.product-card:hover { transform:translateY(-4px); }
.product-card img { max-width:100%; height:160px; object-fit:cover; border-radius:6px; margin-bottom:10px; }
.product-card h3 { margin:10px 0 5px; color:#333; }
.product-card p { font-size:16px; font-weight:bold; color:#d63384; }
.delete-btn { margin-top:10px; padding:8px 12px; background:#dc3545; color:white; border:none; border-radius:6px; cursor:pointer; }
.delete-btn:hover { background:#c82333; }
.add-btn { margin-top:10px; padding:8px 12px; background:#20c997; color:white; border:none; border-radius:6px; cursor:pointer; }
.add-btn:hover { background:#198754; }
.pedido-container, .historico-container { max-width:600px; margin:20px auto; padding:20px; background:#fff; border-radius:10px; box-shadow:0 4px 10px rgba(0,0,0,0.1); }
.pedido-container ul { list-style:none; padding:0; }
.pedido-container li { padding:8px; border-bottom:1px solid #ddd; }
.historico-container div { padding:10px; margin-bottom:10px; background:#f1f1f1; border-radius:6px; }
</style>
</head>
<body>
<header>
<h1>💖 BelezaClick - Serviços Profissionais</h1>
</header>

<!-- Login e Cadastro -->
<div class="form-container" id="loginDiv">
<h2>Login</h2>
<input type="text" id="loginNome" placeholder="Usuário" required>
<input type="password" id="loginSenha" placeholder="Senha" required>
<small id="loginErro" style="color:red; display:none;"></small>
<button id="btnLogin">Entrar</button>
<p>Não tem cadastro? <a href="#" id="linkCadastro">Clique aqui</a></p>
</div>

<div class="form-container" id="cadastroDiv" style="display:none;">
<h2>Cadastro</h2>
<input type="text" id="cadNome" placeholder="Nome de usuário" required>
<input type="password" id="cadSenha" placeholder="Senha" required>
<input type="tel" id="cadPhone" placeholder="Celular (DDD + número)" required>
<small id="cadErro" style="color:red; display:none;"></small>
<button id="btnCadastrar">Cadastrar</button>
<p>Já tem cadastro? <a href="#" id="linkLogin">Faça login aqui</a></p>
</div>

<!-- Cadastro de Serviços -->
<div id="catalogoDiv" style="display:none;">
<div class="form-container">
<h2>Novo Serviço</h2>
<input type="text" id="nome" placeholder="Nome do serviço" required>
<input type="number" id="preco" placeholder="Preço (R$)" required>
<input type="text" id="duracao" placeholder="Duração (ex: 1h30)" required>
<select id="categoria">
<option value="Cílios">Cílios</option>
<option value="Maquiagem">Maquiagem</option>
<option value="Sobrancelha">Sobrancelha</option>
</select>
<input type="file" id="imagem" accept="image/*">
<button onclick="adicionarServico()">Cadastrar Serviço</button>
</div>
<div class="product-list" id="listaProdutos"></div>
</div>

<!-- Pedido -->
<div id="pedidoDiv" style="display:none;" class="pedido-container">
<h2>🛒 Meu Pedido</h2>
<label>Data/Hora do Agendamento:</label>
<input type="datetime-local" id="dataHora">
<ul id="listaPedido"></ul>
<h3>Total: R$ <span id="totalPedido">0.00</span></h3>
<button onclick="finalizarPedido()">Finalizar Pedido no WhatsApp</button>
</div>

<script>
let usuarios = JSON.parse(localStorage.getItem("usuarios")) || [];
let usuarioLogado = null;
let servicos = JSON.parse(localStorage.getItem("servicos")) || [];
let pedido = [];

// Login / Cadastro
document.getElementById("btnLogin").addEventListener("click", fazerLogin);
document.getElementById("btnCadastrar").addEventListener("click", cadastrarUsuario);
document.getElementById("linkCadastro").addEventListener("click", ()=>{ document.getElementById("loginDiv").style.display="none"; document.getElementById("cadastroDiv").style.display="block"; });
document.getElementById("linkLogin").addEventListener("click", ()=>{ document.getElementById("cadastroDiv").style.display="none"; document.getElementById("loginDiv").style.display="block"; });

function cadastrarUsuario(){
const user = document.getElementById("cadNome").value.trim();
const pass = document.getElementById("cadSenha").value.trim();
const phone = document.getElementById("cadPhone").value.trim();
const erro = document.getElementById("cadErro"); erro.style.display="none";
if(!user || !pass || !phone){ erro.innerText="Preencha todos os campos!"; erro.style.display="block"; return; }
if(!/^\d{10,13}$/.test(phone)){ erro.innerText="Número inválido. Ex: 14996269554"; erro.style.display="block"; return; }
if(usuarios.some(u=>u.user===user)){ erro.innerText="Usuário já cadastrado!"; erro.style.display="block"; return; }
usuarios.push({user, pass, phone});
localStorage.setItem("usuarios", JSON.stringify(usuarios));
alert("Usuário cadastrado com sucesso!");
document.getElementById("cadNome").value="";
document.getElementById("cadSenha").value="";
document.getElementById("cadPhone").value="";
document.getElementById("cadastroDiv").style.display="none";
document.getElementById("loginDiv").style.display="block";
}

function fazerLogin(){
const user = document.getElementById("loginNome").value.trim();
const pass = document.getElementById("loginSenha").value.trim();
const erro = document.getElementById("loginErro"); erro.style.display="none";
const usuario = usuarios.find(u=>u.user===user && u.pass===pass);
if(!usuario){ erro.innerText="Usuário ou senha inválidos!"; erro.style.display="block"; return; }
usuarioLogado = usuario;
document.getElementById("loginDiv").style.display="none";
document.getElementById("cadastroDiv").style.display="none";
document.getElementById("catalogoDiv").style.display="block";
document.getElementById("pedidoDiv").style.display="block";
renderizarServicos();
renderizarPedido();
}

// Cadastro de Serviços
function adicionarServico(){
const nome = document.getElementById("nome").value;
const preco = parseFloat(document.getElementById("preco").value);
const duracao = document.getElementById("duracao").value;
const categoria = document.getElementById("categoria").value;
const imagemInput = document.getElementById("imagem");
if(!nome || !preco || !duracao || !categoria){ alert("Preencha todos os campos!"); return; }
let reader = new FileReader();
reader.onload = function(e){ servicos.push({nome, preco, duracao, categoria, imagem:e.target.result}); localStorage.setItem("servicos", JSON.stringify(servicos)); renderizarServicos(); limparCamposServico(); };
if(imagemInput.files[0]) reader.readAsDataURL(imagemInput.files[0]);
else { servicos.push({nome, preco, duracao, categoria, imagem:''}); localStorage.setItem("servicos", JSON.stringify(servicos)); renderizarServicos(); limparCamposServico(); }
}
function limparCamposServico(){ document.getElementById("nome").value=""; document.getElementById("preco").value=""; document.getElementById("duracao").value=""; document.getElementById("imagem").value=""; }

function renderizarServicos(){
const lista = document.getElementById("listaProdutos"); lista.innerHTML="";
servicos.forEach((s,i)=>{
lista.innerHTML += `<div class="product-card"><img src="${s.imagem || 'https://via.placeholder.com/200'}" alt="${s.nome}"><h3>${s.nome}</h3><p>${s.categoria} | R$ ${s.preco.toFixed(2)} | ${s.duracao}</p><button class="delete-btn" onclick="excluirServico(${i})">Excluir</button><button class="add-btn" onclick="adicionarAoPedido(${i})">Adicionar ao Pedido</button></div>`;
});
}

function excluirServico(i){ servicos.splice(i,1); localStorage.setItem("servicos",JSON.stringify(servicos)); renderizarServicos(); }

// Pedido
function adicionarAoPedido(i){ pedido.push(servicos[i]); renderizarPedido(); }
function renderizarPedido(){
const lista = document.getElementById("listaPedido"); lista.innerHTML="";
let total=0;
pedido.forEach(p=>{ lista.innerHTML+=`<li>${p.nome} (${p.categoria}) (${p.duracao}) - R$ ${p.preco.toFixed(2)}</li>`; total+=p.preco; });
document.getElementById("totalPedido").innerText=total.toFixed(2);
}

function finalizarPedido(){
if(pedido.length===0){ alert("O pedido está vazio!"); return; }
const dataHora = document.getElementById("dataHora").value || 'Não definido';
const items = pedido.map(p=>`${p.nome} (${p.categoria}) (${p.duracao}) - R$ ${p.preco.toFixed(2)}`).join('%0A');
const total = pedido.reduce((acc,p)=>acc+p.preco,0).toFixed(2);
const msg = `Olá, ${usuarioLogado.user}!%0ASeu agendamento:%0A${items}%0ATotal: R$ ${total}%0AAgendamento: ${dataHora}`;
const url = `https://wa.me/${usuarioLogado.phone}?text=${msg}`;
window.open(url, '_blank');
pedido=[]; renderizarPedido();
}
</script>
</body>
</html>
