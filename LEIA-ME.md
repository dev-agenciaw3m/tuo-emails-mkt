# E-mails MKT | TUO+ Colaboradores de hospitais (campanha de dezembro)

| Pasta  | Assunto | Preheader | CTA |
|--------|---------|-----------|-----|
| EMKT 1 | Quem cuida também merece ser cuidado! | Assine agora e pague só a partir de janeiro. | Conhecer seu benefício |
| EMKT 2 | Seu cuidado pode ser compartilhado com quem você ama | Assine agora e pague só a partir de janeiro. | Conhecer as condições |
| EMKT 3 | Você está preparado para imprevistos? | Assine agora e pague só a partir de janeiro. | Conhecer sua proteção |
| EMKT 4 | O cuidado que você oferece também merece chegar até você | Assine agora e pague só a partir de janeiro. | Conhecer seu benefício |

O preheader já está embutido no topo de cada `index.html` (texto oculto).

## Antes de importar no RD Station

1. **Imagens:** suba os arquivos da pasta `images/` de cada e-mail no gerenciador de arquivos do RD Station (ou outro servidor público) e troque os caminhos relativos `images/...` pelas URLs absolutas (`https://...`). O RD não envia imagens com caminho relativo.
   - `logo-tuomais.png` é igual nos 4 e-mails (basta subir uma vez).
2. **Link da LP:** substitua `https://LINK-DA-LP` pelo link da landing page (aparece 2 vezes em cada arquivo: no botão comum e no fallback do Outlook).
3. **Descadastro:** o rodapé com link de descadastro e endereço é inserido pelo próprio RD Station.

## Estrutura técnica

- Layout em tabelas, 600px, estilos inline (compatível com Gmail, Outlook, Apple Mail).
- Botões "bulletproof" com fallback VML para Outlook desktop.
- Fonte Nunito Sans (Google Fonts) com fallback Arial.
- Imagens exportadas em 2x (retina) para 600px de largura.
- Responsivo: abaixo de 620px reduz margens e títulos.
