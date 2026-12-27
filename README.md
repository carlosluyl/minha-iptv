# Minha IPTV

Plataforma web pessoal para reproduzir sua própria playlist M3U, organizada em **Ao vivo**, **Filmes** e **Séries**.

## Como usar
1. Abra o `index.html` no navegador (ou publique no GitHub Pages).
2. Cole o link da sua playlist M3U e clique em **Carregar playlist**, ou envie o arquivo `.m3u`.
3. Navegue pelas abas, busque, filtre por categoria e clique para assistir.
4. Toque na estrela para favoritar. A playlist e os favoritos ficam salvos no navegador.

## Publicar no GitHub Pages
1. Crie um repositório novo no GitHub (ex.: `minha-iptv`).
2. Envie os arquivos `index.html` e `README.md` para o repositório.
3. No repositório, vá em **Settings > Pages**, escolha a branch `main` e salve.
4. Em alguns minutos o site fica no ar em `https://SEU-USUARIO.github.io/minha-iptv/`.

## Observações
- Este player não fornece canais nem playlists. Ele apenas reproduz a lista que você informar.
- Alguns servidores bloqueiam o navegador (CORS) ou usam links HTTP em página HTTPS. Nesses casos, envie o arquivo M3U ou abra o `index.html` direto no seu PC.
- A classificação em filmes/séries/ao vivo usa a categoria (`group-title`), o nome e o padrão do link da sua playlist.
