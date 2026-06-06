# Visualizador de Processos SEI

Visualizador **100% local** de processos exportados do SEI (Sistema Eletrônico de Informações), em um único arquivo HTML — sem servidor, sem instalação, sem envio de dados para qualquer lugar.

## Como usar

1. Baixe o arquivo [`visualizadorSEI.html`](./visualizadorSEI.html).
2. Abra-o no navegador (duplo clique).
3. Arraste o **ZIP do processo** (exportado do SEI) para a janela, ou clique em **Selecionar arquivo ZIP**.

> O processamento acontece inteiramente no seu navegador. Nenhum documento é enviado para servidores.

## Funcionalidades

- 📂 Abre o ZIP do processo e lista todos os documentos em árvore, na ordem sequencial (`[01]`, `[02]`, …).
- 🔎 Visualização inline de **PDF, HTML, imagens, vídeos e texto**; demais formatos ficam disponíveis para download.
- 📦 ZIPs internos (anexos) podem ser expandidos e navegados sem extrair nada.
- 📋 Botão **"C"** ao lado de cada documento copia o **número SEI** da peça para a área de transferência.
- 🔗 **Referências cruzadas**: números SEI citados dentro dos documentos HTML (ex.: *"Despacho DG (SEI nº 2526926)"*) viram links clicáveis que abrem o documento correspondente no próprio processo.
- 🌐 HTMLs do SEI são decodificados na codificação correta (ISO-8859-1 / Windows-1252), preservando acentuação.

## Suporte a formatos

| Tipo | Visualização |
|------|--------------|
| PDF | inline |
| HTML / HTM | inline (com cross-links de SEI) |
| PNG, JPG, GIF, WEBP, SVG | inline |
| MP4, WEBM | inline |
| TXT | inline |
| ZIP | navegável (expansível) |
| DOCX, XLSX, demais | download |

## Tecnologia

HTML5 + CSS3 + JavaScript puro (vanilla). Única dependência: [JSZip](https://stuk.github.io/jszip/) via CDN para leitura dos arquivos `.zip`.

## Privacidade

Nenhum dado sai do navegador. Não há back-end, telemetria ou requisições de rede além do carregamento da biblioteca JSZip pela CDN.
