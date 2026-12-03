# E-mails MKT | TUO+ Colaboradores de hospitais (campanha de dezembro)

| Pasta  | Assunto | Preheader | CTA |
|--------|---------|-----------|-----|
| EMKT 1 | Sua empresa pode oferecer mais cuidado à equipe | Feche agora e pague só a partir de janeiro. | Falar com especialista |
| EMKT 2 | Quanto maior sua equipe, menor o valor por colaborador | Feche agora e pague só a partir de janeiro. | Conhecer as condições |
| EMKT 3 | Sua equipe está preparada para imprevistos? | Feche agora e pague só a partir de janeiro. | Conhecer a proteção |
| EMKT 4 | Últimos dias para fechar com condição especial | Feche agora e pague só a partir de janeiro. | Solicitar proposta |

O preheader já está embutido no topo de cada `index.html` (texto oculto).

## Antes de importar no RD Station

1. **Hospedagem (GitHub Pages):** HTMLs e imagens estão publicados em `https://dev-agenciaw3m.github.io/tuo-emails-mkt/` (repositório `dev-agenciaw3m/tuo-emails-mkt`). As imagens já usam URL absoluta. Links para importar no RD:
   - EMKT 1: https://dev-agenciaw3m.github.io/tuo-emails-mkt/EMKT%201/index.html
   - EMKT 2: https://dev-agenciaw3m.github.io/tuo-emails-mkt/EMKT%202/index.html
   - EMKT 3: https://dev-agenciaw3m.github.io/tuo-emails-mkt/EMKT%203/index.html
   - EMKT 4: https://dev-agenciaw3m.github.io/tuo-emails-mkt/EMKT%204/index.html
2. **Link da LP:** os botões apontam para https://lp.tuomais.com.br/condicao-dezembro (2 vezes em cada arquivo: botão comum e fallback do Outlook).
3. **Descadastro:** o rodapé com link de descadastro e endereço é inserido pelo próprio RD Station.

## Estrutura técnica

- Layout em tabelas, 600px, estilos inline (compatível com Gmail, Outlook, Apple Mail).
- Botões "bulletproof" com fallback VML para Outlook desktop.
- Fonte Nunito Sans (Google Fonts) com fallback Arial.
- Imagens exportadas em 2x (retina) para 600px de largura.
- Responsivo: abaixo de 620px reduz margens e títulos.
