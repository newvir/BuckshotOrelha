# Cachorro Orelha: O Último Latido

Jogo de roleta de julgamento no navegador, no estilo Buckshot Roulette.
Criado por Kirk.

Funciona no PC e no celular (deitado). Não precisa instalar nada: é só abrir o `index.html` por um servidor (como o GitHub Pages).

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (por exemplo `cachorro-orelha`). Pode ser público ou privado (privado só funciona com Pages em contas pagas).
2. Envie TODO o conteúdo desta pasta pra raiz do repositório: `index.html`, `i18n.js`, `trailer.html`, `cachorres.html`, a pasta `assets` inteira, `.nojekyll` e este `README.md`.
   - Pelo site: botão "Add file" > "Upload files" e arraste os arquivos e a pasta `assets`. O site aceita no máximo 100 arquivos por envio, e o projeto tem 157: envie em 2 vezes (primeiro `index.html`, `.nojekyll`, `README.md` e `assets/audio`; depois o resto da pasta `assets`).
   - Pelo terminal:
     ```
     git init
     git add .
     git commit -m "Cachorro Orelha"
     git branch -M main
     git remote add origin https://github.com/SEU_USUARIO/cachorro-orelha.git
     git push -u origin main
     ```
3. No repositório, vá em **Settings > Pages**.
4. Em "Build and deployment", escolha **Deploy from a branch**, branch **main**, pasta **/ (root)** e clique em **Save**.
5. Espere 1 ou 2 minutos. O jogo fica em `https://SEU_USUARIO.github.io/cachorro-orelha/`.

## Testar no computador antes de subir

Abrir o `index.html` com dois cliques pode bloquear as músicas. Para testar, abra um terminal nesta pasta e rode:

```
python -m http.server 8000 --bind 127.0.0.1
```

Depois acesse `http://localhost:8000`.

## Estrutura

- `index.html`: o jogo inteiro (código, estilos e roteiro)
- `assets/`: imagens (.webp)
- `assets/audio/`: músicas (`musica_*.mp3`). Efeitos opcionais: `sfx_tiro`, `sfx_vazia`, `sfx_item`, `sfx_embaralhar`, `sfx_cura`, `sfx_vitoria`, `sfx_derrota`, `sfx_clique` (.mp3). Sem eles, o jogo gera sons simples sozinho.

O progresso fica salvo no navegador de quem joga.

## Idiomas

No botão 🌐 da tela inicial: Português, English, Deutsch, Русский, 中文, Italiano, العربية, 한국어, Español, Cachorrês (com legenda) e Cachorrês raiz (sem legenda). A escolha fica salva no navegador. As traduções ficam em `i18n.js`; sem esse arquivo o jogo roda em português.

A página `cachorres.html` ensina a ler o Cachorrês e tem um tradutor.

## Dificuldades, conquistas e segredos

- 6 dificuldades escolhidas no Novo jogo: Fácil, Médio, Difícil, Muito difícil, Impossível e Perfeito.
- Aba de Conquistas na tela inicial (salvas no navegador, mesmo apagando o save).
- 9 finais: A, B, C, D, E, F e o da porta da esquerda, além de vários segredos escondidos.
- Créditos e agradecimentos na tela inicial.
