# Mesa de Jogos

Jogos de mesa multiplayer 3D que rodam direto no navegador, sem instalar nada e sem servidor próprio.

## Jogos

- **Palavras** — jogo de palavras em português, com tempo, letras e erros limitados.
- **Banco Imobiliário** (tabuleiro *Master Imobiliário*) — tabuleiro 3D de 40 casas na edição de valores altos (R$ 1.958.000 em notas pra cada um), com compra de propriedades, casas, companhias (dados × R$ 50 mil / 40 mil), prisão e falência. O **Banco Master** é um predinho no meio do tabuleiro: as notas do Banco saem e chegam nele. Devendo, aparece uma caixa pra vender casas, empresas ou terrenos ao Banco Master; tem visão em primeira pessoa e um brilho nas suas propriedades. As notas e as cartas de cada jogador ficam na mesa, e o dinheiro voa de um monte pro outro nos pagamentos.
  - Prisão: 3 tentativas de tirar dados iguais; errou as 3, sai na 4ª vez.
  - Taxa de Lucro: quem para lá **recebe** R$ 100.000 do Banco Master (o Imposto de Renda continua cobrando R$ 200.000).
  - Acordo pela dívida de aluguel: dá pra oferecer terrenos (as casas vão junto), empresas e dinheiro.
  - Faliu devendo aluguel? O Banco Master vende tudo do falido e repassa o que der (até o valor da dívida) pro dono do terreno; o que faltar ninguém cobre.
  - Bots nos acordos (escolhido na criação da sala): 🧠 Estratégico (pensa em fechar grupo, terreno onde cai muita gente, empresa boa, quem está ganhando e se o devedor vai falir), 🧠🤝 Misto (pensa igual ao estratégico, mas aceita um pouco mais fácil), 🤝 Camarada (aceita mais fácil) ou 🧱 Exigente (só aceita se cobrir a dívida). Os bots também propõem acordos quando devem.
- **Uno** — partida de cartas.
- **Poker** — Texas Hold'em sem limite, de 2 a 8 jogadores: fichas, blinds que dobram com o tempo, all-in e side pots. Os bots calculam a chance de ganhar a mão.
- **Dama** — dama brasileira: captura obrigatória (você escolhe qual, sem lei da maioria), homens capturam para trás e dama voadora.
- **Xadrez** — regras completas: xeque, xeque-mate, roque, en passant, promoção e empates (afogamento, repetição, 50 lances, material insuficiente).
- **Batalha Naval** — cada um posiciona sua frota em segredo e atira no mar do outro (opção de atirar de novo ao acertar).

**Bots:** o dono da mesa pode adicionar bots (🤖 + Bot no lobby) em todos os jogos menos Palavras, com nível Fácil, Médio ou Difícil. Os bots rodam no PC do dono. O botão **🤖 Jogar só com bots** cria uma mesa só no aparelho, sem precisar de internet.

## 📱 APK (Android)

A cada push que mexe no jogo, o GitHub Actions gera o APK e publica em **[Releases → apk](https://github.com/stewartzz/mesa-de-jogos/releases/tag/apk)** (`MesaDeJogos.apk`). No celular: baixe, abra e permita "instalar apps desconhecidos". O app é o mesmo `index.html` dentro de uma WebView em tela cheia; funciona offline com os bots e online pra jogar com amigos. O código do app fica em `android/` (assinado sempre com a mesma chave `android/mesa.keystore`, então o APK novo atualiza o antigo).

Dama, Xadrez e Batalha Naval são para 2 jogadores; os demais da mesa assistem.

Tem chat da mesa (botão 💬) para jogadores e espectadores.

**⏸️ Pausa:** o dono da mesa pausa a partida (botão ⏸️ no canto de baixo), online ou contra bots. Os relógios do jogo (vez, bots, timers) param até ele continuar. Numa mesa só com bots, a partida pausa sozinha quando você sai do app ou da aba.

**💾 Partida salva:** quem é dono da mesa tem a partida salva no aparelho o tempo todo. Se a aba fechar ou o celular matar o app, aparece **▶️ Continuar partida** no menu e ela volta de onde parou (pausada). Numa mesa online, os amigos entram de novo com o mesmo código em até 2 minutos.

**🔠 Tamanho da HUD:** no ⚙️ Menu dá pra escolher o tamanho das caixinhas e popups dos jogos (60% a 130%; o chat não muda). No automático fica 100% no PC e 80% no celular.

Também dá para personalizar seu personagem (roupas, chapéu, cores, peça do tabuleiro).

## Como jogar

1. Abra o `index.html` no navegador. O ideal é servir a pasta por HTTP, porque o jogo carrega o `palavras.txt` com `fetch`:

   ```bash
   python -m http.server 8000
   ```

   Depois acesse `http://localhost:8000`.

2. Crie uma sala e compartilhe o código com os amigos, ou entre numa sala com o código de alguém.

A conexão é peer-to-peer (PeerJS), então não há backend para manter. Se a rede bloquear a conexão direta (Wi-Fi com isolamento entre aparelhos, roteador sem hairpin NAT, rede corporativa), o jogo passa sozinho a trocar as mensagens por um servidor MQTT público (HiveMQ, EMQX ou Mosquitto).

## Tecnologias

- [Three.js](https://threejs.org/) (r128) para o 3D
- [PeerJS](https://peerjs.com/) para o multiplayer
- HTML, CSS e JavaScript puros, tudo em um único `index.html`

## Arquivos

- `index.html` — o jogo inteiro
- `three.min.js` — Three.js r128 (local, pra funcionar offline; se faltar, carrega do CDN)
- `android/` — app Android (WebView) e `.github/workflows/apk.yml` — gera o APK
- `palavras.txt` — lista de palavras em português (~637 mil) usada no jogo de palavras
