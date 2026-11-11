## Solicitação de licença — Issue #1

A jornada escolhida é a de um colaborador que solicita um dia de licença no OrangeHRM e consulta o pedido em **My Leave** para confirmar que ele foi registrado. Para realizar o fluxo principal, o colaborador deve estar autenticado, ter um tipo de licença disponível e saldo suficiente. Em **Leave → Apply**, ele seleciona o tipo de licença, informa a mesma data para o início e o fim, envia a solicitação e procura o pedido em **My Leave**.

### Levantamento inicial de testes existentes

O projeto externo em Playwright descreve um teste de sistema pela interface web. O roteiro inclui login, preenchimento do formulário de licença e verificação da confirmação de envio. A consulta a **My Leave** não aparece no cenário publicado. Para a jornada deste trabalho, a verificação proposta é localizar o pedido na lista e conferir se o tipo de licença e a data correspondem aos dados informados no formulário.

No código oficial do OrangeHRM, o método `testSearchLeaveEntitlementsSorting()`, da classe `LeaveEntitlementDaoTest`, verifica se a consulta de direitos de licença retorna os registros em ordem decrescente pelo nome do tipo de licença. O teste carrega dados de uma fixture e executa a consulta com o DAO real, por isso foi classificado como teste de integração. A verificação confere a quantidade de registros e compara cada resultado com o registro esperado na mesma posição. O caso cobre a ordenação da consulta. O envio de uma solicitação e sua exibição em **My Leave** ficam fora desse cenário.

Fonte: https://github.com/orangehrm/orangehrm/blob/main/src/plugins/orangehrmLeavePlugin/test/Dao/LeaveEntitlementDaoTest.php

### Fontes consultadas

Issue de planejamento  
https://github.com/masmangan/literate-lamp/issues/1

Documentação de desenvolvimento do OrangeHRM  
https://github.com/orangehrm/orangehrm/wiki/Development

Cenário documentado no projeto externo em Playwright  
https://github.com/zafir100100/Web-Automation-on-OrangeHRM-using-Playwright#scenario

### Uso de IA

Usei o Codex (OpenAI) para auxiliar na escolha da jornada e na redação da Issue e deste levantamento inicial.