<p align="center">
  <img src="icon-512.png" alt="Coruja dormindo ao amanhecer" width="140">
</p>

<h1 align="center">🦉 Hora do Sono</h1>

Já é hora de dormir? Esse app ajuda Clara a entender melhor seu sono de acordo com o horário que vai dormir e acordar. Será que ela terá uma boa noite de sono?

Quanto mais tarde ela dorme, menos sono ela tem (ou mais tarde acorda), e é o **dia** que ela tanto ama que fica para trás. Aqui ela vê isso acontecer, arrastando o próprio sono pela tela. ☀️🌙

---

## ✨ Como funciona

A tela é uma linha do tempo de 24 horas, das 18h às 18h do dia seguinte. O céu muda de cor ao longo dela: poente, noite, amanhecer e dia. Sobre ele fica o **bloco de sono** 😴, que Clara arrasta para escolher a hora de dormir.

No topo, dois botões trocam o modo do dia:

| | 🏫 Dia de aula | 🏖️ Dia sem aula |
|---|---|---|
| **Acordar** | Sempre no mesmo horário (padrão 7h, dá para ajustar de 5h a 9h) | Depende de quanto ela dorme |
| **O que muda** | Dormir mais tarde **encurta o sono** | Dormir mais tarde **empurra o acordar** |
| **Duração do sono** | De 3h a 12h | De 6h a 12h (padrão 10h30) |
| **Meta** | 10h30 de sono | Acordar às 6h30 |
| **Dia perdido** | Não se aplica | Só conta depois das 10h |
| **Cor do bloco** | 🟢 → 🟡 → 🔴 conforme o sono encurta em relação aos 10h30 | 🟢 → 🟡 → 🔴 pela duração do sono: verde a partir de 10h30, amarelo perto de 9h, vermelho abaixo de 7h30 |

> No dia de aula, em vez de "dia perdido", o app mostra **"sono perdido"**: cada hora ganha de noite é uma hora a menos de sono.

### 🎮 Os números

Quatro cards mostram, em tempo real: hora de dormir, hora de acordar, **horas de sono** e **dia perdido** (ou sono perdido, no dia de aula). A linha branca tracejada marca a **hora certa** de ir dormir.

### 😴 A carinha

O mascote mede coisas diferentes em cada modo, e a frase ao lado muda junto.

**🏫 Dia de aula: cansaço.** Como ela sempre acorda no mesmo horário, o que pesa é quantas horas de sono faltam em relação aos 10h30.

| Sono que falta | Carinha |
|---|---|
| até 15 min | 🥳 |
| até 1h | 😊 |
| até 2h | 🙂 |
| 2h a 3h | 🥱 |
| 3h a 4h | 😫 |
| mais de 4h | 😭 |

**🏖️ Dia sem aula: dia perdido.** Aqui o que pesa é quanto do dia passou enquanto ela ainda dormia, contando a partir das 10h.

| Dia perdido | Carinha |
|---|---|
| até 15 min | 🥳 |
| até 1h | 😊 |
| até 2h | 😕 |
| 2h a 3h | 😟 |
| 3h a 4h | 😢 |
| mais de 4h | 😭 |

**O sono no dia sem aula:** é mostrado à parte, pela cor do bloco e do card "horas de sono". Se ela dormir **menos de 9h**, aparece também o aviso "⚠️ Dormiu pouco". Assim dormir 12h e acordar tarde perde dia, mas não preocupa, e dormir pouco e acordar cedo não perde dia, mas preocupa.

### 👆 Arrastar de verdade

- **Mover:** arrastar o bloco muda a hora de dormir.
- **Esticar:** puxar as pontas do bloco aumenta ou diminui o sono.
- **Controles:** o "Eu durmo" (dia sem aula) e o "Acordo às" (dia de aula) ajustam as horas com precisão.
- **Atalhos:** "Dormir na hora 😴" e "Enrolar muito 📱" levam o bloco para os dois extremos.

### 🌈 Cantinho dos emojis

O céu vem com vários emojis (sol, lua, estrelas, nuvem, arco-íris, borboleta…), e **todos podem ser arrastados** pelo quadro. O botão **➕ Colocar emoji** abre uma grade de emojis prontos e um campo em que ela escolhe qualquer emoji pelo teclado do aparelho (até 60 no quadro). **↩️ Recomeçar** devolve o céu ao início.

### 🎵 Música de fundo

Uma canção de ninar toca ao primeiro toque na tela, e o botão 🎵 liga e desliga. O player do YouTube, pequeno, aparece no fim da página enquanto a música toca.

### 📱 Modo deitado

Ao virar o aparelho, a linha do tempo fica **horizontal** e tudo continua cabendo na tela.

---

## 📲 Instalar no iPad (ou iPhone)

O app funciona como um PWA, então dá para ter o ícone na tela de início:

1. Abra o endereço do app no **Safari**.
2. Toque em **Compartilhar** (o quadrado com a seta).
3. Escolha **"Adicionar à Tela de Início"**.
4. Pronto: aparece o ícone da coruja com o nome **Hora do Sono**, e o app abre em tela cheia.

Ele também abre **sem internet** (só a música precisa de conexão).

---

## 🚀 Publicar no GitHub Pages

1. Suba todos os arquivos deste repositório na raiz.
2. Vá em **Settings → Pages**.
3. Em *Source*, escolha a branch principal e a pasta `/ (root)`.
4. Aguarde um pouco e o endereço aparece ali mesmo.

Para atualizar, é só trocar o `index.html` e dar commit. Quando o app é aberto com internet, ele busca a versão mais nova sozinho.

---

## 🗂️ O que tem aqui

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro (HTML, CSS e JavaScript, sem dependências) |
| `manifest.webmanifest` | Nome, cores e ícones do app instalado |
| `sw.js` | *Service worker*: deixa o app abrir offline e buscar atualizações |
| `icon-180.png` · `icon-192.png` · `icon-512.png` | Ícone da coruja dormindo ao amanhecer |

---

## 🔧 Ajustes rápidos

Tudo fica no `<script>` do `index.html`:

| O que mudar | Onde |
|---|---|
| Meta de sono no dia de aula (padrão 10h30) | `IDEAL` |
| Horário de acordar no dia de aula (padrão 7h) | `WA` (horas contadas desde as 18h; 7h da manhã = `13`) |
| A partir de que horas o dia é "perdido" no dia sem aula | `D0` (horas desde as 18h; 10h = `16`) |
| Faixas de atraso e carinhas | `FACES` |
| Frases do mascote | `MSGS` (dia sem aula) e `MSGA` (dia de aula) |
| Emojis iniciais do céu | `defs` |
| Vídeo da música | `YID` (o id do vídeo do YouTube) |

---

## 🔒 Privacidade

Nada sai do aparelho. O app **não coleta dados, não usa conta e não tem servidor**. O modo escolhido, o horário de acordar, a posição dos emojis e a preferência da música ficam guardados só no próprio dispositivo (`localStorage`). A única conexão externa é o player do YouTube (modo sem rastreamento, `youtube-nocookie.com`) e as fontes do Google Fonts.

---

## 🙏 Créditos

- **Música:** *2 Horas Canção de Ninar*, do canal [Mozart Baby Bear](https://www.youtube.com/channel/UCo57D4U4S0Y39FAjD6VFSbg), tocada pelo player oficial do YouTube. Os direitos são do canal e não fazem parte deste repositório.
- **Fontes:** [Baloo 2](https://fonts.google.com/specimen/Baloo+2) e [Nunito](https://fonts.google.com/specimen/Nunito), pelo Google Fonts.
- **Ícone e desenho:** feitos especialmente para este projeto.

Feito em família, com carinho, para a Clara ter ótimas noites de sono e dias inteiros para aproveitar. 💜
