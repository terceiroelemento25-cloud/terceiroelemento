[README-Netlify.txt](https://github.com/user-attachments/files/22006803/README-Netlify.txt)# terceiroelemento<img width="180" height="180" alt="apple-touch-icon" src="https://github.com/user-attachments/assets/0a0ad4ed-be07-4812-9cca-8305f130ca9f" />
<img width="16" height="16" alt="favicon-16" src="https://github.com/user-attachments/assets/336eb385-a7f2-4147-a727-1287f45bc549" />
<img width="32" height="32" alt="favicon-32" src="https://github.com/user-attachments/assets/fa2f7e6f-f8c1-4dd6-89d# Terceiro Elemento — Landing

Site estático (HTML + CSS) para publicação no Netlify via Git.

## Estrutura
- `index.html` — página única
- `logo.png`, `favicon*`, `apple-touch-icon.png`, `og-image.png`
- `netlify.toml` — config do Netlify (build=nenhum, publish=raiz)

## Como publicar via GitHub + Netlify

### 1) Criar o repositório
```bash
# No computador (pasta com estes ficheiros)
git init
git add .
git commit -m "Initial commit: Terceiro Elemento landing"
git branch -M main

# Cria repositório vazio no GitHub (via CLI gh; opcional)
# gh repo create terceiro-elemento-landing --public -y

# Ou crie manualmente no GitHub e depois:
git remote add origin https://github.com/<o-teu-utilizador>/terceiro-elemento-landing.git
git push -u origin main
```

### 2) Ligar no Netlify
- Netlify → **Add new site** → **Import from Git**
- Escolher **GitHub** e selecionar o repositório
- **Build command**: _deixa vazio_
- **Publish directory**: `.`
- Deploy!

### 3) Opcional — domínio
- Site settings → **Domain management** → Add custom domain

---

Qualquer ajuste de texto/cor/links, edita o `index.html` e faz:
```bash
git add .
git commit -m "Copy updates"
git push
```
O Netlify faz o deploy automático.
[README.md](https://github.com/user-attachments/files/22006804/README.md)
5-624313888b6f" />
<img width="48" height="48" alt="favicon-48" src="https://github.com/user-attachments/[INSTRUÇÕES RÁPIDAS
1) Netlify Drop: https://app.netlify.com/drop — arraste esta pasta/ZIP.
2) GitHub Pages: envie index.html + assets para a raiz do repositório.

ALTERAÇÕES APLICADAS
• 4 áreas de atuação (inclui Formação e Círculos restaurativos em movimento)
• "Como funciona": texto atualizado (autêntico / opções de intervenção / "repetições")
• Eventos: Grupo WhatsApp, Círculos de dança, Orientação Pessoal (Lisboa/Castelo Branco), Consultas jurídicas
• WhatsApp e Email com pré‑preenchimento, JSON‑LD, favicon e imagem OG
Uploading README-Netlify.txt…]()
assets/10d98a96-383f-4598-9017-6197f34df<img width="1200" height="630" alt="og-image" src="https://github.com/user-attachments/assets/ce21acce-01dc-4d1c-a1a3-8830502cf60f" />
b67" />
<img width="1024" height="102# Netlify configuration
[build]
  publish = "."
  command = ""

# Security headers mínimos
[[headers]]
  for = "/*"
  [headers.values]
    X-Frame-Options = "SAMEORIGIN"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
4" alt="logo" src="https://github.com/user-attachments/assets/c15903aa-1b11-4d05-b344-df55902780bd" />
