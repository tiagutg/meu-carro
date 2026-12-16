# Meu Carro

App para controlar os gastos do carro direto no celular. Funciona como PWA: dá para adicionar à tela de início do iPhone e usar em tela cheia, inclusive sem internet.

## Funcionalidades

- Custo do carro no mês, com a divisão entre quem pagou
- Contas do carro: financiamento parcelado, seguro, IPVA e licenciamento, com avisos de atraso
- Abastecimentos por uso (trabalho, Uber, lazer) e por quem pagou
- Consumo em km por litro, gasto de gasolina por km e preço médio do litro
- Manutenções periódicas por km e por data, com aviso quando estiver perto do prazo
- Lista de manutenções pendentes com valor previsto
- Registro do dia de Uber: horário de início e fim, km do painel, gasolina colocada e ganhos, com o que sobrou no dia e por hora
- Lucro do Uber em três níveis (depois da gasolina, do desgaste e das contas do carro), com a gasolina estimada pelos km rodados
- Ganho e lucro por km e por hora, gráfico dia a dia, melhores dias da semana e meta semanal para cobrir o carro
- Formulário separado (`#abastecer`) para outra pessoa enviar abastecimentos pelo WhatsApp, importados por código
- Resumo mensal para o app Minhas Contas
- Histórico com busca e filtros, exportação para planilha (CSV) e avisos no Calendário (.ics)
- Desfazer, backup e restauração, tema claro, escuro ou automático

## Privacidade

Os dados ficam salvos apenas no navegador do aparelho (localStorage). Nada é enviado para servidor.

## Tecnologias

HTML, CSS e JavaScript puros, sem dependências, com manifest e service worker para funcionar como PWA.
