## Solicitação de licença — Issue #1

**Responsável:** Fernando Kunst ([@fernandoEK](https://github.com/fernandoEK))  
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

#### CT-INT-01 — Consultar direitos de licença do colaborador

**Nível:** integração entre o DAO original, o Doctrine e um banco MySQL local exclusivo para testes.

**Objetivo:** verificar se `getValidLeaveEntitlements()` retorna os direitos de licença correspondentes ao colaborador, ao tipo e ao período consultados.

**Relação com a jornada:** a consulta identifica direitos de licença disponíveis para o período da solicitação.

**Técnicas:** particionamento de equivalência e tabela de decisão parcial para os filtros de colaborador, tipo e período.

Na revisão de 15/11/2026, os quatro registros planejados e já executados foram explicitados na tabela abaixo. Não houve nova execução nem inclusão de novos cenários nesta revisão.

| Regra / registro | Colaborador corresponde? | Tipo corresponde? | Período se sobrepõe? | Retornar na consulta? |
| --- | --- | --- | --- | --- |
| R1 / ID 1 | Sim | Sim | Sim | Sim |
| R2 / ID 2 | Não | Sim | Sim | Não |
| R3 / ID 3 | Sim | Não | Sim | Não |
| R4 / ID 4 | Sim | Sim | Não | Não |

Os quatro registros têm saldo positivo e não estão excluídos. A tabela cobre a combinação válida e a negação isolada de cada um dos três filtros. Não cobre todas as combinações possíveis, limites de datas, saldo esgotado ou registros excluídos.

**Pré-condições:** código e dependências PHP do OrangeHRM disponíveis, MySQL iniciado, banco `orangehrm_fernando_test` criado e configuração de conexão preparada. Não é necessária uma instalação web local completa.

**Dados preparados:**
- Um direito de licença do colaborador A, tipo X, válido durante todo o período consultado.
- Um direito do colaborador B, tipo X, no mesmo período.
- Um direito do colaborador A, tipo Y, no mesmo período.
- Um direito do colaborador A, tipo X, em período totalmente separado da consulta.

**Passos:**
1. Carregar os registros no banco de teste.
2. Instanciar o DAO real.
3. Chamar `getValidLeaveEntitlements()` para o colaborador A, tipo X e período definido.
4. Conferir a quantidade e os identificadores dos registros retornados.
5. Encerrar a conexão ao final do teste, eliminando a tabela temporária e os dados preparados.

**Resultado esperado:** retornar somente o primeiro registro, correspondente ao colaborador, tipo e período consultados.

**Automação implementada:** PHP com PHPUnit, DAO e mapeamento Doctrine originais e MySQL real. O teste utiliza tabela temporária com esquema reduzido, sem chaves estrangeiras; portanto, não valida a integridade referencial nem a instalação completa. A execução está integrada ao Maven junto aos testes Java.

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

**Atualização de 15/11/2026:** implementação concluída na [Issue #3](https://github.com/masmangan/literate-lamp/issues/3). O [README](https://github.com/masmangan/literate-lamp/blob/main/fernando-kunst/README.md) contém versões, preparação e comandos de execução. Os resultados estão no [Relatório da Execução dos Testes](https://github.com/masmangan/literate-lamp/wiki/Relatorio-da-Execucao-dos-Testes). Os parágrafos seguintes preservam a organização prevista no planejamento inicial.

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

Usei o Codex (OpenAI) para auxiliar na escolha da jornada, na redação da Issue, na análise dos trechos de código e no planejamento e na redação dos casos de teste, incluindo a revisão documental de 15/11/2026 e a explicitação da tabela de decisão dos registros já utilizados.