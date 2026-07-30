# surpresa-para-voce
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Uma surpresa para você 💙</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', 'Arial', sans-serif;
        }
        body {
            min-height: 100vh;
            background: linear-gradient(135deg, #0d0221, #1a0b2e, #2d1b4e, #4a2c6e);
            background-size: 400% 400%;
            animation: bgMove 15s ease infinite;
            color: white;
            overflow-x: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        @keyframes bgMove {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        .estrelas-container {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
        }
        .estrela {
            position: absolute;
            font-size: 24px;
            animation: flutuar 8s infinite ease-in-out;
            opacity: 0.7;
        }
        @keyframes flutuar {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            25% { transform: translateY(-20px) rotate(5deg); }
            50% { transform: translateY(-40px) rotate(0deg); }
            75% { transform: translateY(-20px) rotate(-5deg); }
        }
        .tela {
            position: absolute;
            width: 100%;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.8s ease, transform 0.8s ease;
            transform: translateY(20px);
            z-index: 1;
        }
        .tela.ativa {
            opacity: 1;
            pointer-events: auto;
            transform: translateY(0);
        }
        .caixa {
            background: rgba(20, 10, 40, 0.75);
            backdrop-filter: blur(15px);
            padding: 40px 30px;
            border-radius: 30px;
            max-width: 600px;
            width: 100%;
            box-shadow: 0 0 40px rgba(255, 105, 180, 0.3), 0 0 80px rgba(0, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.15);
            position: relative;
            z-index: 2;
        }
        h1 {
            color: #ffb6df;
            font-size: 2.2em;
            margin-bottom: 20px;
            text-shadow: 0 0 15px rgba(255, 105, 180, 0.6);
        }
        h2 {
            color: #ff9acb;
            margin: 15px 0;
            font-size: 1.6em;
        }
        p {
            font-size: 1.1em;
            line-height: 1.7;
            color: #e0d0f0;
            margin: 10px 0;
        }
        button {
            margin-top: 25px;
            padding: 14px 35px;
            border: none;
            border-radius: 30px;
            background: linear-gradient(135deg, #ff6fa5, #c44dff);
            color: white;
            font-size: 1.1em;
            font-weight: bold;
            cursor: pointer;
            transition: 0.3s;
            box-shadow: 0 4px 15px rgba(255, 105, 180, 0.5);
            letter-spacing: 1px;
        }
        button:hover {
            transform: scale(1.08);
            box-shadow: 0 6px 25px rgba(255, 105, 180, 0.8);
            background: linear-gradient(135deg, #ff85b3, #d460ff);
        }
        /* Fotos */
        .galeria {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            justify-content: center;
            margin: 25px 0;
        }
        .foto-item {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 10px;
            width: 160px;
            transition: 0.3s;
            border: 2px solid rgba(255, 255, 255, 0.2);
        }
        .foto-item:hover {
            transform: scale(1.05);
            border-color: #ff6fa5;
            box-shadow: 0 0 20px rgba(255, 105, 180, 0.4);
        }
        .foto-item img {
            width: 100%;
            height: 140px;
            object-fit: cover;
            border-radius: 12px;
            background: #2a1a3a;
        }
        .foto-item .legenda {
            color: #ffb6df;
            margin-top: 8px;
            font-size: 0.9em;
        }
        /* RPG Romântico */
        #tela4 .caixa {
            background: rgba(20, 10, 40, 0.8);
            border: 1px solid rgba(255, 105, 180, 0.5);
            box-shadow: 0 0 30px rgba(255, 20, 147, 0.4), 0 0 60px rgba(180, 0, 255, 0.2);
            color: #f0e0ff;
        }
        #tela4 h2 {
            color: #ff9acb;
            text-shadow: 0 0 12px #ff69b4;
        }
        .ficha-romantica {
            text-align: left;
            font-family: 'Georgia', 'Times New Roman', serif;
            background: rgba(0, 0, 0, 0.4);
            border-radius: 20px;
            padding: 25px;
            margin: 20px 0;
            border: 1px solid rgba(255, 182, 193, 0.4);
            box-shadow: 0 0 15px rgba(255, 105, 180, 0.3);
            color: #e8d5f5;
        }
        .ficha-romantica .stat {
            display: flex;
            justify-content: space-between;
            margin: 12px 0 5px;
            font-weight: bold;
            font-size: 1.1em;
            color: #ffc0cb;
        }
        .barra {
            background: #2a1a3a;
            height: 12px;
            border-radius: 10px;
            margin-bottom: 20px;
            overflow: hidden;
            box-shadow: inset 0 1px 4px rgba(0,0,0,0.5);
        }
        .barra-preenchida {
            height: 100%;
            border-radius: 10px;
            background: linear-gradient(90deg, #ff69b4, #c44dff);
            box-shadow: 0 0 12px #ff69b4;
        }
        .icone-rpg {
            font-size: 1.3em;
            margin-right: 5px;
        }
        /* Terminal */
        .terminal {
            background: #0a0a0a;
            border: 2px solid #0f0;
            border-radius: 15px;
            padding: 20px;
            font-family: 'Courier New', monospace;
            color: #0f0;
            text-align: left;
            margin: 20px 0;
            box-shadow: 0 0 20px rgba(0, 255, 0, 0.3);
            font-size: 0.95em;
            min-height: 80px;
            white-space: pre-wrap;
        }
        .cursor {
            animation: blink 1s infinite;
            font-weight: bold;
        }
        @keyframes blink {
            50% { opacity: 0; }
        }
        /* Músicas */
        #tela6 .caixa {
            background: rgba(20, 10, 40, 0.8);
            border: 1px solid rgba(255, 105, 180, 0.5);
            box-shadow: 0 0 30px rgba(255, 20, 147, 0.4), 0 0 60px rgba(180, 0, 255, 0.2);
        }
        .musicas-lista {
            list-style: none;
            padding: 0;
        }
        .musicas-lista li {
            margin: 15px 0;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 15px;
            flex-wrap: wrap;
        }
        .titulo-musica {
            color: #ffb6df;
            font-weight: bold;
            font-size: 1.1em;
        }
        .btn-tocar {
            background: #ff6fa5;
            color: white;
            border: none;
            padding: 8px 20px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 0.9em;
            transition: 0.3s;
            box-shadow: 0 0 10px rgba(255, 105, 180, 0.4);
        }
        .btn-tocar:hover {
            background: #ff85b3;
            transform: scale(1.05);
        }
        #player-container {
            background: rgba(0,0,0,0.5);
            padding: 15px;
            border-radius: 20px;
            border: 1px solid rgba(255,255,255,0.2);
            margin-top: 20px;
        }
        /* Partículas */
        .particula {
            position: fixed;
            pointer-events: none;
            font-size: 30px;
            animation: subir 10s linear infinite;
            z-index: 0;
            opacity: 0.5;
        }
        @keyframes subir {
            0% { bottom: -50px; opacity: 0; }
            10% { opacity: 0.7; }
            90% { opacity: 0.7; }
            100% { bottom: 110%; opacity: 0; }
        }
    </style>
</head>
<body>

<div class="estrelas-container">
    <span class="estrela" style="left:5%; top:10%; animation-delay:0s;">✨</span>
    <span class="estrela" style="left:15%; top:60%; animation-delay:1s;">⭐</span>
    <span class="estrela" style="left:25%; top:30%; animation-delay:2s;">✨</span>
    <span class="estrela" style="left:40%; top:80%; animation-delay:0.5s;">🌟</span>
    <span class="estrela" style="left:55%; top:15%; animation-delay:3s;">✨</span>
    <span class="estrela" style="left:70%; top:70%; animation-delay:1.5s;">⭐</span>
    <span class="estrela" style="left:85%; top:40%; animation-delay:2.5s;">✨</span>
    <span class="estrela" style="left:92%; top:85%; animation-delay:0.8s;">🌟</span>
    <span class="estrela" style="left:10%; top:90%; animation-delay:3.5s;">✨</span>
    <span class="estrela" style="left:50%; top:50%; animation-delay:4s;">💫</span>
</div>

<div id="particulas"></div>

<!-- TELA 1 -->
<section class="tela ativa" id="tela1">
    <div class="caixa">
        <h1>💙 Tenho uma surpresa</h1>
        <p>Preparei um pequeno universo feito especialmente para você.</p>
        <button onclick="proximaTela(2)">Começar ✨</button>
    </div>
</section>

<!-- TELA 2 -->
<section class="tela" id="tela2">
    <div class="caixa">
        <h2>💌 Antes de qualquer coisa...</h2>
        <p>Eu queria que você soubesse que você se tornou alguém muito especial para mim.</p>
        <p>Cada conversa, cada risada, cada momento... fez diferença.</p>
        <button onclick="proximaTela(3)">Continuar 📸</button>
    </div>
</section>

<!-- TELA 3 - Fotos -->
<section class="tela" id="tela3">
    <div class="caixa">
        <h2>📸 Nossa história</h2>
        <div class="galeria">
            <div class="foto-item">
                <img src="C:\Users\lobar\OneDrive\Documentos\html pessoal\WhatsApp Image 2026-07-30 at 13.36.00.jpeg" alt="Momento 1">
                <div class="legenda">Momento especial ✨</div>
            </div>
            <div class="foto-item">
                <img src="C:\Users\lobar\OneDrive\Documentos\html pessoal\WhatsApp Image 2026-07-30 at 13.25.56.jpeg"" alt="Momento 2">
                <div class="legenda">Outro dia lindo 💗</div>
            </div>
            <div class="foto-item">
                <img src="C:\Users\lobar\OneDrive\Documentos\html pessoal\WhatsApp Image 2026-07-30 at 13.25.54.jpeg" alt="Momento 3">
                <div class="legenda">Sempre com você 🌸</div>
            </div>
        </div>
        <button onclick="proximaTela(4)">Próximo 💗</button>
    </div>
</section>

<!-- TELA 4 - RPG Romântico -->
<section class="tela" id="tela4">
    <div class="caixa">
        <h2>💗 Ficha da Pessoa Especial</h2>
        <div class="ficha-romantica">
            <p><strong>🌸 Nome:</strong> <span style="color:#ff9acb;">Minha pessoa favorita</span></p>
            <p><strong>🎀 Classe:</strong> <span style="color:#ff85b3;">Encantador de Corações</span></p>
            <p><strong>✨ Nível de Afeto:</strong> Ilimitado</p>

            <div class="stat"><span><span class="icone-rpg">💖</span> Carinho</span><span>MAX</span></div>
            <div class="barra"><div class="barra-preenchida" style="width:100%;"></div></div>

            <div class="stat"><span><span class="icone-rpg">🛡️</span> Lealdade</span><span>100%</span></div>
            <div class="barra"><div class="barra-preenchida" style="width:100%;"></div></div>

            <div class="stat"><span><span class="icone-rpg">😂</span> Risadas Compartilhadas</span><span>+9999</span></div>
            <div class="barra"><div class="barra-preenchida" style="width:100%;"></div></div>

            <p><strong>🎁 Itens Especiais:</strong></p>
            <ul style="list-style:none; padding:0; color:#dcc0f0;">
                <li>💌 Carta secreta (ainda não entregue)</li>
                <li>📸 Álbum de memórias</li>
                <li>🌙 Promessa de muitos momentos juntos</li>
            </ul>

            <p style="font-style:italic; text-align:center; margin-top:15px; color:#c58fdb;">
                "Você é a melhor quest que a vida me deu."
            </p>
        </div>
        <button onclick="proximaTela(5)">Continuar ✨</button>
    </div>
</section>

<!-- TELA 5 - Próxima fase + reflexão -->
<section class="tela" id="tela5">
    <div class="caixa">
        <h2>✨ Próxima fase desbloqueada</h2>

        <div class="terminal" id="terminal-fase">
            <span id="fase-texto"></span><span class="cursor">_</span>
        </div>

        <h2>💙 Uma coisa que eu percebi...</h2>
        <p>Quanto mais eu conheço você, mais eu percebo que existe um mundo inteiro aí dentro.</p>
        <p>Um mundo cheio de histórias, ideias, sonhos e pequenas coisas que fazem você ser quem é.</p>
        <p>E eu quis guardar um espaço especial para algumas dessas coisas que fazem parte de você.</p>

        <button onclick="proximaTela(6)">Ver seu universo ✨</button>
    </div>
</section>

<!-- TELA 6 - Músicas com player -->
<section class="tela" id="tela6">
    <div class="caixa">
        <h2>🎵 Músicas que lembram você</h2>
        <p>Escute aqui mesmo:</p>
        <ul class="musicas-lista">
            <li>
                <span class="titulo-musica">🎧 Música 1</span>
                <button class="btn-tocar" onclick="tocarMusica('w48wLwkq9HI', this)">▶ Tocar</button>
            </li>
            <li>
                <span class="titulo-musica">🎧 Música 2</span>
                <button class="btn-tocar" onclick="tocarMusica('u6ten8pFDTM', this)">▶ Tocar</button>
            </li>
            <li>
                <span class="titulo-musica">🎧 Música 3</span>
                <button class="btn-tocar" onclick="tocarMusica('Adf7Do4Uj04', this)">▶ Tocar</button>
            </li>
        </ul>
        <div id="player-container" style="display:none;">
            <iframe id="player-frame" width="100%" height="200" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>
            <button onclick="fecharPlayer()" style="margin-top:10px;">Fechar player ✕</button>
        </div>
        <button onclick="proximaTela(7)">Último 💌</button>
    </div>
</section>

<!-- TELA 7 - Carta final -->
<section class="tela" id="tela7">
    <div class="caixa">
        <h2>💗 Para você</h2>
        <p>Eu não fiz isso para pedir nada.</p>
        <p>Fiz porque queria demonstrar o quanto gosto de ter você na minha vida.</p>
        <p>Obrigado por cada conversa, cada risada e cada momento.</p>
        <p>Você é realmente especial. 💙</p>
        <p style="font-size:1.5em; margin-top:20px;">✨ Obrigado por existir ✨</p>
        <button onclick="reiniciar()">Recomeçar 🌙</button>
    </div>
</section>

<script>
    function proximaTela(numero) {
        const telas = document.querySelectorAll('.tela');
        telas.forEach(t => t.classList.remove('ativa'));
        const proxima = document.getElementById('tela' + numero);
        if (proxima) {
            proxima.classList.add('ativa');
            window.scrollTo({ top: 0, behavior: 'smooth' });
            if (numero === 5) {
                iniciarDigitacaoFase();
            }
        }
    }

    function reiniciar() {
        const telas = document.querySelectorAll('.tela');
        telas.forEach(t => t.classList.remove('ativa'));
        document.getElementById('tela1').classList.add('ativa');
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // Digitação da Tela 5
    const linhasFase = [
        "> Analisando memórias...",
        "> Identificando interesses...",
        "> Criando uma área especial...",
        "> Universo dele carregado com sucesso ❤️"
    ];

    let intervaloFase = null;

    function iniciarDigitacaoFase() {
        const textoEl = document.getElementById('fase-texto');
        if (!textoEl) return;
        if (intervaloFase) clearInterval(intervaloFase);
        textoEl.innerHTML = '';

        let linhaAtual = 0;
        let charAtual = 0;
        const velocidade = 40;

        intervaloFase = setInterval(() => {
            if (linhaAtual >= linhasFase.length) {
                clearInterval(intervaloFase);
                return;
            }
            const linha = linhasFase[linhaAtual];
            if (charAtual < linha.length) {
                textoEl.innerHTML += linha.charAt(charAtual);
                charAtual++;
            } else {
                textoEl.innerHTML += '<br>';
                linhaAtual++;
                charAtual = 0;
            }
        }, velocidade);
    }

    // Player de música
    function tocarMusica(videoId, botao) {
        const container = document.getElementById('player-container');
        const iframe = document.getElementById('player-frame');
        iframe.src = `https://www.youtube.com/embed/${videoId}?autoplay=1&rel=0`;
        container.style.display = 'block';
        container.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
    }

    function fecharPlayer() {
        const container = document.getElementById('player-container');
        const iframe = document.getElementById('player-frame');
        iframe.src = '';
        container.style.display = 'none';
    }

    // Partículas
    function criarParticula() {
        const container = document.getElementById('particulas');
        const emojis = ['💗', '🌸', '✨', '💙', '⭐', '💌', '🦋'];
        const span = document.createElement('span');
        span.className = 'particula';
        span.textContent = emojis[Math.floor(Math.random() * emojis.length)];
        span.style.left = Math.random() * 100 + '%';
        span.style.animationDuration = (Math.random() * 10 + 8) + 's';
        span.style.fontSize = (Math.random() * 20 + 20) + 'px';
        container.appendChild(span);
        setTimeout(() => span.remove(), 18000);
    }

    setInterval(criarParticula, 1500);
    for (let i = 0; i < 8; i++) {
        setTimeout(criarParticula, i * 400);
    }
</script>

</body>
</html>
