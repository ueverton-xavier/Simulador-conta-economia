# Simulador de Economia — NewSun

Simulador de proposta de energia limpa da **NewSun**. A partir de **um único dado — o valor da conta de luz** — a ferramenta monta a proposta completa para o cliente: análise de consumo, comparação da fatura atual × nova fatura, economia mês a mês, projeção de 10 anos e economia acumulada.

## Como funciona

Toda a conta acontece **no navegador de quem abre a página** (JavaScript). Não há servidor, banco de dados nem dependência externa — por isso o arquivo funciona em qualquer hospedagem estática (GitHub Pages, pen drive, e-mail) e até offline.

## Recursos

- Entrada única: valor da fatura mensal.
- Modalidades **Protect** (desconto fixo, reajuste 1,5 × IPCA, blindagem de bandeira) e **Evolux** (desconto que cresce por ano de contrato).
- Seletor de **Estado (UF)** que pré-preenche a tarifa e o reajuste médio da concessionária.
- Desconto ajustável (campo + barra + atalhos 10/12/15/20%).
- Tabela de economia ano a ano e gráfico interativo de 10 anos.
- Alerta de fatura que não compensa (por tipo de ligação: mono/bi/tri).
- Tema claro/escuro e geração de proposta em PDF.

## Uso

Abra o `index.html` no navegador — ou publique via **GitHub Pages** (Settings → Pages → branch `main` → `/root`).
