# Sistema de Bar: frente de caixa offline

Aplicativo desktop para controlar comandas, pagamentos, fiado e estoque de um bar. **Funciona sem internet** e guarda os dados em arquivos de texto no próprio computador.

![Tela de venda com uma comanda aberta](docs/venda.png)

## Funcionalidades

- **Comandas:** abrir, renomear, aplicar desconto, cancelar e dividir a conta por pessoa
- **Venda:** busca de produto por nome ou código de barras, com preço ajustável por comanda
- **Pagamentos:** parcial ou total, com cálculo de troco
- **Fiado:** registro, quitação e cancelamento
- **Estoque:** baixa automática ao registrar o pagamento
- **Despesas:** cadastro, edição e exclusão
- **Relatórios:** vendas por período, com exportação em PDF

<details>
<summary>Ver a tela de produtos</summary>

![Cadastro de produtos](docs/produtos.png)

</details>

## Tecnologias

Electron, TypeScript, Node.js, HTML, CSS e JavaScript. Testes com o test runner do Node e Playwright.

## Decisões técnicas

- **Arquivos TXT em vez de banco de dados:** instalação simples e funcionamento totalmente offline
- **Regras de negócio separadas da interface:** cada área tem seu serviço, o que permite testar sem abrir o aplicativo
- **Isolamento no Electron:** `contextIsolation` ativo e comunicação com a interface por um script de preload

## Como rodar

Requisito: Node.js.

```bash
git clone https://github.com/luanhirai/ComandaElectron.git
cd ComandaElectron
npm install
npm start
```

Para usar outra pasta de dados, defina a variável `BAR_DB_DIR`.

## Testes

```bash
npm test
```

Os testes cobrem as regras de comandas, pagamentos, fiado, estoque, despesas e relatórios, além de um fluxo completo pela interface.

## Autor

Luan Hirai · [LinkedIn](https://br.linkedin.com/in/luan-hirai) · [GitHub](https://github.com/luanhirai)
