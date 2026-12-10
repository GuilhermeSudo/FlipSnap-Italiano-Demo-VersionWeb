# FlipSnap Italiano · Versão Demo

Demo interativa de um app de flashcards para aprender italiano (PT ↔ IT), feita com HTML, CSS e JavaScript puros, sem frameworks, sem build e sem servidor.

**▶ Demo online:** 
https://guilhermesudo.github.io/FlipSnap-Italiano-Demo-VersionWeb
> Esta é uma **amostra de portfólio com 14 frases**. O app completo tem banco de conteúdo expandido, progressão contínua, modos extras e versão mobile.

## O que a demo mostra

- **Repetição espaçada** baseada no algoritmo FSRS: cada cartão volta no momento certo, e a sessão se adapta aos seus acertos e erros.
- **Recordação ativa com cronômetro:** você tenta lembrar antes de ver a resposta, e a velocidade influencia o agendamento.
- **Confirmação "Lembrou mesmo?"** com múltipla escolha, para evitar falsos positivos.
- **Reforço de memória:** animação com a retenção estimada de cada cartão.
- **Duas direções:** Italiano → Português e Português → Italiano.
- **Montar a frase palavra por palavra**, a cada 3 revisões do mesmo cartão, com reação do mascote.
- **Áudio** com arquivos gravados e fallback automático para a **Web Speech API**; se o navegador não tiver voz, a demo continua funcionando sem som.
- Mascotes, efeitos sonoros, música procedural e fundos animados em canvas.
- Selo "Versão Demo • Portfólio" e modal com os diferenciais do app completo.

## Como rodar

**Opção 1: arquivo único.** Abra `FlipSnap-Italiano-Demo.html` no navegador (duplo clique). Tudo (código, imagens e áudio) está embutido.

**Opção 2: projeto em pastas.** Abra `index.html`, ou rode um servidor local:

```bash
python3 -m http.server 8080
# acesse http://localhost:8080
```

## Publicar no GitHub Pages

1. Crie um repositório público e envie os arquivos (o `index.html` precisa ficar na raiz; se usar o arquivo único, renomeie-o para `index.html`).
2. Vá em **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Escolha a branch `main`, a pasta `/ (root)` e clique em **Save**.
4. Em alguns minutos o site estará em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

Os caminhos são relativos e o arquivo `.nojekyll` está incluído, então funciona em qualquer subpasta.

## Estrutura

```
index.html                  página única
assets/
  css/styles.css            estilos do app
  css/demo.css              selo "Versão Demo" e modal
  js/data.js                amostra: 14 frases, glossário e mascotes
  js/demo.js                camada de demonstração (dados iniciais, selo, modal, reinício)
  js/01-core-srs.js         utilitários, FSRS, agendador e seletor de cartas
  js/02-ui.js               voz, navegação, estatísticas e ajustes
  js/03-session.js          sessão de estudo e modos de exercício
  js/04-fx.js               sons (WebAudio), partículas e feedback
  js/05-extras.js           glossário e plano de revisão
  js/06-background.js       fundo animado em canvas
  js/07-music-splash.js     música procedural, revisão e tela de abertura
  js/08-recall.js           recordação ativa com cronômetro
  js/09-speech.js           áudio gravado + fallback Web Speech
  js/10-confirm.js          confirmação "Lembrou mesmo?" e inicialização
  img/                      mascotes e ícone (WebP)
  audio/                    14 áudios (MP3)
```

Os scripts são clássicos (sem módulos ES) e carregados em ordem, por isso a demo também funciona abrindo o arquivo direto do disco.

## Privacidade e limitações

- Nenhum dado é coletado, salvo ou enviado. Não há anúncios, analytics, cookies, chaves de API nem requisições externas.
- O progresso vive só na memória: ao recarregar a página, a demo recomeça. "Reiniciar a demonstração" (em Ajustes) faz o mesmo.
- Compatível com navegadores modernos (Chrome, Edge, Firefox e Safari). Áudio e Web Speech são opcionais.

## Tecnologias

HTML5 · CSS3 · JavaScript (ES2020) · Canvas · Web Audio API · Web Speech API · FSRS

---

*FlipSnap Italiano · by GuiSudo Development Inc*
