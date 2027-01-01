Manual de Uso — Legenda Bilíngue Live (v69)

Importante: Abra o overlay via https:// (GitHub Pages) ou http://localhost (evite abrir direto por file://). Isso garante que o microfone mantenha a permissão e que o YouTube / YouTube Music recebam o cabeçalho Referer correto, evitando o erro 153.

1. Preparação e Configuração Rápida

Abrir controles: Clique em ⚙️ Controles (F2) no canto superior direito ou pressione F2 (ou Ctrl + Alt + C).

Conexão com o TikFinity: Confira a WebSocket URL (padrão ws://localhost:21213/), clique em Reconectar WS e aguarde o indicador ficar verde/online.

Aparência: Ajuste cor da fonte, modelo da fonte, opacidade/cor do fundo dos painéis e tamanho da fonte (sincronizado ou independente para Chat e Microfone, de 12px até 150px).

Mídias de fundo: Adicione imagem ou vídeo (arquivo local ou URL) com controle de escala, ajuste (cover/contain), opacidade, som e volume para Tela Toda, Painel Chat e Painel Microfone.

Atalhos de teclado:

F2: abrir/fechar o painel de configurações.

F4: pular a leitura de voz (TTS) atual.

Alt + ← / Alt + →: voltar / avançar música na playlist.

↑ / ↓ (com o painel aberto): reordenar a música selecionada na fila.

2. Como Usar o Tradutor (Chat e Microfone)

Chat ao vivo (painel superior): traduz mensagens recebidas pelo WebSocket (EN → PT + ES e demais idiomas estrangeiros → PT + EN), exibindo avatar, texto original e traduções em fila.

Saudações: com Cumprimentar ao entrar ativo, o overlay lê uma saudação na fila de voz. Durante músicas, ela entra na fila e a letra retorna ao painel ao final.

Dicionário da live: use a caixa de glossário no formato termo => tradução (um por linha) para gírias ou expressões específicas.

Microfone: clique em 🎤 Ligar Mic (ou marque Ligar mic ao abrir) e ajuste Espera da frase do mic (0.5s a 4.0s) para não cortar frases longas.

Seleção de idiomas: em Outras línguas na fala, marque apenas os idiomas que deseja ver na tela. Essa mesma seleção é respeitada tanto no diálogo normal quanto na música/karaokê.

3. Comandos de Voz — Trocar de Língua e Falar em Outro Idioma

Diga a frase completa de uma vez e aguarde o tempo de Espera da frase do mic. Os comandos funcionam em PT, EN, ES, FR, DE, IT, RU, ZH, AR, JA e KO.

3.1. Mudar o idioma que o microfone está ouvindo (você falar em outra língua)

Português: "falar em inglês", "falar em espanhol", "falar em japonês", "falar francês", "falar alemão", "falar italiano", "falar coreano", "falar russo", "falar chinês", "falar árabe", "falar português" (ou curto: "falar inglês").

Outros idiomas: speak english, speaking in spanish, hablar en francés, parler allemand, sprechen auf italienisch, parlare in russo, говорить на китайском, 说日语, التحدث بالعربية, 日本語で話す, 英語で話す.

3.2. Trocar o idioma de saída / resposta para o chat (legenda + voz)

Ativar troca: "trocar para alemão", "trocar para o áudio de francês", "trocar para a voz de japonês", "trocar para a língua inglesa".

Desligar troca: "trocar para desligado", "desligar o áudio", "áudio desligado".

Nota: se o idioma de troca já estiver aparecendo na tela, o overlay não cria uma linha duplicada — ele apenas destaca/pisca na linha existente.

3.3. Adicionar ou remover legendas na tela

Adicionar legenda: "coloque legenda em francês", "adicione legenda de coreano", "ativa russo" (e equivalentes em EN/ES/FR/DE/IT/RU/ZH/AR).

Remover legenda: "tirar legenda de francês", "remova legenda em russo", "desativa chinês".

Comandos de voz confirmados na v95Idioma do microfone (fala): "falar em [idioma]", "speak in [idioma]", "hablar en [idioma]", "parler en [idioma]", "sprechen auf [idioma]", "parlare in [idioma]" (ou formas curtas como "falar inglês").Adicionar legenda extra: "coloque", "adicione", "ative", "mostre" + nome do idioma (também em EN/ES/FR/DE/IT/RU/ZH/AR).Remover legenda extra: "tirar", "remova", "desative", "oculte" + nome do idioma.Trocar voz/áudio fixo (6ª linha): "trocar para [idioma]".Desligar áudio/fala: "trocar para desligado", "desligar o áudio/fala/voz", "áudio desligado".Mutar / desmutar microfone: "mutar microfone" / "mute mic" e "desmutar microfone" / "unmute mic".Playlist (ligar/desligar): "ligar playlist" / "desligar playlist" (e equivalentes com música).Tocar / pausar música: "tocar música" / "pausar música" (e equivalentes com playlist).Trocar faixa: "próxima música" / "pular música" e "voltar música" / "música anterior".Karaokê: "modo karaokê" / "ativar karaokê" e "desativar karaokê" / "sair do karaokê".Rádio online: "tocar rádio" (detecta pop, rock, k-pop, eletrônico, lo-fi, sorocaba, internacional, nacional) e "parar rádio" / "desligar rádio".Bonecos stickman: "ativar bonecos" / "mostrar bonecos" e "desativar bonecos" / "esconder bonecos".Brincadeira (2 min / 15 min): "pausar brincadeira" / "parar brincadeira" e "retomar brincadeira" / "continuar brincadeira".Comandos via chat (TikFinity) ligados ao tradutorTradução em carta 3D: "como fala [palavra] em [idioma]", "traduza [palavra] para [idioma]" (e duelo com "e/ou/vs/x [idioma]", respeitando cooldown de 12s).Rádio pelo chat: "tocar rádio [estilo]" e "parar rádio" (cooldown de 15s).Atalhos e operação rápidaAbra em HTTPS (GitHub Pages) ou localhost e clique em 🎤 Ligar Mic (se o navegador bloquear a permissão, o status muda para Permissão negada no navegador).Use F2 para abrir/fechar controles, F4 para pular a voz atual do TTS, F8 para alternar a brincadeira e Alt + ← / → para trocar faixa na playlist.Verificação: ao falar um comando, confira o toast no topo (#cmdToast) ou a mudança no seletor/badge correspondente (#micStatusBadge, #chatLangBadge, #queueBadge).Detalhes de atenção nessa v95Idiomas suportados no mapa: pt, en, es, ja, fr, de, it, ko, ru, zh-CN, ar, th, hi, id, vi, nl, uk, fil, ms, bn, ur, ta, te, tr, fa, ro, pl, el, sv.

3.4. Controle do microfone

Silenciar: "mutar microfone", "mutar mic", "silenciar microfone", "mute mic".

Reativar: "desmutar microfone", "desmutar mic", "ativar microfone", "unmute mic".

4. Playlist Unificada (Arquivos Locais + YouTube / YouTube Music)

As músicas locais e as URLs do YouTube / YouTube Music ficam em uma fila unificada em ordem:

4.1. Como carregar músicas e legendas

Pasta local (Música + Legenda): selecione uma pasta com áudios (.mp3, .wav, .ogg, .m4a, etc.) e legendas (.srt ou .txt) com o mesmo nome. Você também pode anexar legendas individualmente com +SRT/TXT.

Playlist de URL (YouTube / YouTube Music):

Avulsa: cole uma URL no campo e clique em + Adicionar.

Em lote: cole um texto inteiro do Bloco de Notas / Word com várias URLs misturadas e clique em 📥 Ler URLs do Texto.

Capa no chat: a capa aparece quadrada no painel superior (#chatPanel), com o controle Tamanho da capa (URL/Chat) de 28px a 220px.

Fallback externo: se alguma faixa bloquear reprodução embarcada (erro 150/101), clique em ↗️ YT para abri-la direto no YouTube / YouTube Music.

4.2. Painel de música e Modo Karaokê

Painel superior de música: exibe o título da faixa, botões ⏮️ / ▶️ / ⏭️, barra de tempo arrastável, cronômetro e controles de velocidade (-0.1x, 1.0x, +0.1x e Reset).

Ajuste de tempo da legenda: botões manuais de -1.0s a +1.0s para sincronizar a letra com o vocal.

Regras de áudio: a música pausa automaticamente ao receber mensagem do chat ou entrada de espectador e retoma ao fim da fila de voz (TTS).

Modo Karaokê: exibe a letra no painel superior de chat com contorno amarelo e acompanhamento palavra por palavra conforme o tempo do arquivo .srt, traduzindo apenas nos idiomas marcados nas caixinhas.

4.3. Comandos de voz da playlist e karaokê

Ligar / ativar playlist ou música: "ligar playlist", "ligar música", "ativar playlist", "tocar playlist", "continuar música", "play music", "resume music".

Desligar / pausar playlist ou música: "desligar playlist", "desligar música", "pausar música", "parar música", "pause music", "stop music".

Avançar faixa: "próxima música", "música próxima", "pular música", "next song", "skip song".

Voltar faixa: "voltar música", "música voltar", "música anterior", "previous song", "back song".

Karaokê: "modo karaokê" / "ativar karaokê" / "tocar karaokê" para ligar; "desativar karaokê" / "desligar karaokê" para sair.

4.4. Exemplos multilíngues para playlist

Espanhol: reproducir música, detener música, siguiente canción, canción anterior, silenciar micrófono.

Francês: jouer la musique, arrêter la musique, chanson suivante, chanson précédente, couper le micro.

Alemão: musik abspielen, musik pause, nächster song, vorheriger song, mikrofon stumm.

Italiano: riproduci musica, ferma musica, prossima canzone, canzone precedente, disattiva microfono.

Russo / Chinês / Árabe / Japonês / Coreano: следующая песня, 下一首歌, الأغنية التالية, 次の曲, 다음 곡 (e equivalentes para voltar, tocar, pausar, karaokê e microfone).
