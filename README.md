# Saúde Vida Sudoeste — Cartão Saúde e Vida

Site estático (HTML + Tailwind CDN + JS puro, ícones Lucide), publicado pelo GitHub Pages a partir da branch `main`.

## Páginas

- `index.html`: página principal (planos, especialidades, como funciona, dúvidas).
- `atendimento-em-casa.html`: catálogo de serviços domiciliares (internação e assistência em casa), sem preços, com contratação pelo WhatsApp.

## Planos exibidos

| | Empresarial | Familiar | Sênior | Home Care |
|---|---|---|---|---|
| Mensalidade | R$ 35,00 por empregado/mês | R$ 50,00 por mês | R$ 99,00 por mês | R$ 149,90 por mês |
| Dependentes | Empregado titular + até 4 | Titular + até 4 | Informado pelo consultor | Informado pelo consultor |
| Mínimo | 3 empregados (R$ 105,00/mês) | 1 titular | 1 titular | 1 titular |

A adesão é feita por WhatsApp (77) 99171-0040, com mensagem pronta por modalidade (veja `MSG` no fim do `index.html`).

## Atualizar a tabela de consultas e exames (sem mexer no site)

A área "Consultas, exames e preços" lê o arquivo `dados/precos.json`. Enquanto ele estiver vazio, o site mostra "Tabela de preços em atualização" com o botão de WhatsApp.

1. Copie `ferramentas/modelo-precos.csv` para `ferramentas/precos.csv` e preencha no Excel (separador `;`):
   - `categoria`: `Consultas médicas`, `Exames laboratoriais`, `Diagnóstico por imagem` ou `Serviços hospitalares`
   - `nome`, `prestador` (obrigatórios), `especialidade` (opcional)
   - `valor_balcao`: valor particular da tabela oficial. Deixe vazio se não foi informado (o site não exibe nem estima)
   - `valor_negociado`: valor acertado com o parceiro (obrigatório)
   - `agendamento`, `observacao` (opcionais)
2. Rode `node ferramentas/atualizar-precos.js`.
   O script aplica a regra comercial **preço associado = valor negociado × 1,10**, valida o arquivo e grava `dados/precos.json` com a data do dia.
3. Publique só o `dados/precos.json`.

O `precos.csv` está no `.gitignore`: o valor negociado com o parceiro nunca vai para o site público.
Só entram na tabela os prestadores com autorização contratual para a regra de preço.

## Rede credenciada

Fica na seção `#rede` do `index.html`, dividida em quatro categorias. Para incluir um parceiro confirmado, acrescente um `<li>` na categoria certa.
