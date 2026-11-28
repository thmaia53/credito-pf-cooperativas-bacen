# Notas de metodologia: SCR.data (Versão 2)

## Fonte
- Banco Central do Brasil, SCR.data: https://dadosabertos.bcb.gov.br/dataset/scr_data
- Período: jan/2024 a set/2026
- Recorte: pessoa física

## Definições
- **Carteira ativa:** saldo devedor das operações em aberto (a vencer + vencido). É estoque, então não se soma entre meses.
- **Inadimplência:** saldo total das operações com alguma parcela atrasada há mais de 90 dias, dividido pela carteira ativa.
- **Ativo problemático:** o critério mudou em jan/2025. Só é exibido a partir dessa data.

## Tratamentos
- `numero_de_operacoes = -1`: provável sigilo. Trocado por `null`.
- Filtro `cliente = PF` aplicado no início do Power Query.
- O segmento "Fintech" reflete o tipo de licença, não o modelo de negócio. Por isso a análise compara cooperativas, bancos e financeiras.
