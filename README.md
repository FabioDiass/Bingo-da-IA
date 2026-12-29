# Bingo da IA

Bingo de 75 bolas no navegador. Um robozinho gira o globo e canta os números; cada pessoa marca a própria cartela no celular.

**Jogar:** https://bingo-da-ia.onrender.com

- **Sorteio** (`#sorteio`): abra na TV, no computador ou no celular de quem comanda. "Chamar jogadores" mostra o QR code.
- **Minha cartela** (`#cartela`): cada celular recebe cartelas próprias, de 1 a 4, e guarda as marcas.
- **Conferir cartela**: quem fez bingo diz o código da cartela; o sorteio confere com as bolas que saíram.

Não há servidor: os celulares não recebem as bolas automaticamente, cada jogador ouve e marca.
O código gera sempre a mesma cartela, por isso a conferência funciona.

## Colocar na internet (Render, gratuito)

1. Em https://dashboard.render.com, escolha New > Blueprint e selecione este repositório. O `render.yaml` já traz a configuração.
2. Abra o endereço `.onrender.com` que aparecer no painel. O QR code de "Chamar jogadores" já usa esse endereço.

É um site estático: não dorme quando fica parado.

Para testar no computador: `python3 -m http.server -d public`.

`public/qrcode.js` é a biblioteca [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, licença MIT.
