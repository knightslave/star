# Noite Estrelada

*A Noite Estrelada*, de Van Gogh, desenhada com caracteres de texto numa tela de terminal. O código que "pinta" cada camada aparece sendo digitado embaixo, passo a passo, como se fosse rodado ao vivo com `node starry_night.js`.

É uma obra generativa original, inspirada na pintura: não é uma cópia da imagem.

## O que você vê

1. `sky()`: o céu nasce em pinceladas, com caracteres que seguem a direção do vento (`-`, `\`, `|`, `/`).
2. `swirls()`: dois redemoinhos de luz crescem de dentro para fora.
3. `moon()`: a lua em crescente e seus anéis de luz.
4. `stars()`: onze estrelas, uma depois da outra, que depois piscam.
5. `hills()`: a grama sobe pelas colinas, com flores.
6. `village()`: as casas acendem da esquerda para a direita.
7. `cypress()`: o cipreste cresce como uma chama escura.

A animação dura cerca de 22 segundos. Clique ou toque na tela para ver de novo.

## Arquivos

- `index.html`: a versão em estilo de terminal (a página principal).
- `pintura.html`: a versão anterior, com a pintura feita de pinceladas desenhadas em canvas. Fica em `/pintura.html` no seu site.

## Como rodar

Não precisa de instalação nem de dependências. Abra o `index.html` no navegador.

## Publicar no GitHub Pages

1. Envie `index.html`, `pintura.html` e `README.md` para a raiz do repositório.
2. Vá em **Settings → Pages**.
3. Em **Branch**, escolha `main` e a pasta `/ (root)`, e salve.
4. Em alguns minutos a página estará em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## Personalizar

- `STEPS`: o texto do código mostrado em cada passo e a duração de cada um (`dur`, em segundos).
- `SKY`, `GREENS`, `TREE`, `FLOWERS`: as paletas de cores.
- `swirls`: posição, tamanho e sentido dos redemoinhos, dentro de `setup()`.
- O tamanho das letras é calculado pela largura da tela (`fs`, em `setup()`).

A animação respeita `prefers-reduced-motion`: nesse caso a cena já aparece pronta.
