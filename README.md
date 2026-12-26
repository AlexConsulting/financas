# Contas da Casa

Controle financeiro doméstico em uma página, feito para o celular. Sem servidor e sem dependências.

## Publicar no GitHub Pages

1. Crie um repositório e envie os arquivos desta pasta.
2. Em **Settings > Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Abra o endereço no celular e use **Adicionar à Tela de Início**.

## Privacidade

- O código não contém nenhum dado pessoal. Tudo que você digita fica no armazenamento do navegador daquele aparelho.
- A página não envia dados: a política de segurança bloqueia conexões feitas pelo código (`connect-src 'none'`).
- O `.gitignore` barra `meus-dados.json` e os backups no `git add`. **O envio pelo site do GitHub ignora o `.gitignore`**, então não arraste esses arquivos para lá.
- Os dados não são criptografados. Quem usar seu celular desbloqueado consegue abri-los.
- Celular e computador não sincronizam. Para passar de um para outro, baixe o backup e restaure.

## Como as contas são feitas

- **Renda do mês**: salário líquido antes dos empréstimos, mais as entradas lançadas. É a base de todos os percentuais.
- **Empréstimos em folha**: entram como saída automática até a última parcela.
- **Compra no cartão**: aparece na categoria, mas só sai do saldo quando você lança a fatura.
- **Reserva**: (meta − guardado) ÷ meses até o prazo. Sem rendimento.

## Atualizar INSS e IRRF

As faixas ficam no objeto `TABELAS`, no início do script do `index.html`. Copie o bloco `2026`, troque o ano e os valores. Se o líquido calculado divergir do holerite, informe o líquido real na tela de salário.
