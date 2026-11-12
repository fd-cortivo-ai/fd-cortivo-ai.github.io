# Site de Fábio Dall Cortivo

Página pessoal (sobre, publicações e software/CAIP) feita com [Hugo](https://gohugo.io/), com layout próprio e versões em português (raiz) e inglês (`/en/`).

## Ver no computador

```bash
hugo server
```

O site abre em <http://localhost:1313/> e é atualizado a cada arquivo salvo.

## Onde editar

| O quê | Arquivo |
|---|---|
| Nome, e-mail, Lattes, Scholar, foto | `hugo.toml` (`[params]`) |
| Texto da página inicial | `content/_index.pt.md` e `content/_index.en.md` |
| Publicações | `data/publications.yaml` (vale para os dois idiomas) |
| Página de software | `content/software/_index.*.md` |
| Cada programa | `content/software/<programa>.pt.md` e `.en.md` |
| Foto | `static/img/foto.jpg` (sem ela aparecem as iniciais) |
| Textos fixos (menu, rótulos) | `i18n/pt.toml` e `i18n/en.toml` |
| Visual (cores, fontes) | `static/css/main.css` |
| Estatísticas de visitas (GoatCounter) | `hugo.toml` (`goatcounter = "CODIGO"`); painel em `https://CODIGO.goatcounter.com` |

Os campos ainda a preencher estão marcados com `[PREENCHER]` / `[FILL IN]` e aparecem destacados em amarelo no site.

## Publicar no GitHub Pages

1. Crie no GitHub um repositório chamado `fd-cortivo-ai.github.io`.
2. O `baseURL` em `hugo.toml` já aponta para `https://fd-cortivo-ai.github.io/`.
3. Envie esta pasta:
   ```bash
   git init -b main
   git add .
   git commit -m "Site inicial"
   git remote add origin https://github.com/fd-cortivo-ai/fd-cortivo-ai.github.io.git
   git push -u origin main
   ```
4. No repositório, em **Settings → Pages → Source**, escolha **GitHub Actions**.

   O workflow `.github/workflows/hugo.yml` gera e publica o site a cada `push`. Em poucos minutos ele estará em `https://fd-cortivo-ai.github.io/`.
