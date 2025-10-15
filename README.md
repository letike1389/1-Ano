<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>✨ Feliz 1 Ano de Namoro ✨</title>
<style>
  :root{
    --accent: #700303;
    --glass: rgba(255,255,255,0.05);
    --shadow: rgba(255,255,255,0.06);
    --text: #ffffff;
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    background:#000;
    color:var(--text);
    font-family:"Segoe UI", Roboto, Arial, sans-serif;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
    padding:20px;
  }

  .login-container, .site-container{
    width:100%;
    max-width:720px;
    background:var(--glass);
    border-radius:16px;
    padding:32px;
    text-align:center;
    box-shadow:0 10px 30px var(--shadow);
    display:none;
    backdrop-filter: blur(6px);
  }
  .login-container{border:1px solid rgba(105,46,46,0.06);}
  h2{margin:0 0 14px;font-size:1.6rem;}
  .input-wrap{display:flex;justify-content:center;gap:10px;align-items:center;margin-bottom:10px;}
  input#senha{
    width:220px;padding:12px 14px;border-radius:12px;border:1px solid var(--accent);
    background:transparent;color:var(--text);font-size:1.15rem;text-align:center;outline:none;caret-color:var(--accent);
    letter-spacing:2px;
  }
  input#senha::placeholder{color:rgba(255,255,255,0.35);letter-spacing:1.5px;}
  button{padding:11px 18px;border-radius:12px;border:none;background:var(--accent);color:white;font-weight:600;cursor:pointer;font-size:1rem;}
  button:hover{filter:brightness(.95);}
  .error{color:#fff;margin-top:10px;min-height:1.2em;}

  header{background:linear-gradient(90deg,var(--accent), #700303);color:white;padding:18px;border-radius:12px;font-size:1.4rem;font-weight:700;}
  section{padding:18px 8px;text-align:left;}
  .contador{margin-top:12px;font-weight:700;color:var(--accent);text-align:center;font-size:1.1rem;}
  .galeria{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px;margin-top:14px;}
  .galeria img{width:100%;display:block;border-radius:12px;box-shadow:0 8px 20px rgba(255,255,255,0.03);transition:transform .25s;}
  .galeria img:hover{transform:scale(1.03);}
  footer{margin-top:18px;background:transparent;color:rgba(255,255,255,0.85);padding:12px;text-align:center;border-radius:8px;}

  /* PLAYER ESTILIZADO */
  .player-container{
    display:flex;
    flex-direction:column;
    align-items:center;
    margin-top:20px;
    color:#fff;
  }
  .disk{
    width:150px;
    height:150px;
    border-radius:50%;
    background: radial-gradient(circle at center, #222 0%, #000 70%);
    display:flex;
    align-items:center;
    justify-content:center;
    box-shadow:0 0 30px rgba(255,255,255,0.2);
    margin-bottom:15px;
    position:relative;
    animation-play-state:paused;
  }
  .disk span{
    z-index:1;
    font-size:2rem;
  }
  @keyframes spin{0%{transform:rotate(0deg);}100%{transform:rotate(360deg);}}

  .progress-container{
    width:300px;
    height:8px;
    background:rgba(255,255,255,0.2);
    border-radius:4px;
    overflow:hidden;
    margin-bottom:10px;
  }
  .progress{
    height:100%;
    background:var(--accent);
    width:0%;
    border-radius:4px;
    transition:width 0.2s linear;
  }
  .time{
    display:flex;
    justify-content:space-between;
    width:300px;
    font-size:0.9rem;
    margin-bottom:10px;
  }

  .controls{
    display:flex;
    justify-content:center;
    gap:15px;
  }
  .controls button{
    background:none;
    border:none;
    color:#fff;
    font-size:1.8rem;
    cursor:pointer;
    transition:0.2s;
  }
  .controls button:hover{
    transform:scale(1.2);
    color:var(--accent);
  }

  @media (max-width:420px){
    input#senha{ width:160px; font-size:1rem }
    .login-container, .site-container{ padding:20px }
    .progress-container, .time{width:200px;}
  }
</style>
</head>
<body>
  <!-- Tela de senha -->
  <div class="login-container" id="login">
    <h2>Dois circulos empilhados formam o início, e o mês é aquele que sucede setembro. Qual é a data?</h2>
    <div class="input-wrap">
      <input id="senha" type="text" inputmode="numeric" maxlength="5" placeholder="DD/MM" aria-label="Data especial no formato dd barra mm" oninput="formatDateInput(this)" onpaste="handlePaste(event)">
      <button onclick="verificarSenha()">Entrar</button>
    </div>
    <p class="error" id="mensagem"></p>
  </div>

  <!-- Página principal -->
  <div class="site-container" id="site">
    <header>✨ Feliz 1 Ano de Namoro ✨</header>
    <section>
      <h3 style="margin-top:0">Sabia❔</h3>
      <p>...</p>
      <div class="contador" id="contador"></div>
    </section>
    <section>
      <h3>Eu e você 👩🏻‍❤️‍💋‍👨🏾</h3>
      <div class="galeria">
        <img src="addimage/1.png" alt="Foto 1">
        <img src="addimage/2.jpg" alt="Foto 2">
        <img src="addimage/3.jpg" alt="Foto 3">
        <img src="addimage/4.jpg" alt="Foto 4">
        <img src="addimage/5.jpg" alt="Foto 5">
        <img src="addimage/6.jpg" alt="Foto 6">
        <img src="addimage/7.jpg" alt="Foto 7">
        <img src="addimage/8.jpg" alt="Foto 8">
        <img src="addimage/9.jpg" alt="Foto 9">
        <img src="addimage/10.jpg" alt="Foto 10">
        <img src="addimage/11.jpg" alt="Foto 11">
        <img src="addimage/12.jpg" alt="Foto 12">
        <img src="addimage/13.jpg" alt="Foto 13">
        
      </div>
    </section>
    <section>
      <h3>Músicaaaaa🎵</h3>
      <center>
      <p>Get You (feat. Kali Uchis)</p>
      </center>
      <div class="player-container">
        <div class="disk" id="disk"><span><img src="https://em-content.zobj.net/source/apple/419/optical-disk_1f4bf.png" alt=""></span></div>
        <div class="progress-container">
          <div class="progress" id="progress"></div>
        </div>
        <div class="time"><span id="current">0:00</span><span id="duration">0:00</span></div>
        <div class="controls">
          <button id="prev">⏮</button>
          <button id="play">▶</button>
          <button id="pause" style="display:none">⏸</button>
          <button id="next">⏭</button>
        </div>
      </div>
    </section>
    <footer>Foi isso, eu espero que você tenha gostado amor. Eu te amo muito</footer>
  </div>

  <script>
    // TELA DE SENHA
    document.getElementById("login").style.display="block";
    function formatDateInput(input){
      let digits=input.value.replace(/\D/g,'').slice(0,4);
      input.value=digits.length>2?digits.slice(0,2)+'/'+digits.slice(2):digits;
    }
    function handlePaste(e){
      e.preventDefault();
      const paste=(e.clipboardData||window.clipboardData).getData('text')||'';
      const digits=paste.replace(/\D/g,'').slice(0,4);
      e.target.value=digits.length>2?digits.slice(0,2)+'/'+digits.slice(2):digits;
    }
    function verificarSenha(){
      const senhaCorreta="08/10";
      const campo=document.getElementById("senha");
      const entrada=campo.value.trim();
      const mensagem=document.getElementById("mensagem");
      if(entrada===senhaCorreta){
        mensagem.textContent="";
        document.getElementById("login").style.display="none";
        document.getElementById("site").style.display="block";
        iniciarContador();
        initPlayer();
      }else{
        mensagem.textContent=entrada.length===0?"Cadê a senha?🤨":"Tenta de novo amor😘";
        campo.focus();
      }
    }

    // CONTADOR EM TEMPO REAL
    function iniciarContador(){
      const inicio=new Date("2024-10-08T00:00:00");
      function atualizar(){
        const agora=new Date();
        const diff=agora-inicio;
        const dias=Math.floor(diff/(1000*60*60*24));
        const horas=Math.floor((diff/(1000*60*60))%24);
        const minutos=Math.floor((diff/(1000*60))%60);
        const segundos=Math.floor((diff/1000)%60);
        document.getElementById("contador").innerText=`Estamos juntos há ${dias} dias, ${horas}h ${minutos}m ${segundos}s 💕`;
      }
      atualizar();
      setInterval(atualizar,1000);
    }

    // PLAYER COMPLETO (sem shuffle e repeat)
    function initPlayer(){
      const songs=[
        "addmusica/musicasite.mp3"
      ];
      let current=0;
      const audio=new Audio(songs[current]);
      const playBtn=document.getElementById("play");
      const pauseBtn=document.getElementById("pause");
      const nextBtn=document.getElementById("next");
      const prevBtn=document.getElementById("prev");
      const progressBar=document.getElementById("progress");
      const disk=document.getElementById("disk");
      const currentTimeElem=document.getElementById("current");
      const durationElem=document.getElementById("duration");

      function playSong(){audio.play();playBtn.style.display="none";pauseBtn.style.display="inline";disk.style.animation="spin 3s linear infinite";}
      function pauseSong(){audio.pause();playBtn.style.display="inline";pauseBtn.style.display="none";disk.style.animation="paused";}

      function nextSong(){current=(current+1)%songs.length;audio.src=songs[current];playSong();}
      function prevSong(){current=(current-1+songs.length)%songs.length;audio.src=songs[current];playSong();}

      playBtn.onclick=playSong;
      pauseBtn.onclick=pauseSong;
      nextBtn.onclick=nextSong;
      prevBtn.onclick=prevSong;

      audio.ontimeupdate=()=>{
        if(audio.duration){progressBar.style.width=((audio.currentTime/audio.duration)*100)+"%";}
        let cM=Math.floor(audio.currentTime/60),cS=Math.floor(audio.currentTime%60);
        let dM=Math.floor(audio.duration/60)||0,dS=Math.floor(audio.duration%60)||0;
        currentTimeElem.textContent=`${cM}:${cS.toString().padStart(2,'0')}`;
        durationElem.textContent=`${dM}:${dS.toString().padStart(2,'0')}`;
      }

      document.querySelector(".progress-container").onclick=(e)=>{
        const rect=e.target.getBoundingClientRect();
        const pct=(e.clientX-rect.left)/rect.width;
        audio.currentTime=pct*audio.duration;
      }

      audio.onended=()=>{nextSong();}
    }
  </script>
</body>
</html>
