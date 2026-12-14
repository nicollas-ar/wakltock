# Voz ao contrário

Grave sua voz no navegador e ouça de trás pra frente. Dá para baixar a versão invertida em WAV.

**Abrir:** https://nicollas-ar.github.io/wakltock/

## Como usar

1. Toque em **Gravar** e permita o microfone.
2. Toque de novo em **Parar**.
3. Use **Original** para ouvir normal ou **Ao contrário** para ouvir invertido.
4. Se quiser, toque em **Salvar ao contrário (WAV)**.

## Como funciona

- Site estático (`index.html`) hospedado no GitHub Pages, sem servidor.
- A gravação é feita com `MediaRecorder`, decodificada com a Web Audio API e invertida amostra por amostra.
- Nada sai do aparelho.

## Rodar localmente

```bash
python3 -m http.server 8000
# abra http://localhost:8000
```

O microfone só funciona em `https://` ou em `localhost`.
