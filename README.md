# AIzaSyACoXp1AQw-SQUVJy6S8lWgCrsoolYMOF4
Cofre de CHATS
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AION Vault - Inteligência Centralizada</title>
    <style>
        :root { --bg: #0f0f0f; --card: #1a1a1a; --text: #f0f0f0; --accent: #0084ff; }
        body { font-family: 'Segoe UI', sans-serif; background: var(--bg); color: var(--text); padding: 20px; }
        .header { text-align: center; border-bottom: 2px solid var(--accent); padding-bottom: 20px; margin-bottom: 30px; }
        
        .controls { background: var(--card); padding: 20px; border-radius: 12px; display: flex; gap: 10px; flex-wrap: wrap; justify-content: center; margin-bottom: 30px; }
        input, select { padding: 12px; border-radius: 6px; border: 1px solid #333; background: #222; color: white; }
        
        .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)); gap: 25px; }
        .tema-card { background: var(--card); border-radius: 15px; padding: 20px; border-top: 10px solid #ccc; transition: 0.3s; }
        .tema-card:hover { transform: translateY(-5px); box-shadow: 0 10px 20px rgba(0,0,0,0.5); }
        
        .assunto-item { background: #252525; margin: 8px 0; padding: 10px; border-radius: 6px; border-left: 4px solid var(--accent); font-size: 0.95em; line-height: 1.4; }
        
        .btn-main { background: var(--accent); color: white; border: none; padding: 10px 20px; border-radius: 6px; cursor: pointer; font-weight: bold; }
        .btn-ia { background: #6200ea; color: white; border: none; padding: 8px; border-radius: 4px; cursor: pointer; width: 100%; margin-top: 10px; font-weight: bold; }
        .loading { font-size: 0.8em; color: #aaa; font-style: italic; }
    </style>
</head>
<body>

    <div class="header">
        <h1>🔐 AION Vault</h1>
        <p>Holding de Tecnologia - Gestão de Conhecimento</p>
    </div>

    <div class="controls">
        <input type="text" id="temaInput" placeholder="Novo Tema (ex: Genética)">
        <select id="corInput">
            <option value="#ff4d4d">Vermelho</option>
            <option value="#4da6ff">Azul</option>
            <option value="#00ff88">Verde AION</option>
            <option value="#ffcc00">Amarelo</option>
            <option value="#cc66ff">Roxo</option>
        </select>
        <button class="btn-main" onclick="adicionarTema()">Criar Tema</button>
    </div>

    <div id="containerTemas" class="grid"></div>

    <script>
        // --- CONFIGURAÇÃO DA SUA CHAVE ---
        const MINHA_CHAVE = "AIzaSyACoXp1AQw-SQUVJy6S8lWgCrsoolYMOF4";
        // ---------------------------------

        let baseDados = JSON.parse(localStorage.getItem('aion_vault_v2')) || [];

        function salvar() {
            localStorage.setItem('aion_vault_v2', JSON.stringify(baseDados));
            renderizar();
        }

        function adicionarTema() {
            const nome = document.getElementById('temaInput').value;
            const cor = document.getElementById('corInput').value;
            if (!nome) return;
            baseDados.push({ id: Date.now(), nome: nome, cor: cor, assuntos: [] });
            document.getElementById('temaInput').value = '';
            salvar();
        }

        async function gerarComIA(temaId, nomeTema) {
            const btn = event.target;
            const originalText = btn.innerText;
            btn.innerText = "Consultando Cérebro IA...";
            btn.disabled = true;

            try {
                const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=${MINHA_CHAVE}`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({
                        contents: [{ parts: [{ text: `Dê uma ideia de assunto específico e interessante sobre o tema "${nomeTema}" para um curso ou post de tecnologia. Seja breve (máximo 15 palavras).` }] }]
                    })
                });

                const data = await response.json();
                const sugestao = data.candidates[0].content.parts[0].text;
                
                const tema = baseDados.find(t => t.id === temaId);
                tema.assuntos.push("🤖 IA: " + sugestao);
                salvar();
            } catch (error) {
                alert("Erro na conexão! Verifique se sua chave API está ativa.");
            } finally {
                btn.innerText = originalText;
                btn.disabled = false;
            }
        }

        function renderizar() {
            const container = document.getElementById('containerTemas');
            container.innerHTML = '';
            baseDados.forEach(tema => {
                const card = document.createElement('div');
                card.className = 'tema-card';
                card.style.borderColor = tema.cor;
                card.innerHTML = `
                    <h3 style="margin:0 0 15px 0">${tema.nome}</h3>
                    <div id="lista-${tema.id}">
                        ${tema.assuntos.map(a => `<div class="assunto-item">${a}</div>`).join('')}
                    </div>
                    <button class="btn-ia" onclick="gerarComIA(${tema.id}, '${tema.nome}')">✨ IA: Sugerir Assunto</button>
                `;
                container.appendChild(card);
            });
        }

        renderizar();
    </script>
</body>
</html>
