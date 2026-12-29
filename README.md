# Bingo da IA

Bingo de 75 bolas no navegador. Um robozinho gira o globo e canta os números; cada pessoa marca a própria cartela no celular.

- **Sorteio** (`#sorteio`): abra na TV, no computador ou no celular de quem comanda. "Chamar jogadores" mostra o QR code.
- **Minha cartela** (`#cartela`): cada celular recebe cartelas próprias, de 1 a 4, e guarda as marcas.
- **Conferir cartela**: quem fez bingo diz o código da cartela; o sorteio confere com as bolas que saíram.

Não há servidor: os celulares não recebem as bolas automaticamente, cada jogador ouve e marca.
O código gera sempre a mesma cartela, por isso a conferência funciona.

Para usar, publique `index.html` e `qrcode.js` em qualquer hospedagem estática (GitHub Pages, por exemplo).

`qrcode.js` é a biblioteca [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, licença MIT.
