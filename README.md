<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Império RP - MTA:SA</title>

<style>
body{
  margin:0;
  font-family:Arial, sans-serif;
  background:#070b18;
  color:white;
}

/* HERO */
.hero{
  height:100vh;
  background:linear-gradient(rgba(0,0,0,0.75), rgba(0,0,0,0.9)),
  url('https://images.unsplash.com/photo-1605902711622-cfb43c4437d6?auto=format&fit=crop&w=1400&q=80');
  background-size:cover;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
}

.hero h1{
  font-size:65px;
  color:#00aaff;
  margin:0;
}

.hero p{
  font-size:20px;
  color:#ccc;
}

/* BOTÕES */
.btn{
  margin:10px;
  padding:15px 30px;
  color:white;
  text-decoration:none;
  border-radius:8px;
  font-weight:bold;
  display:inline-block;
  transition:0.3s;
}

.play{
  background:#00aaff;
}
.play:hover{background:#0088cc;}

.discord{
  background:#5865F2;
}
.discord:hover{background:#404eed;}

/* SEÇÕES */
section{
  padding:60px 20px;
  text-align:center;
}

.card{
  background:#141b33;
  margin:15px auto;
  padding:20px;
  width:75%;
  border-radius:10px;
  box-shadow:0 0 10px rgba(0,0,0,0.4);
}

/* STATUS BOX */
.status{
  display:flex;
  justify-content:center;
  gap:20px;
  flex-wrap:wrap;
}

.box{
  background:#1a2240;
  padding:20px;
  border-radius:10px;
  width:200px;
}

.green{color:#00ff88;}

/* FOOTER */
footer{
  background:#05070f;
  padding:20px;
  text-align:center;
  color:#777;
  font-size:14px;
}
</style>

</head>

<body>

<!-- HERO -->
<div class="hero">
  <h1>Império RP</h1>
  <p>Servidor de Roleplay MTA:SA | Sua história começa aqui</p>

  <a class="btn play" href="mtasa://SEU_IP:PORTA">JOGAR AGORA</a>
  <a class="btn discord" href="https://discord.gg/SEU_LINK" target="_blank">ENTRAR NO DISCORD</a>
</div>

<!-- STATUS -->
<section>
  <h2>📊 Status do Servidor</h2>

  <div class="status">
    <div class="box">
      👥 Jogadores<br>
      <span class="green">Online</span>
    </div>

    <div class="box">
      ⚡ Ping<br>
      <span class="green">Baixo</span>
    </div>

    <div class="box">
      🟢 Estado<br>
      <span class="green">Ativo</span>
    </div>
  </div>
</section>

<!-- SOBRE -->
<section>
  <h2>🎮 Sobre o Império RP</h2>
  <div class="card">
    O Império RP é um servidor de roleplay no MTA focado em economia realista, empregos e diversão.
    Aqui você constrói sua vida do zero.
  </div>
</section>

<!-- RECURSOS -->
<section>
  <h2>🚗 Recursos</h2>

  <div class="card">✔ Sistema de empregos completo</div>
  <div class="card">✔ Economia balanceada</div>
  <div class="card">✔ Casas e veículos compráveis</div>
  <div class="card">✔ Sistema de tickets</div>
  <div class="card">✔ Staff ativa</div>
</section>

<!-- REGRAS -->
<section>
  <h2>📜 Regras</h2>

  <div class="card">
    ❌ Proibido RDM<br>
    ❌ Proibido DM sem RP<br>
    ❌ Proibido cheats/hacks<br>
    ❌ Respeitar todos os jogadores
  </div>
</section>

<!-- SUPORTE -->
<section>
  <h2>🆘 Suporte</h2>

  <div class="card">
    Precisa de ajuda? Entre no Discord e abra um ticket com a equipe.
  </div>
</section>

<!-- FOOTER -->
<footer>
© 2026 Império RP - Todos os direitos reservados
</footer>

</body>
</html>
