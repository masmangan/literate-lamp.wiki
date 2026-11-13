## Solicitação de licença — Issue #1

A jornada escolhida é a de um colaborador que solicita um dia de licença no OrangeHRM e consulta o pedido em **My Leave** para confirmar que ele foi registrado. Para realizar o fluxo principal, o colaborador deve estar autenticado, ter um tipo de licença disponível e saldo suficiente. Em **Leave → Apply**, ele seleciona o tipo de licença, informa a mesma data para o início e o fim, envia a solicitação e procura o pedido em **My Leave**.

### Fluxo alternativo — Tipo de licença obrigatório

O colaborador informa as datas de início e fim, mantém o campo **Leave Type** sem seleção e clica em **Apply**. O sistema exibe a mensagem **Required** abaixo do campo, indicando que é necessário selecionar um tipo de licença para continuar.

### Levantamento inicial de testes existentes

O projeto externo utiliza Playwright para executar um teste de sistema pela interface web. No arquivo `MyTestRunner.spec.js`, o teste realiza login e chama os métodos de navegação e preenchimento da solicitação. Em `LeavePage.js`, há uma verificação de que o texto “Apply Leave” está visível. O método `applyLeave()` preenche o formulário e termina com um clique direito no botão Apply, escolhido pelo autor para evitar o envio e o desconto do saldo. Assim, o código analisado cobre a abertura da tela e o preenchimento, mas deixa sem verificação a criação do pedido e sua exibição em **My Leave**. Outra limitação é a dependência do tipo de licença `CAN - Personal`, de dias fixos no calendário e de seletores baseados na posição dos elementos.

No código oficial do OrangeHRM, o método `testSearchLeaveEntitlementsSorting()`, da classe `LeaveEntitlementDaoTest`, verifica se a consulta de direitos de licença retorna os registros em ordem decrescente pelo nome do tipo de licença. O teste carrega dados de uma fixture e executa a consulta com o DAO real, por isso foi classificado como teste de integração. A verificação confere a quantidade de registros e compara cada resultado com o registro esperado na mesma posição. O caso cobre a ordenação da consulta. O envio de uma solicitação e sua exibição em **My Leave** ficam fora desse cenário.

Como ponto positivo, o teste oficial utiliza dados preparados em uma fixture e verifica tanto a quantidade de registros quanto a correspondência entre as posições das listas esperada e retornada. Essas verificações ajudam a detectar resultados incompletos e erros de ordenação. O método analisado cobre a ordem decrescente pelo nome do tipo de licença. Para avaliar a cobertura dessa consulta, também seria necessário verificar casos com ordem crescente, resultado vazio e nomes iguais. Esses cenários não aparecem no método analisado, mas podem estar presentes em outros testes da suíte.

Também foi analisado o método `testGetLeaveStatusByNames()`, da classe `LeaveRequestServiceTest`. Ele verifica se o nome de status `SCHEDULED` é convertido para o identificador `2` e se um nome inválido provoca uma `InvalidArgumentException`. O caso foi classificado como teste unitário porque simula o método que fornece os status, isolando a lógica de conversão. Como ponto positivo, cobre entradas válidas e inválidas. No método analisado, há apenas um exemplo de cada situação. Outros casos a considerar são uma lista vazia e uma lista com vários status.

Fonte: https://github.com/orangehrm/orangehrm/blob/main/src/plugins/orangehrmLeavePlugin/test/Dao/LeaveEntitlementDaoTest.php

### Casos de teste planejados

#### CT-UNI-01 — Converter vários nomes de status

**Nível:** unitário.

**Objetivo:** verificar se `getLeaveStatusesByNames()`, de `LeaveRequestService`, converte vários nomes de status nos identificadores correspondentes, mantendo a ordem recebida.

**Relação com a jornada:** os status são usados para identificar a situação dos pedidos acompanhados pelo colaborador.

**Técnica:** particionamento de equivalência, considerando uma lista com vários nomes válidos.

**Preparação:** simular o retorno de `getAllLeaveStatusesAssoc()` com `1 => PENDING APPROVAL` e `2 => SCHEDULED`.

**Entrada:** `['SCHEDULED', 'PENDING APPROVAL']`.

**Passos:**
1. Preparar o serviço com o método de consulta dos status simulado.
2. Chamar o método real `getLeaveStatusesByNames()` com a entrada definida.
3. Comparar o retorno com o resultado esperado.

**Resultado esperado:** `[2, 1]`, mantendo a correspondência e a ordem dos nomes informados.

**Automação planejada:** PHP com PHPUnit, exercitando o código original do OrangeHRM. A execução será integrada ao Maven junto aos testes Java.

#### CT-SIS-02 — Solicitar um dia de licença e consultar o pedido

**Nível:** sistema.

**Objetivo:** verificar se um pedido válido é registrado e aparece em My Leave.

**Técnica:** particionamento de equivalência, utilizando dados válidos.

**Pré-condições:** usuário autenticado, tipo de licença disponível, saldo suficiente e um dia útil sem conflito com outro pedido.

**Dados:** tipo de licença disponível, mesma data de início e fim e comentário que identifique a execução do teste.

**Passos:**
1. Acessar Leave → Apply.
2. Selecionar o tipo de licença.
3. Informar a mesma data de início e fim, com duração de um dia completo.
4. Preencher o comentário e clicar em Apply.
5. Acessar My Leave e ajustar os filtros para incluir a data solicitada.
6. Localizar o pedido e conferir seus dados.

**Resultado esperado:** o pedido aparece em My Leave com o tipo de licença, a data e a duração de um dia correspondentes aos dados enviados.

**Automação planejada:** Java, Selenium WebDriver e JUnit, com execução pelo Maven.

**Entradas e resultados esperados:**

- `['PENDING APPROVAL']` deve retornar `[1]`.
- `['PENDING APPROVAL', 'SCHEDULED']` deve retornar `[1, 2]`.
- `['INVALID STATUS NAME']` deve lançar `InvalidArgumentException`.

**Procedimento:** preparar o serviço com a dependência simulada, chamar o método para cada entrada e verificar o retorno ou a exceção.

**Relação com a jornada:** os status identificam a situação dos pedidos que o colaborador acompanha.

#### CT-INT-01 — Criar e consultar um pedido pela API

**Nível proposto:** integração, verificando a comunicação da automação Java com a API real do OrangeHRM e a recuperação do pedido criado.

**Objetivo:** verificar se um pedido enviado pela API pode ser consultado com os dados correspondentes.

**Técnica:** particionamento de equivalência, utilizando uma solicitação válida.

**Pré-condições:** sessão autenticada, tipo de licença disponível, saldo suficiente e um dia útil sem conflito com outro pedido.

**Dados:** identificador de um tipo de licença válido, datas de início e fim iguais e duração de um dia completo.

**Passos:**
1. Preparar a autenticação e os dados da solicitação.
2. Enviar o pedido por POST para `/api/v2/leave/leave-requests`.
3. Obter o identificador do pedido criado.
4. Consultar o pedido por GET em `/api/v2/leave/leave-requests/{leaveRequestId}`.
5. Comparar os dados consultados com os dados enviados.
6. Cancelar o pedido criado pelo teste ao finalizar.

**Resultado esperado:** a criação é aceita e a consulta retorna o mesmo pedido, com tipo de licença, datas e duração correspondentes aos dados enviados.

**Automação planejada:** Java, JUnit e REST Assured, com execução pelo Maven.

**Detalhes a confirmar na implementação:** formato do corpo da requisição, autenticação, códigos HTTP e procedimento de cancelamento.

### Fontes consultadas

Issue de planejamento  
https://github.com/masmangan/literate-lamp/issues/1

Documentação de desenvolvimento do OrangeHRM  
https://github.com/orangehrm/orangehrm/wiki/Development

Cenário documentado no projeto externo em Playwright  
https://github.com/zafir100100/Web-Automation-on-OrangeHRM-using-Playwright#scenario

Teste externo — MyTestRunner.spec.js
https://github.com/zafir100100/Web-Automation-on-OrangeHRM-using-Playwright/blob/master/tests/MyTestRunner.spec.js

Página de solicitação de licença — LeavePage.js
https://github.com/zafir100100/Web-Automation-on-OrangeHRM-using-Playwright/blob/master/pages/LeavePage.js

### Uso de IA

Usei o Codex (OpenAI) para auxiliar na escolha da jornada e na redação da Issue e deste levantamento inicial.