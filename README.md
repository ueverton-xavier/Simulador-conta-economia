# Simulador de Economia — NewSun

Ferramentas de proposta de energia limpa da **NewSun**. A partir do **valor da conta de luz** (e do estado), montam a proposta de economia — sem servidor nem banco de dados: tudo roda no navegador de quem abre a página.

## Páginas

- **`index.html`** — *Cockpit do vendedor* (uso interno). Tela única: o vendedor informa fatura + estado e vê nova conta, economia e o gráfico de economia acumulada por ano. Desconto fixo de 15%.
- **`cliente.html`** — *Versão do cliente*. Proposta completa: consumo, comparação de faturas, projeção de 10 anos, modalidades Protect/Evolux, tabela ano a ano e geração de PDF.

## Como funciona

Toda a conta acontece **no navegador** (JavaScript). Sem dependência externa — funciona em qualquer hospedagem estática (GitHub Pages, pen drive, e-mail) e até offline. A tarifa e o reajuste vêm por **estado (UF)**.

## Uso

Abra o arquivo desejado no navegador, ou publique via **GitHub Pages** (Settings → Pages → branch `main` → `/root`). O site serve o `index.html` na raiz.
