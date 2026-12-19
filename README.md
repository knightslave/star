# Noite Estrelada

Cena animada em HTML Canvas, inspirada na pintura *A Noite Estrelada*, de Van Gogh. É uma obra generativa original: o céu é feito de milhares de pinceladas que seguem um campo de fluxo com redemoinhos, e as estrelas e a lua pulsam suavemente.

## Como funciona a animação

A pintura se forma aos poucos: primeiro o céu, depois as colinas, o vilarejo, o cipreste e a lua. Quando termina, as estrelas, o brilho da lua e as pinceladas de luz surgem suavemente. Clique ou toque na tela para repintar a cena do zero.

## Como rodar

Não precisa de instalação nem de dependências. Abra o `index.html` no navegador.

## Publicar no GitHub Pages

1. Crie um repositório e envie `index.html` e `README.md`.
2. Vá em **Settings → Pages**.
3. Em **Branch**, escolha `main` e a pasta `/ (root)`, e salve.
4. Em alguns minutos a página estará em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Personalizar

- `SKY`, `HILL`, `TREE`: paletas de cores do céu, das colinas e do cipreste.
- `swirls`: posição, tamanho e sentido dos redemoinhos, dentro de `setup()`.
- `BATCH`: pinceladas por quadro. Aumente para pintar mais rápido, diminua para pintar mais devagar (cerca de 6 segundos com o valor 300).
- `rng(1889)`: troque a semente para gerar outra pintura.

A animação respeita `prefers-reduced-motion` e mostra um quadro estático nesse caso.
