# E-mails MKT | TUO+ Colaboradores de hospitais (campanha de dezembro)

| Pasta  | Assunto | Preheader | CTA |
|--------|---------|-----------|-----|
| EMKT 1 | Quem cuida também merece ser cuidado! | Assine agora e pague só a partir de janeiro. | Conhecer seu benefício |
| EMKT 2 | Seu cuidado pode ser compartilhado com quem você ama | Assine agora e pague só a partir de janeiro. | Conhecer as condições |
| EMKT 3 | Você está preparado para imprevistos? | Assine agora e pague só a partir de janeiro. | Conhecer sua proteção |
| EMKT 4 | O cuidado que você oferece também merece chegar até você | Assine agora e pague só a partir de janeiro. | Conhecer seu benefício |

O preheader já está embutido no topo de cada `index.html` (texto oculto).

## Antes de importar no RD Station

1. **Hospedagem (GitHub Pages):** HTMLs e imagens estão publicados em `https://dev-agenciaw3m.github.io/tuo-emails-mkt/` (repositório `dev-agenciaw3m/tuo-emails-mkt`). As imagens já usam URL absoluta. Links para importar no RD:
   - EMKT 1: https://dev-agenciaw3m.github.io/tuo-emails-mkt/EMKT%201/index.html
   - EMKT 2: https://dev-agenciaw3m.github.io/tuo-emails-mkt/EMKT%202/index.html
   - EMKT 3: https://dev-agenciaw3m.github.io/tuo-emails-mkt/EMKT%203/index.html
   - EMKT 4: https://dev-agenciaw3m.github.io/tuo-emails-mkt/EMKT%204/index.html
2. **Link da LP:** substitua `https://LINK-DA-LP` pelo link da landing page (aparece 2 vezes em cada arquivo: no botão comum e no fallback do Outlook).
3. **Descadastro:** o rodapé com link de descadastro e endereço é inserido pelo próprio RD Station.

## Estrutura técnica

- Layout em tabelas, 600px, estilos inline (compatível com Gmail, Outlook, Apple Mail).
- Botões "bulletproof" com fallback VML para Outlook desktop.
- Fonte Nunito Sans (Google Fonts) com fallback Arial.
- Imagens exportadas em 2x (retina) para 600px de largura.
- Responsivo: abaixo de 620px reduz margens e títulos.
