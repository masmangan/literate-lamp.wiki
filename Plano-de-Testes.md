## Solicitação de licença — Issue #1

**Responsável:** @fernandoEK  
**Issue:** https://github.com/masmangan/literate-lamp/issues/1

### Jornada do usuário

Como colaborador, quero solicitar um dia de licença e consultar o pedido em **My Leave** para confirmar seu registro e acompanhar sua situação.

**Pré-condições:** colaborador autenticado, tipo de licença disponível, saldo suficiente e um dia útil sem conflito com outro pedido.

**Fluxo principal:**
1. Acessar **Leave → Apply**.
2. Selecionar o tipo de licença.
3. Informar a mesma data de início e fim, com duração de um dia completo.
4. Enviar a solicitação.
5. Acessar **My Leave** e localizar o pedido.
6. Conferir o tipo de licença, a data e a duração.

**Fluxo alternativo — Tipo de licença obrigatório:** o colaborador informa as datas, mantém **Leave Type** sem seleção e clica em **Apply**. O sistema exibe **Required** abaixo do campo e mantém o formulário disponível para correção. A mensagem foi observada em uma verificação manual no servidor de demonstração.

### Análise dos testes existentes

#### Teste de sistema externo — Playwright

O projeto externo utiliza Playwright para percorrer a interface web. Em `MyTestRunner.spec.js`, o teste realiza login e chama os métodos de navegação e preenchimento da solicitação. Em `LeavePage.js`, verifica se o texto **Apply Leave** está visível.

Como ponto positivo, o código organiza as ações em classes de página e verifica a abertura da tela. Entretanto, `applyLeave()` termina com um clique direito no botão **Apply**, escolhido pelo autor para evitar o envio e o desconto do saldo. Assim, a criação do pedido e sua exibição em **My Leave** ficam sem verificação. O teste também depende do tipo `CAN - Personal`, dos dias 27 e 28 no calendário e de seletores baseados na posição dos elementos, o que pode dificultar sua repetição quando o ambiente ou a interface mudar.

#### Teste de integração oficial — Ordenação dos direitos de licença

O método `testSearchLeaveEntitlementsSorting()`, da classe `LeaveEntitlementDaoTest`, verifica a ordenação decrescente dos direitos de licença pelo nome do tipo. O teste carrega dados de uma fixture e consulta o DAO real, sendo classificado como integração entre o DAO e o banco de teste.

Como ponto positivo, verifica a quantidade de registros e compara cada resultado com o registro esperado na mesma posição. Isso ajuda a detectar resultados incompletos e erros de ordenação. O método analisado cobre uma direção e um campo de ordenação. Ordem crescente, resultado vazio e nomes iguais são outros cenários a examinar na suíte. A leitura desse método, isoladamente, não permite concluir se esses cenários estão cobertos por outros testes.

#### Teste unitário oficial — Conversão dos nomes de status

O método `testGetLeaveStatusByNames()`, da classe `LeaveRequestServiceTest`, verifica se `SCHEDULED` é convertido para o identificador `2` e se um nome inválido provoca `InvalidArgumentException`.

Foi classificado como unitário porque simula o método que fornece os status e exercita a lógica real de conversão. Como ponto positivo, cobre uma entrada válida e uma inválida. No método analisado, há um exemplo de cada situação. Uma lista vazia e uma lista com vários status são outros casos a considerar.

A análise dos três exemplos foi realizada por leitura do código. Esses testes existentes ainda não foram executados nesta atividade.

### Casos de teste planejados

#### CT-UNI-01 — Converter vários nomes de status

**Nível:** unitário.

**Objetivo:** verificar se `getLeaveStatusesByNames()`, de `LeaveRequestService`, converte vários nomes de status nos identificadores correspondentes, mantendo a ordem recebida.

**Relação com a jornada:** a conversão de status dá suporte à seleção das situações dos pedidos consultados.

**Técnica:** particionamento de equivalência, considerando uma lista com vários nomes válidos.

**Pré-condições:** código e dependências PHP do OrangeHRM disponíveis no ambiente de teste.

**Preparação:** simular o retorno de `getAllLeaveStatusesAssoc()` com `1 => PENDING APPROVAL` e `2 => SCHEDULED`.

**Entrada:** `['SCHEDULED', 'PENDING APPROVAL']`.

**Passos:**
1. Preparar o serviço com o método de consulta dos status simulado.
2. Chamar o método real `getLeaveStatusesByNames()` com a entrada definida.
3. Comparar o retorno com o resultado esperado.

**Resultado esperado:** `[2, 1]`, mantendo a correspondência e a ordem dos nomes informados.

**Automação planejada:** PHP com PHPUnit, exercitando o código original do OrangeHRM. A execução será integrada ao Maven junto aos testes Java.

#### CT-INT-01 — Criar e consultar um pedido pela API

**Nível proposto:** integração entre o cliente de teste Java e a API real do OrangeHRM, verificando o registro e a recuperação do pedido.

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

**Detalhes a confirmar na implementação:** autenticação, corpo da requisição, códigos HTTP, campos da resposta e procedimento de cancelamento. A classificação como integração considera a comunicação entre o cliente e a API. O teste pela API também pode ser classificado como teste de sistema, conforme a definição adotada na disciplina.

#### CT-SIS-01 — Tipo de licença obrigatório

**Nível:** sistema.

**Objetivo:** verificar a validação do campo obrigatório **Leave Type**.

**Técnica:** particionamento de equivalência, utilizando a entrada inválida “tipo de licença sem seleção”.

**Pré-condições:** usuário autenticado e formulário **Leave → Apply** aberto.

**Dados:** **Leave Type** sem seleção e datas de início e fim iguais, em um dia útil válido.

**Passos:**
1. Informar as datas de início e fim.
2. Manter **Leave Type** em **-- Select --**.
3. Clicar no botão **Apply** do formulário.

**Resultado esperado:** exibir **Required** abaixo de **Leave Type** e manter o formulário disponível para correção.

**Automação planejada:** Java, Selenium WebDriver e JUnit, com execução pelo Maven.

#### CT-SIS-02 — Solicitar um dia de licença e consultar o pedido

**Nível:** sistema.

**Objetivo:** verificar se um pedido válido é registrado e aparece em **My Leave**.

**Técnica:** particionamento de equivalência, utilizando dados válidos.

**Pré-condições:** usuário autenticado, tipo de licença disponível, saldo suficiente e um dia útil sem conflito com outro pedido.

**Dados:** tipo de licença disponível, mesma data de início e fim e comentário que identifique a execução do teste.

**Passos:**
1. Acessar **Leave → Apply**.
2. Selecionar o tipo de licença.
3. Informar a mesma data de início e fim, com duração de um dia completo.
4. Preencher o comentário e clicar em **Apply**.
5. Acessar **My Leave** e ajustar os filtros para incluir a data solicitada.
6. Localizar o pedido e conferir seus dados.
7. Cancelar o pedido criado pelo teste ao finalizar.

**Resultado esperado:** o pedido aparece em **My Leave** com o tipo de licença, a data e a duração de um dia correspondentes aos dados enviados.

**Automação planejada:** Java, Selenium WebDriver e JUnit, com execução pelo Maven.

### Organização da implementação

Os arquivos produzidos serão armazenados em uma pasta com o nome do participante no repositório compartilhado. A implementação será registrada em uma Issue própria antes de seu início.

A versão do OrangeHRM, os dados concretos, as dependências e os comandos de execução serão registrados durante a preparação do ambiente. Os resultados e as evidências serão publicados no **Relatório da Execução dos Testes**.

### Fontes consultadas

Código e testes oficiais do OrangeHRM:

- https://github.com/orangehrm/orangehrm/blob/main/src/plugins/orangehrmLeavePlugin/test/Dao/LeaveEntitlementDaoTest.php
- https://github.com/orangehrm/orangehrm/blob/main/src/plugins/orangehrmLeavePlugin/test/Service/LeaveRequestServiceTest.php
- https://github.com/orangehrm/orangehrm/blob/main/src/plugins/orangehrmLeavePlugin/Service/LeaveRequestService.php
- https://github.com/orangehrm/orangehrm/blob/main/src/plugins/orangehrmLeavePlugin/config/routes.yaml
- https://github.com/orangehrm/orangehrm/wiki/5.x-development-guide

Projeto externo em Playwright:

- https://github.com/zafir100100/Web-Automation-on-OrangeHRM-using-Playwright
- https://github.com/zafir100100/Web-Automation-on-OrangeHRM-using-Playwright/blob/master/tests/MyTestRunner.spec.js
- https://github.com/zafir100100/Web-Automation-on-OrangeHRM-using-Playwright/blob/master/pages/LeavePage.js

Servidor de demonstração:

- https://opensource-demo.orangehrmlive.com/web/index.php/auth/login

### Uso de IA

Usei o Codex (OpenAI) para auxiliar na escolha da jornada, na redação da Issue, na análise dos trechos de código e no planejamento e na redação dos casos de teste.