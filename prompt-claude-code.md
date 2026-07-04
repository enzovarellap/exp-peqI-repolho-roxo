# Prompt para o Claude Code — Laboratório do Repolho Roxo

Cole o prompt abaixo no Claude Code, na pasta onde estiver o arquivo `laboratorio-repolho-roxo.html`.

---

Tenho o arquivo `laboratorio-repolho-roxo.html` nesta pasta — um simulador educacional single-file (HTML/CSS/JS vanilla, sem build) que embute dois Google Forms via iframe. Faça 3 coisas:

## 1. Trocar os links dos formulários pelos links de incorporação oficiais

No fim do arquivo existe um objeto `CONFIG` com dois links `forms.gle`:
- formPre: https://forms.gle/rwgDiMjTi4CaPep79
- formPos: https://forms.gle/erMvDrgs8xtpy2c6A

Resolva o redirect de cada um para obter a URL canônica:

```bash
curl -sIL "https://forms.gle/rwgDiMjTi4CaPep79" | grep -i '^location'
curl -sIL "https://forms.gle/erMvDrgs8xtpy2c6A" | grep -i '^location'
```

Pegue a URL final `https://docs.google.com/forms/d/e/{ID}/viewform`, acrescente `?embedded=true` e substitua os valores no `CONFIG`. Isso remove o cabeçalho do Google dentro do iframe e evita problemas de redirect em navegadores com bloqueio de cookies de terceiros.

## 2. Testar localmente

```bash
python3 -m http.server 8080
```

Abra http://localhost:8080/laboratorio-repolho-roxo.html e verifique:
- Os dois iframes carregam (etapas "Pré-teste" e "Questionário")
- Fluxo completo: capa → pré-teste → hipótese → extrato → 9 testes no laboratório → agrupamento → 8 cartas → questionário
- Viewport mobile (~380px): bancada, paleta de palpites e trilha de etapas devem estar usáveis
- O progresso persiste ao recarregar (localStorage, chave `repolho-v1`)

## 3. Publicar e gerar QR code

Publique como página estática (escolha uma):
- **GitHub Pages**: repo novo `repolho-roxo`, renomear o arquivo para `index.html`, ativar Pages na branch main
- **Netlify Drop**: arrastar a pasta em https://app.netlify.com/drop

Depois gere um QR code da URL final para eu projetar em sala (os alunos escaneiam com o celular):

```bash
# se não tiver: sudo apt install qrencode  |  brew install qrencode
qrencode -o qr-repolho.png -s 12 "URL_FINAL_AQUI"
```

Me devolva: a URL publicada + o arquivo qr-repolho.png.

**Importante:** não altere a lógica pedagógica do arquivo (gating das etapas, dados das substâncias, textos das cartas) — só o CONFIG e o deploy.

---

## Nota sobre coleta de respostas

As respostas dos dois formulários caem direto nas planilhas vinculadas aos Forms (Respostas → ícone do Sheets). Não é preciso backend. Se um dia você quiser coletar também as **hipóteses e reflexões** que os alunos escrevem na página (hoje ficam só no localStorage do aparelho de cada aluno), peça ao Claude Code para adicionar um envio via Google Forms "pre-filled URL" ou um endpoint no seu n8n — mas para a dinâmica em sala, o registro local + discussão oral já cobre o que o artigo propõe.
