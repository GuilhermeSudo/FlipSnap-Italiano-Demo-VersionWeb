# FlipSnap Italiano · Lançamento nas lojas (documento interno)

> **Não publique este arquivo no repositório público da demo.** Ele é só para você.

## 1. Estado atual

| Item | Situação |
|---|---|
| App Android (WebView) | Projeto pronto (`FlipSnap-Italiano-APK-projeto.zip`), **ainda não compilado nem testado em aparelho real** |
| Google Play | Falta conta, textos, imagens, política de privacidade e testes (checklist abaixo) |
| App Store (iOS) | Não iniciado: exige Mac, conta Apple paga e um empacotador (ex.: Capacitor) |
| Web / PWA | Demo pronta; versão completa pode virar PWA se quiser |

### 1.1 Checklist técnico (Google Play)

- [ ] **Mirar a API 36.** Desde **31/08/2026**, apps novos e atualizações precisam ter `targetSdk` 36 ou superior (regra oficial do Google Play, conferida no site de ajuda). O projeto já está com `compileSdk`/`targetSdk` 36 e AGP 8.9.1; precisa **compilar e testar** no seu ambiente.
- [ ] **Trocar o ID do aplicativo.** O projeto usa `com.guisudo.flipsnapitaliano` como sugestão. O `applicationId` **não pode ser mudado depois de publicado**; prefixos genéricos como `com.example` costumam ser recusados pela loja. Confirme o seu.
- [ ] **Gerar um Android App Bundle (.aab)**, não APK: *Build → Generate Signed App Bundle*. O APK serve só para teste.
- [ ] **Chave de assinatura:** crie a *upload key*, guarde o keystore e a senha em lugar seguro (backup duplo) e ative o **Play App Signing**.
- [ ] **Edge-to-edge (Android 15+):** já tratado com padding das áreas do sistema; teste em aparelho com gestos e com barra de 3 botões.
- [ ] **Testar em aparelhos reais:** Android 7 (minSdk 24) até o mais recente; telas pequenas, tablet e dobrável (no API 36 a trava de orientação retrato é ignorada em telas grandes, então confira o layout em paisagem).
- [ ] **Testar offline** (modo avião): áudio, jogo e fundo animado.
- [ ] **Teste do microfone:** negar, permitir, "somente desta vez" e revogar nas configurações.
- [ ] **Notificação diária:** permissão no Android 13+, reinício do aparelho (`BootReceiver`) e economia de bateria.
- [ ] **Backup/importação:** exportar, apagar o app, reinstalar e importar.
- [ ] **Tamanho:** o app tem ~25 MB (a maior parte é áudio). Está longe do limite do bundle; considere *Play Asset Delivery* só se o conteúdo crescer muito.
- [ ] **Versionamento:** `versionCode` sobe a cada envio; `versionName` é o que o usuário vê.
- [ ] **Relatório de pré-lançamento** do Play Console (testes automáticos) sem falhas graves.
- [ ] **Teste fechado:** contas pessoais novas costumam precisar de um grupo mínimo de testadores por um período antes da produção. **Confirme a regra vigente** no Play Console, porque ela já mudou mais de uma vez.

### 1.2 Checklist da ficha da loja

- [ ] Nome (até 30 caracteres): ex. *FlipSnap Italiano: Flashcards*
- [ ] Descrição curta (até 80) e descrição completa (rascunho na seção 3)
- [ ] Ícone 512×512 PNG (existe: `assets/img/icon-512.png`)
- [ ] Imagem de destaque 1024×500
- [ ] Capturas de tela de celular (mín. 2; ideal 6–8) e, se quiser, de tablet
- [ ] Categoria: *Educação*
- [ ] E-mail de contato público e, se possível, site
- [ ] **URL da política de privacidade** (obrigatória; modelo na seção 4)
- [ ] Formulário **Segurança dos dados** (*Data safety*)
- [ ] Questionário de **classificação indicativa**
- [ ] Declaração de **público-alvo** e de anúncios (se há ou não)
- [ ] Declaração de permissões sensíveis, se solicitada: microfone e notificações

### 1.3 Segurança dos dados: o que o app faz hoje

Com base no código atual (confirme antes de responder o formulário):

- Sem conta, login, servidor, anúncios, analytics ou SDK de terceiros.
- Progresso salvo **somente no aparelho** (IndexedDB); backup é arquivo que o próprio usuário exporta.
- **Microfone:** usado no exercício de fala para detectar som e animar a tela; **nada é gravado, armazenado ou enviado**.
- **Notificações:** lembrete diário local.
- Se no futuro entrar login, nuvem, analytics, relatório de falhas ou anúncios, **a política e o formulário precisam ser atualizados antes do envio**.

### 1.4 iOS (se for lançar na App Store)

- Apple Developer Program (assinatura anual paga) e um **Mac com Xcode**.
- Empacotar o HTML com **Capacitor** (WKWebView). Substituir as pontes `AndroidTTS/Backup/Notif` por plugins equivalentes.
- Textos de uso do microfone (`NSMicrophoneUsageDescription`) e *App Privacy* (rótulos de privacidade).
- **Risco de rejeição:** a Apple desaprova app que seja só um site embrulhado. O app precisa mostrar valor nativo (offline, notificações, áudio local, backup), o que ele tem, mas capriche na descrição e nas capturas.
- Testar áudio e `speechSynthesis` no iOS (comportamentos diferentes do Chrome).

---

## 2. Perguntas em aberto (preciso das suas respostas)

### Negócio e conta
1. **Modelo de negócio:** gratuito total, gratuito com anúncios, pago, assinatura ou compra única do conteúdo completo? (Define o formulário da loja, o texto do app e a necessidade de faturamento no Play.)
2. **Conta de desenvolvedor:** pessoal ou empresa (GuiSudo Development Inc)? Contas de organização exigem dados da empresa (ex.: número D-U-N-S) e têm regras de teste diferentes.
3. **Nome final e marca:** "FlipSnap" e "FlipSnap Italiano" já foram pesquisados nas lojas e no registro de marcas (INPI)? Há risco de colidir com outro app.
4. **Público e idioma da ficha:** só Brasil (PT-BR)? Vai oferecer o app em inglês ou espanhol, e outros idiomas além do italiano (alemão já existe)? Um app por idioma ou um app com vários?
5. **Suporte:** qual e-mail público e qual site/página de contato vão na loja?

### Direitos e licenças (importante)
6. **Origem das 1.247 frases, 370 leituras e traduções:** são de sua autoria ou vieram de um deck/curso de terceiros? O arquivo de origem era uma exportação do Anki; se algum conteúdo foi copiado de outro material (livros, cursos, sites), **não pode ser comercializado sem licença**. Imagens com links externos (Google) já foram removidas, mas o texto precisa de procedência.
7. **Voz dos 1.617 áudios (Piper + modelo `it_IT-paola`):** o motor é de código aberto, mas **cada modelo de voz tem a própria licença**, e algumas exigem atribuição ou proíbem uso comercial. Antes de lançar, **leia o cartão do modelo/dataset** (arquivo `MODEL_CARD` ou o repositório de vozes) e confirme que o uso comercial é permitido. Atenção: você pediu para não creditar o Piper na interface; se a licença da voz **exigir atribuição**, será obrigatório creditar (tela "Sobre/Licenças" ou ficha da loja). O motor de fonemas também tem licença própria (eSpeak-NG é GPL).
8. **Mascotes e ícone (imagens geradas por IA):** a ferramenta usada (ex.: Gemini) permite **uso comercial** das imagens? Direitos autorais sobre arte gerada por IA são limitados ou incertos em vários países, o que dificulta proteger a marca. As personagens lembram o estilo de figurinhas conhecidas? Guarde os termos de uso e os *prompts*.
9. **Licença do código e das bibliotecas:** o app não usa bibliotecas externas além de `androidx.webkit` (Apache 2.0). Quer publicar o código da demo com alguma licença (MIT, por exemplo) ou deixá-lo "todos os direitos reservados"?
10. **Lista de referência dos algoritmos:** o agendador segue o modelo FSRS (algoritmo aberto). Se quiser citar na loja ("baseado em FSRS"), confirme os termos da licença do algoritmo/implementação que usou.

### Conteúdo e classificação etária
11. **Imagem da professora "ouvindo"** (decote em evidência) e a categoria **"Clima de Romance, Flerte Intenso e Carinho"**: para uma ficha educativa e classificação baixa, **imagens sensuais e frases românticas/adultas podem elevar a classificação ou gerar reprovação** por conteúdo sugestivo (nas duas lojas). Quer manter, usar uma versão mais discreta da personagem ou isolar o conteúdo romântico atrás de um aviso/idade?
12. **Público-alvo:** adultos e adolescentes? Se crianças estiverem no alvo, entram regras muito mais rígidas (Políticas para Famílias, COPPA) e a política de privacidade muda.
13. **Linguagem e gírias:** há frases com palavrões ou temas sensíveis na categoria de gírias? Revise antes do questionário de classificação.

### Produto
14. **Atualizações de conteúdo:** os 1.617 áudios e o banco vão ficar embutidos no app ou serão baixados depois? (Afeta tamanho, política de dados e funcionamento offline.)
15. **Backup e troca de aparelho:** basta exportar/importar arquivo ou quer sincronização em nuvem (exige conta, servidor e política de dados)?
16. **Exercício de fala:** como hoje ele aprova qualquer som, descreva-o na loja como "exercício de prática de fala" e **não** como "avaliação de pronúncia", para não prometer o que o app não faz.
17. **Demonstração na loja:** quer capturas de tela com a demo atual ou com o app completo? Posso gerar um roteiro das telas.
18. **Alemão:** o app em alemão sai junto, no mesmo pacote ou separado? Vale reaproveitar este checklist.

---

## 3. Rascunho da ficha (Google Play, PT-BR)

**Título (≤ 30):** FlipSnap Italiano: Flashcards

**Descrição curta (≤ 80):** Aprenda italiano com flashcards, repetição espaçada e áudios naturais.

**Descrição completa:**

> Aprenda italiano do jeito que a memória funciona. O FlipSnap Italiano usa **repetição espaçada** para mostrar cada frase no momento certo, antes de você esquecer.
>
> **O que você encontra**
> • Mais de 1.200 frases úteis do dia a dia em 19 categorias: cumprimentos, restaurante, viagem, trabalho e muito mais
> • Leituras graduadas do nível A1 ao C1 com glossário ao toque
> • Áudios naturais que funcionam offline
> • Recordação ativa com cronômetro e confirmação "Lembrou mesmo?"
> • Exercício de montar a frase palavra por palavra
> • Exercício de fala para praticar em voz alta
> • Estatísticas, sequência diária e plano de revisão inteligente
> • Lembrete diário opcional e backup do seu progresso
>
> **Sem conta e sem anúncios.** Seu progresso fica no seu aparelho.
>
> *(Ajuste a frase "sem anúncios" conforme a resposta da pergunta 1.)*

## 4. Modelo de política de privacidade (rascunho)

> **Política de privacidade — FlipSnap Italiano**
> Última atualização: DD/MM/AAAA
>
> **Dados coletados.** O app **não coleta, não compartilha e não envia** dados pessoais a servidores. Não há cadastro, login, anúncios nem ferramentas de análise.
>
> **Dados salvos no aparelho.** O seu progresso de estudo (cartões, pontuação, preferências) é armazenado apenas no seu dispositivo. Você pode exportá-lo em um arquivo de backup e apagá-lo a qualquer momento desinstalando o app ou usando "Zerar progresso".
>
> **Microfone.** Se você permitir, o app usa o microfone no exercício de fala apenas para detectar se há som e animar a tela. O áudio **não é gravado, armazenado nem transmitido**.
>
> **Notificações.** Se você permitir, o app agenda um lembrete diário **local**.
>
> **Crianças.** O app não é direcionado a menores de [IDADE].
>
> **Contato.** [e-mail de suporte]
>
> *Revise com um profissional (LGPD) e atualize se algo mudar (login, nuvem, analytics, anúncios).*

---

## 5. Próximos passos sugeridos

1. Responder as perguntas 1, 2, 6, 7, 8 e 11 (são as que podem **bloquear** o lançamento).
2. Compilar o `.aab` e testar em pelo menos 2 aparelhos reais.
3. Criar conta no Play Console, preencher a ficha (seção 1.2) e publicar a política de privacidade em uma URL pública (pode ser uma página no GitHub Pages).
4. Rodar o teste fechado, corrigir o que aparecer e enviar para produção.
5. Só depois decidir o iOS.

---

*FlipSnap Italiano · by GuiSudo Development Inc*
