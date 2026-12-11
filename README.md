# railanleao.com.br

Site pessoal e portfólio de Railan Leão: HTML, CSS e JavaScript puros, sem build.

## Estrutura

| Caminho | Conteúdo |
|---|---|
| `index.html` | Página única (sobre, trajetória, projetos, stack, contato) |
| `assets/css/style.css` | Estilos, tema claro/escuro e responsivo |
| `assets/js/main.js` | Tema, menu mobile e animações de entrada |
| `assets/curriculo-railan-leao.pdf` | Currículo baixado pelo botão do site |
| `assets/img/og-image.png` | Imagem de prévia ao compartilhar o link (LinkedIn, WhatsApp) |
| `assets/img/foto.jpg` | **Opcional:** sua foto (quadrada, ~400x400). Sem ela, aparecem as iniciais |
| `tools/og-image.html` | Fonte da imagem de prévia |
| `CNAME` | Domínio personalizado para o GitHub Pages |

## Rodar localmente

Abra `index.html` no navegador.

## Atualizar a imagem de prévia

```bash
chrome --headless=new --hide-scrollbars --window-size=1200,630 --screenshot=assets/img/og-image.png tools/og-image.html
```

## Publicar no GitHub Pages com o domínio railanleao.com.br

1. Crie um repositório público no GitHub (ex.: `railanleao.com.br`) e envie estes arquivos para a branch `main`.
2. No repositório: **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`**.
3. Em **Custom domain**, informe `railanleao.com.br` (o arquivo `CNAME` já está pronto).
4. No Registro.br, em **DNS → Editar zona**, crie:

   | Tipo | Nome | Valor |
   |---|---|---|
   | A | (vazio) | 185.199.108.153 |
   | A | (vazio) | 185.199.109.153 |
   | A | (vazio) | 185.199.110.153 |
   | A | (vazio) | 185.199.111.153 |
   | CNAME | www | railanleao.github.io |

5. Após a propagação do DNS (minutos a algumas horas), marque **Enforce HTTPS** em Settings → Pages.
