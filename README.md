# 📻 Wakltock — walkie-talkie no navegador

Segure o botão e fale com quem está **no mesmo Wi-Fi**. Funciona direto no navegador do celular, sem instalar nada.

**Abrir:** https://nicollas-ar.github.io/wakltock/

## Como usar

1. Conecte os celulares no **mesmo Wi-Fi** e abra o link em cada um.
2. Digite seu nome, escolha o **mesmo canal** (1 a 16) e toque em **Ligar rádio**. Permita o microfone.
3. **Segure o botão amarelo** para falar e solte para ouvir.
4. Deixe a tela ligada. Com o celular bloqueado, o navegador pausa o rádio.

Na tela inicial aparece **"Sua rede: #XXXX"**. Todos os celulares precisam mostrar o mesmo número. Se não mostrarem, use **Código do grupo**: todo mundo digita o mesmo código (ex.: `familia`) e pode falar até de redes diferentes.

### Botões do rádio

| Botão | O que faz |
|---|---|
| **− / +** | Troca de canal |
| **Trava** | Toque uma vez para falar e outra vez para parar, sem segurar |
| **Bipes** | Liga ou desliga os bipes de rádio |
| **Convidar** | Compartilha o link já com o canal (e o código, se tiver) |
| **Desligar** | Sai do canal e solta o microfone |

No computador, a **barra de espaço** também funciona como botão de falar.

## Como funciona

- É um site estático (só `index.html`) hospedado no **GitHub Pages**.
- O áudio vai **direto de um celular para o outro** via **WebRTC**. Na mesma rede, a voz não passa por nenhum servidor.
- Para os celulares se acharem, o app usa o servidor público gratuito do **[PeerJS](https://peerjs.com/)** só na hora de conectar.
- O modo **Mesmo Wi-Fi** usa o IP público da sua rede (consultado no `api.ipify.org`), transformado em um código com SHA-256. Quem sai pelo mesmo roteador cai na mesma sala. O IP não é enviado para o PeerJS.
- Cada canal comporta até **12 pessoas**.

## Limitações

- Precisa de internet para conectar (o PeerJS só faz a apresentação inicial).
- iPhone/Safari: deixe o app aberto e a tela ligada. Em segundo plano, o iOS corta o microfone e a conexão.
- Algumas redes (Wi-Fi de escola, empresa ou de visitantes) bloqueiam a conexão direta entre aparelhos ou colocam muita gente atrás do mesmo IP. Nesses casos, use **Código do grupo**.

## Rodar localmente

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

O microfone só funciona em `https://` ou em `localhost`.
