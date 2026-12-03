# STK Home — Natal (protótipo de loja online)

Protótipo de loja online da STK Home (Rio Pomba, MG): abertura animada em que a câmera entra num saco de Natal conforme a rolagem (flipbook de 180 quadros), vitrine com fotos reais, sacola e finalização com envio do pedido pelo WhatsApp.

## Estrutura

- `index.html` — página completa (HTML, CSS e JS, sem dependências)
- `frames/d/` — quadros da animação para telas horizontais (1600×900)
- `frames/m/` — quadros da animação para celulares (864×1536)
- `img/` — fotos dos produtos
- `vercel.json` — cache longo para imagens e quadros

## Publicar na Vercel

Importe este repositório em vercel.com/new. É um site estático: não precisa de comando de build nem de pasta de saída (use o preset "Other").

## Rodar localmente

```bash
python3 -m http.server 8000
```

Abra http://localhost:8000.

> Os preços dos produtos são ilustrativos.
