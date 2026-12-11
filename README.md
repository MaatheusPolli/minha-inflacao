# Minha inflação

Abra `dist/index.html`, mantendo os arquivos de `dist` juntos. Informe os gastos mensais e as variações de preço por categoria. O cálculo pondera cada variação pelo gasto inicial e estima o novo orçamento para o mesmo consumo.

As variações são informadas manualmente; não há índices oficiais integrados ou persistência dos dados. A estimativa não distingue alterações na quantidade consumida.

Página estática em HTML, CSS e JavaScript.

Execute `node --test tests/*.test.js` para verificar a ponderação dos gastos. A integração com índices oficiais permanece pendente.
