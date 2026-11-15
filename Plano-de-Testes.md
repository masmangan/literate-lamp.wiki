## Solicitação de licença — Issue #1

**Responsável:** Fernando Kunst ([@fernandoEK](https://github.com/fernandoEK))  
**Issue:** https://github.com/masmangan/literate-lamp/issues/1

### Objetivos — jornada do usuário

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

**Critérios de aceitação:**

- Dado um colaborador autenticado com saldo do tipo de licença escolhido, quando ele enviar uma solicitação de um dia com o mesmo início e fim, então o sistema confirma o envio e o pedido aparece em **My Leave** com o tipo, a data, a duração de um dia e situação **Pending Approval**.
- Dado o formulário **Leave → Apply** aberto com as datas informadas, quando o colaborador enviar a solicitação sem selecionar **Leave Type**, então o sistema exibe **Required** abaixo do campo e mantém o formulário disponível para correção.
- Dado um pedido pendente criado pelo colaborador, quando ele cancelar esse pedido, então a página de detalhes do mesmo pedido passa a apresentar **Cancelled**.

### Análise dos testes existentes

#### Tipos de teste disponíveis no código original

No commit `56e23b3b09e7af29317a0943523b825843fff527`, o arquivo `phpunit.xml` declara 22 suítes de teste, organizadas por módulo do sistema. No plugin de licenças, em `src/plugins/orangehrmLeavePlugin/test`, os testes estão separados pelo alvo que exercitam: `Api` com 24 arquivos, `Service` com 12, `Dao` com 8, além de `Entity`, `Dto` e `Entitlement`. O cliente web, escrito em Vue, usa Jest com `@vue/test-utils`.

Os testes de `Service` simulam as dependências e exercitam a lógica do serviço. Os de `Dao` carregam fixtures e consultam o banco de teste. Os de `Api` exercitam os endpoints da aplicação. Nesta contribuição foram analisados em profundidade um método de `Service` e três de `Dao`, por corresponderem aos níveis unitário e de integração dos casos planejados. Os testes de `Api` e os do cliente web não foram analisados, por estarem fora da jornada escolhida.

#### Teste de sistema externo — Playwright

O projeto externo utiliza Playwright para percorrer a interface web. Em `MyTestRunner.spec.js`, o teste realiza login e chama os métodos de navegação e preenchimento da solicitação. Em `LeavePage.js`, verifica se o texto **Apply Leave** está visível.

Como ponto positivo, o código organiza as ações em classes de página e verifica a abertura da tela. Entretanto, `applyLeave()` termina com um clique direito no botão **Apply**, escolhido pelo autor para evitar o envio e o desconto do saldo. Assim, a criação do pedido e sua exibição em **My Leave** ficam sem verificação. O teste também depende do tipo `CAN - Personal`, dos dias 27 e 28 no calendário e de seletores baseados na posição dos elementos, o que pode dificultar sua repetição quando o ambiente ou a interface mudar.

#### Teste de integração oficial — Ordenação dos direitos de licença

O método `testSearchLeaveEntitlementsSorting()`, da classe `LeaveEntitlementDaoTest`, verifica a ordenação decrescente dos direitos de licença pelo nome do tipo. O teste carrega dados de uma fixture e consulta o DAO real, sendo classificado como integração entre o DAO e o banco de teste.

Como ponto positivo, verifica a quantidade de registros e compara cada resultado com o registro esperado na mesma posição. Isso ajuda a detectar resultados incompletos e erros de ordenação. O método analisado cobre uma direção e um campo de ordenação. Ordem crescente, resultado vazio e nomes iguais são outros cenários a examinar na suíte. A leitura desse método, isoladamente, não permite concluir se esses cenários estão cobertos por outros testes.

#### Testes oficiais da consulta utilizada no CT-INT-01

No commit `56e23b3b09e7af29317a0943523b825843fff527`, `testGetValidLeaveEntitlements()` chama o DAO para o colaborador 1 e tipo 2 em dois períodos, esperando um direito correspondente em cada consulta. `testGetValidLeaveEntitlementsMultipleLeavePeriods()` mantém esses filtros e consulta intervalos que atravessam períodos de licença, verificando situações com direitos em ambos os períodos, somente no primeiro ou somente no segundo. Ambos conferem quantidade e conteúdo por meio de `_compareEntitlements()`.

Esses métodos exercitam a seleção por datas e a combinação de direitos de períodos diferentes. As consultas mantêm colaborador e tipo fixos, mas a fixture contém registros de outros colaboradores e tipos; portanto, não é correto afirmar que esses filtros estejam totalmente sem cobertura. O CT-INT-01 torna sua verificação explícita e isolada: prepara um registro divergente apenas no colaborador e outro apenas no tipo, além de um fora do período. O incremento é a clareza do isolamento de cada filtro, não uma alegação de exclusividade ou superioridade sobre a suíte oficial.

A revisão do CT-INT-01 acrescenta um registro cujo início de validade coincide com a data consultada, verificando esse ponto de fronteira inclusivo. Esse caso não representa análise completa dos limites. A análise dos testes oficiais foi feita por leitura dos dois métodos e da fixture, sem executar esses testes oficiais nesta atividade.

Fonte: [LeaveEntitlementDaoTest.php](https://github.com/orangehrm/orangehrm/blob/56e23b3b09e7af29317a0943523b825843fff527/src/plugins/orangehrmLeavePlugin/test/Dao/LeaveEntitlementDaoTest.php) e [fixture LeaveEntitlement.yml](https://github.com/orangehrm/orangehrm/blob/56e23b3b09e7af29317a0943523b825843fff527/src/plugins/orangehrmLeavePlugin/test/fixtures/LeaveEntitlement.yml).

#### Teste unitário oficial — Conversão dos nomes de status

O método `testGetLeaveStatusByNames()`, da classe `LeaveRequestServiceTest`, verifica se `SCHEDULED` é convertido para o identificador `2` e se um nome inválido provoca `InvalidArgumentException`.

Foi classificado como unitário porque simula o método que fornece os status e exercita a lógica real de conversão. Como ponto positivo, cobre uma entrada válida e uma inválida. No método analisado, há um exemplo de cada situação. Uma lista vazia e uma lista com vários status são outros casos a considerar.

A análise dos exemplos apresentados foi realizada por leitura do código. Esses testes existentes ainda não foram executados nesta atividade.

### Casos de teste planejados

#### CT-UNI-01 — Converter vários nomes de status

**Nível:** unitário.

**Objetivo:** verificar se `getLeaveStatusesByNames()`, de `LeaveRequestService`, converte vários nomes de status nos identificadores correspondentes, mantendo a ordem recebida.

**Relação com a jornada:** a conversão de status dá suporte à seleção das situações dos pedidos consultados.

**Técnica:** particionamento de equivalência: lista com nomes válidos e lista contendo nome inexistente.

**Duble:** stub parcial do próprio serviço, substituindo apenas `getAllLeaveStatusesAssoc()`, com verificação de comportamento sobre a quantidade de chamadas ao método substituído. O duble se justifica porque esse método obtém os status pelo `LeaveRequestDao`, que acessa o banco de dados; a lógica de conversão sob teste permanece a original.

**Pré-condições:** código e dependências PHP do OrangeHRM disponíveis no ambiente de teste.

**Preparação:** simular o retorno de `getAllLeaveStatusesAssoc()` com `1 => PENDING APPROVAL` e `2 => SCHEDULED`.

**Entrada:** `['SCHEDULED', 'PENDING APPROVAL']`.

**Passos:**
1. Preparar o serviço com o método de consulta dos status simulado.
2. Chamar o método real `getLeaveStatusesByNames()` com a entrada definida.
3. Comparar o retorno com o resultado esperado.

**Resultado esperado:** `[2, 1]`, mantendo a correspondência e a ordem dos nomes informados.

**Complemento da revisão — entrada inválida:** em um segundo método de teste, preparar o mesmo fornecedor de status, chamar `getLeaveStatusesByNames(['STATUS INEXISTENTE'])` e esperar `InvalidArgumentException`.

**Automação implementada:** PHP com PHPUnit, exercitando o código original do OrangeHRM. A execução está integrada ao Maven junto aos testes Java.

#### CT-INT-01 — Consultar direitos de licença do colaborador

**Nível:** integração entre o DAO original, o Doctrine e um banco MySQL local exclusivo para testes.

**Objetivo:** verificar se `getValidLeaveEntitlements()` retorna os direitos de licença correspondentes ao colaborador, ao tipo e ao período consultados.

**Relação com a jornada:** a consulta identifica direitos de licença disponíveis para o período da solicitação.

**Técnicas:** particionamento de equivalência, tabela de decisão parcial para os filtros de colaborador, tipo e período, e análise de valor limite no início da validade.

Na revisão documental de 15/11/2026, os quatro registros então existentes foram explicitados na tabela, sem nova execução. Na revisão da Issue #8, foi acrescentado R5, com nova execução registrada no Relatório.

| Regra / registro | Colaborador corresponde? | Tipo corresponde? | Período se sobrepõe? | Retornar na consulta? |
| --- | --- | --- | --- | --- |
| R1 / ID 1 | Sim | Sim | Sim | Sim |
| R2 / ID 2 | Não | Sim | Sim | Não |
| R3 / ID 3 | Sim | Não | Sim | Não |
| R4 / ID 4 | Sim | Sim | Não | Não |
| R5 / ID 5 — início da validade igual à data consultada | Sim | Sim | Sim | Sim |

Os cinco registros têm saldo positivo e não estão excluídos. A tabela cobre a combinação válida e a negação isolada de cada um dos três filtros. R5 acrescenta a verificação de um ponto de fronteira: `from_date = 2026-11-30`, igual à data consultada, com inclusão esperada. A técnica adicional é análise de valor limite nesse ponto específico. R5 repete a combinação lógica de R1 e não constitui uma regra lógica independente. Não são cobertos todos os limites, todas as combinações possíveis, saldo esgotado ou registros excluídos.

**Pré-condições:** código e dependências PHP do OrangeHRM disponíveis, MySQL iniciado, banco `orangehrm_fernando_test` criado e configuração de conexão preparada. Não é necessária uma instalação web local completa.

**Dados preparados:**
- Um direito de licença do colaborador A, tipo X, válido durante todo o período consultado.
- Um direito do colaborador B, tipo X, no mesmo período.
- Um direito do colaborador A, tipo Y, no mesmo período.
- Um direito do colaborador A, tipo X, em período totalmente separado da consulta.
- Na revisão, um direito do colaborador A, tipo X, válido de 30/11/2026 a 31/12/2026, iniciando exatamente na data consultada.

**Passos:**
1. Carregar os registros no banco de teste.
2. Instanciar o DAO real.
3. Chamar `getValidLeaveEntitlements()` para o colaborador A, tipo X e período definido.
4. Conferir a quantidade e os identificadores dos registros retornados.
5. Encerrar a conexão ao final do teste, eliminando a tabela temporária e os dados preparados.

Os passos seguem o roteiro de teste de integração com banco de dados trabalhado na disciplina: garantir o estado inicial adequado, conectar ao banco, aplicar os casos de teste, encerrar a conexão e verificar os resultados. O banco utilizado é específico para testes, independente de qualquer instalação de produção.

**Resultado esperado após a revisão:** retornar os IDs `[1, 5]`, em ordem crescente: o registro válido original e o registro no limite inicial inclusivo. O resultado original `[1]` corresponde à versão anterior com quatro registros.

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

**Automação implementada:** Java, Selenium WebDriver e JUnit, com execução pelo Maven.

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

**Resultado esperado:** o envio apresenta aviso de sucesso; o pedido aparece em **My Leave**, identificado pelo comentário único, com o tipo, a data, a duração de um dia e situação **Pending Approval**. Após o cancelamento, a página de detalhes do mesmo identificador do pedido apresenta **Cancelled**. A limpeza de segurança tenta cancelar um pedido remanescente após falha, sem substituir o erro original; seu sucesso não é garantido se a interface estiver indisponível.

**Automação implementada:** Java, Selenium WebDriver e JUnit, com execução pelo Maven.

### Organização da implementação

**Atualização de 15/11/2026:** implementação concluída na [Issue #3](https://github.com/masmangan/literate-lamp/issues/3). O [README](https://github.com/masmangan/literate-lamp/blob/main/fernando-kunst/README.md) contém versões, preparação e comandos de execução. Os resultados estão no [Relatório da Execução dos Testes](https://github.com/masmangan/literate-lamp/wiki/Relatorio-da-Execucao-dos-Testes). Os parágrafos seguintes preservam a organização prevista no planejamento inicial.

Os arquivos produzidos serão armazenados em uma pasta com o nome do participante no repositório compartilhado. A implementação será registrada em uma Issue própria antes de seu início.

A versão do OrangeHRM, os dados concretos, as dependências e os comandos de execução serão registrados durante a preparação do ambiente. Os resultados e as evidências serão publicados no **Relatório da Execução dos Testes**.

### Fontes consultadas

Código e testes oficiais do OrangeHRM:

- https://github.com/orangehrm/orangehrm/blob/56e23b3b09e7af29317a0943523b825843fff527/src/plugins/orangehrmLeavePlugin/test/Dao/LeaveEntitlementDaoTest.php
- https://github.com/orangehrm/orangehrm/blob/56e23b3b09e7af29317a0943523b825843fff527/src/plugins/orangehrmLeavePlugin/test/Service/LeaveRequestServiceTest.php
- https://github.com/orangehrm/orangehrm/blob/56e23b3b09e7af29317a0943523b825843fff527/src/plugins/orangehrmLeavePlugin/Service/LeaveRequestService.php
- https://github.com/orangehrm/orangehrm/blob/56e23b3b09e7af29317a0943523b825843fff527/src/plugins/orangehrmLeavePlugin/config/routes.yaml
- https://github.com/orangehrm/orangehrm/wiki/5.x-development-guide

Projeto externo em Playwright:

- https://github.com/zafir100100/Web-Automation-on-OrangeHRM-using-Playwright
- https://github.com/zafir100100/Web-Automation-on-OrangeHRM-using-Playwright/blob/master/tests/MyTestRunner.spec.js
- https://github.com/zafir100100/Web-Automation-on-OrangeHRM-using-Playwright/blob/master/pages/LeavePage.js

Servidor de demonstração:

- https://opensource-demo.orangehrmlive.com/web/index.php/auth/login

### Uso de IA

Usei o Codex (OpenAI) para auxiliar na escolha da jornada, na redação da Issue, na análise dos trechos de código e no planejamento e na redação dos casos de teste, incluindo a revisão documental de 15/11/2026 e a explicitação da tabela de decisão dos registros já utilizados.

### Revisão posterior à implementação — Issue #8

A [Issue #8](https://github.com/masmangan/literate-lamp/issues/8) registra as correções posteriores à #3. Os testes PHP revisados passaram localmente em 15/11/2026: `OK (3 tests, 6 assertions)`. A execução integrada pelo participante terminou em 15/11/2026 às 17h48min14s: dois testes Java sem falhas ou erros, PHPUnit com `OK (3 tests, 6 assertions)` e `BUILD SUCCESS`. O relatório de execução registra a duração, as ocorrências de preparação e o resultado da revisão. A revisão independente foi apoiada pelo Claude Code e as correções pelo Codex (OpenAI).