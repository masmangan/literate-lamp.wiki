## Solicitação de licença — Issue #1

A jornada escolhida é a de um colaborador que solicita um dia de licença no OrangeHRM e consulta o pedido em **My Leave** para confirmar que ele foi registrado. Para realizar o fluxo principal, o colaborador deve estar autenticado, ter um tipo de licença disponível e saldo suficiente. Em **Leave → Apply**, ele seleciona o tipo de licença, informa a mesma data para o início e o fim, envia a solicitação e procura o pedido em **My Leave**.

### Levantamento inicial de testes existentes

O projeto externo em Playwright descreve um teste de sistema pela interface web. O roteiro inclui login, preenchimento do formulário de licença e verificação da confirmação de envio. A consulta a **My Leave** não aparece no cenário publicado. Para a jornada deste trabalho, a verificação proposta é localizar o pedido na lista e conferir se o tipo de licença e a data correspondem aos dados informados no formulário.

A documentação oficial do OrangeHRM indica o uso de PHPUnit para executar a suíte do projeto. A identificação dos tipos de teste do módulo **Leave** depende da leitura dos arquivos da versão que será usada no trabalho. Para cada caso analisado, serão registrados o cenário, as dependências utilizadas e o resultado que o teste verifica.

### Fontes consultadas

Issue de planejamento  
https://github.com/masmangan/literate-lamp/issues/1

Documentação de desenvolvimento do OrangeHRM  
https://github.com/orangehrm/orangehrm/wiki/Development

Cenário documentado no projeto externo em Playwright  
https://github.com/zafir100100/Web-Automation-on-OrangeHRM-using-Playwright#scenario

### Uso de IA

Usei o Codex (OpenAI) para auxiliar na escolha da jornada e na redação da Issue e deste levantamento inicial.