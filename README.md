# Site JTLTDA

Portfólio de projetos — HTML, CSS e JS puro. Sem build, sem framework, sem CDN.

## Estrutura

```
index.html                  página inicial (hero, projetos, sobre, links)
404.html                    fallback (CSS embutido, funciona em qualquer rota)
robots.txt
assets/style.css            todo o estilo
assets/social/*.png         ícones oficiais das plataformas (GitHub, YouTube, Discord, e-mail, WhatsApp, Fiverr)
assets/app.js               menu mobile e animação de entrada
assets/favicon.svg
projetos/certame/index.html
projetos/game-pro-fps/index.html
projetos/tokenguard/index.html
```

## Rodar local

```powershell
python -m http.server 8099 --directory .
# abra http://127.0.0.1:8099
```

## Publicar no Cloudflare Pages

1. Suba esta pasta para um repositório no GitHub.
2. No painel da Cloudflare: **Workers & Pages → Create → Pages → Connect to Git**.
3. Selecione o repositório.
4. Preencha:
   - Framework preset: **None**
   - Build command: **(vazio)**
   - Build output directory: **/**
5. Deploy. O endereço sai como `nome-do-projeto.pages.dev`.

Cada push na branch principal republica o site.

## Adicionar um projeto

1. Copie `projetos/certame/` para `projetos/novo-projeto/` e ajuste o conteúdo.
2. No `index.html`, copie um `<article class="card">` e atualize número, nome, versão, descrição, tamanho e links.
3. Atualize o contador da seção (`03 publicados`) e a lista do terminal, no hero.

## Atualizar uma versão

Os downloads apontam direto para os assets das releases em `github.com/JTLTDA/updates/releases`.
Para publicar uma versão nova, troque em **três lugares**:

- o link `href` do botão de download;
- o texto da versão (`v1.3.0`) e a data;
- o tamanho em MB (pegue em `gh release view <tag> -R JTLTDA/updates`).

Formato do link direto:

```
https://github.com/JTLTDA/updates/releases/download/<tag>/<arquivo>.exe
```

## Notas

- Tema segue a identidade da BÍBLIA UNIFICADA: fundo `#0B0F19`, acento `#22D3EE`, cards `#111827`.
- Nenhuma requisição externa: fontes do sistema, ícones em texto.
