# Mesa de Jogos

Jogos de mesa multiplayer 3D que rodam direto no navegador, sem instalar nada e sem servidor próprio.

## Jogos

- **Palavras** — jogo de palavras em português, com tempo, letras e erros limitados.
- **Banco Imobiliário** — tabuleiro 3D de 40 casas na edição de valores altos (R$ 1.958.000 em notas pra cada um), com compra de propriedades, casas, companhias (dados × R$ 50 mil / 40 mil), prisão e falência. Devendo, aparece uma caixa pra vender casas, empresas ou terrenos ao Banco; tem visão em primeira pessoa e um brilho nas suas propriedades. As notas e as cartas de cada jogador ficam na mesa, e o dinheiro voa de um monte pro outro nos pagamentos.
- **Uno** — partida de cartas.
- **Dama** — dama brasileira: captura obrigatória (você escolhe qual, sem lei da maioria), homens capturam para trás e dama voadora.
- **Xadrez** — regras completas: xeque, xeque-mate, roque, en passant, promoção e empates (afogamento, repetição, 50 lances, material insuficiente).
- **Batalha Naval** — cada um posiciona sua frota em segredo e atira no mar do outro (opção de atirar de novo ao acertar).

**Bots:** o dono da mesa pode adicionar bots (🤖 + Bot no lobby) em todos os jogos menos Palavras, com nível Fácil, Médio ou Difícil. Os bots rodam no PC do dono.

Dama, Xadrez e Batalha Naval são para 2 jogadores; os demais da mesa assistem.

Tem chat da mesa (botão 💬) para jogadores e espectadores.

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
- `palavras.txt` — lista de palavras em português (~637 mil) usada no jogo de palavras
