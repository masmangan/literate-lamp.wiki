## Solicitação de licença — Fernando Kunst

### CT-SIS-01 — Tipo de licença obrigatório

**Data:** 14/11/2026.

**Ambiente:** demonstração pública do OrangeHRM OS 5.9, Chrome 157, OpenJDK 24, Selenium 4.52.0 e JUnit 5.11.4. Execução pelo Maven.

**Preparação:** foram atribuídos 2 dias de CAN - Personal ao colaborador John Doe, no período de 2026, para disponibilizar o formulário de solicitação.

**Procedimento:** acessar Leave → Apply, preencher as datas de início e fim, manter Leave Type sem seleção e clicar em Apply.

**Resultado esperado:** exibir Required abaixo de Leave Type e manter o formulário disponível para correção.

**Resultado observado:** a mensagem Required foi exibida e o formulário permaneceu disponível.

**Situação:** passou.

**Resumo do Maven:**

```text
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

**Ocorrência durante a preparação:** inicialmente, a conta estava sem direitos de licença disponíveis e a tela exibia No Leave Types with Leave Balance. Após preparar o saldo, o teste passou. A ocorrência foi identificada como uma pré-condição ausente no ambiente. Nenhum defeito do OrangeHRM foi identificado neste caso.

**Código do teste:**  
https://github.com/masmangan/literate-lamp/commit/4c31b4848fbee847bbfe4abe173933dbd85be5a2

### Evidência da execução

<img width="2320" height="856" alt="image" src="https://github.com/user-attachments/assets/2f35d361-dd6b-4cac-ad0a-bd647ae39dea" />

### CT-SIS-02 — Solicitar um dia de licença e consultar o pedido

**Data:** 14/11/2026.

**Ambiente:** demonstração pública do OrangeHRM OS 5.9, Chrome 157, OpenJDK 24, Selenium 4.52.0 e JUnit 5.11.4.

**Preparação:** colaborador John Doe com 2 dias de CAN - Personal disponíveis no período de 2026 e sem pedido ativo conflitante para a data escolhida.

**Dados:** CAN - Personal, início e fim em 30/11/2026, duração de um dia completo e comentário com identificador gerado para a execução.

**Procedimento:** autenticar, enviar a solicitação, acessar My Leave, filtrar pela data e conferir o pedido. Ao finalizar, cancelar o pedido criado.

**Resultado esperado:** localizar o pedido com o tipo, a data e a duração informados e realizar seu cancelamento.

**Resultado observado em 14/11/2026:** o teste localizou o pedido pendente, conferiu o tipo, a data e a duração de 1 dia e executou o cancelamento. Naquela versão, a verificação procurava um registro com os mesmos dados e status Cancelled, sem identificar exclusivamente o pedido recém-criado. Essa limitação foi corrigida em 15/11/2026, conforme a reexecução registrada abaixo.

**Situação em 14/11/2026:** passou na execução observada, com a limitação histórica descrita acima. Para a versão corrigida, consultar os registros de 15/11/2026.

**Validação conjunta pelo Maven:**

```text
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

**Observação do ambiente:** foi exibido um aviso de compatibilidade entre o CDP 157 do Chrome e o suporte CDP 156 do Selenium. A execução dos dois testes terminou com sucesso.

**Código do teste:**  
https://github.com/masmangan/literate-lamp/commit/12413b78442acb4cdb7406834d56f00902f4930b

#### Reexecução após correção — 15/11/2026

Durante a reexecução, ocorreu uma falha de sincronização ao abrir o menu do pedido. A classe foi ajustada para localizar novamente os elementos após atualizações da lista e identificar o pedido pelo comentário único da execução.

A confirmação do cancelamento passou a consultar a página de detalhes do mesmo identificador do pedido. Na execução conjunta das 12h48, o pedido 188 foi confirmado como Cancelled.

Resultado pelo Maven:

```text
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

O aviso de compatibilidade CDP entre Selenium e Chrome permaneceu no console. Os dois testes de sistema passaram nessa execução.

### Execução integrada pelo Maven — 15/11/2026

A execução terminou às 14h54, com duração de 31,532 segundos e resultado BUILD SUCCESS.

**Ambiente desta execução:** macOS ARM64, Java 27 no terminal (compilação para Java 17), Maven 3.10.0, Chrome 157, Selenium 4.52.0, JUnit 5.11.4, PHP 8.3.36, Composer 2.11.2, PHPUnit 9.6.16 e MySQL 8.4.13. Os testes de sistema acessaram o OrangeHRM OS 5.9 de demonstração. Para os testes PHP, foi utilizado o código original no commit `56e23b3b09e7af29317a0943523b825843fff527`.

**Reprodução:** os pré-requisitos, os dados de conexão e os comandos estão no [README de Fernando Kunst](https://github.com/masmangan/literate-lamp/blob/main/fernando-kunst/README.md). Implementação registrada na [Issue #3](https://github.com/masmangan/literate-lamp/issues/3).

| Caso | Verificação | Resultado |
| --- | --- | --- |
| CT-UNI-01 | Converter nomes de status em identificadores, preservando a ordem. | Passou |
| CT-INT-01 | Filtrar direitos de licença por colaborador, tipo e período usando o DAO original. | Passou |
| CT-SIS-01 | Verificar a obrigatoriedade de Leave Type. | Passou |
| CT-SIS-02 | Solicitar um dia de licença, consultar em My Leave e cancelar o pedido criado. | Passou |

Os testes de sistema foram executados com Java, Selenium e JUnit. Os testes unitário e de integração foram executados com PHPUnit, acionado pelo Maven.

**Resultado do PHPUnit:** OK (2 tests, 4 assertions).

**Resultado final do Maven:** BUILD SUCCESS.

<img width="1454" height="486" alt="image" src="https://github.com/user-attachments/assets/ae3a409f-4dba-40aa-9b26-521b85b2426c" />


#### Detalhamento dos casos PHP

**CT-UNI-01:** o método original `getLeaveStatusesByNames()` recebeu `['SCHEDULED', 'PENDING APPROVAL']`, com o fornecedor de status simulado retornando `1 => PENDING APPROVAL` e `2 => SCHEDULED`. O retorno observado foi `[2, 1]`, conforme esperado. O teste também verificou uma chamada ao fornecedor simulado.

**CT-INT-01:** o DAO original consultou o colaborador 101, tipo 1 e período de 30/11/2026 a 30/11/2026. Foram preparados quatro registros: ID 1 correspondente aos três filtros; ID 2 de outro colaborador; ID 3 de outro tipo; ID 4 com validade em 2025. O retorno observado foi somente `[1]`, conforme esperado. Também foi verificado o nome do banco utilizado. Esses registros correspondem às quatro regras da tabela de decisão parcial explicitada na revisão do plano de 15/11/2026.

#### Ajustes na automação

Nas execuções anteriores, o teste leu uma coluna incorreta ao verificar a duração do pedido e apresentou StaleElementReferenceException durante a atualização da tabela.

A automação foi corrigida para localizar a coluna pelo título Number of Days e buscar novamente os elementos quando suas referências ficarem inválidas. Essas falhas não comprovam defeitos do OrangeHRM.

#### Limitações

O teste de integração utiliza o DAO e o mapeamento Doctrine originais, conectados ao MySQL local. Na execução das 14h54, foram inseridos quatro registros em uma tabela temporária com esquema reduzido e sem chaves estrangeiras. O caso verifica os filtros da consulta, mas não valida a integridade referencial nem a instalação completa do sistema.

Os testes de sistema utilizam a demonstração pública do OrangeHRM. Seus dados podem ser alterados por outros usuários ou reinicializados.

#### Conclusão desta execução

Os quatro casos implementados passaram na execução integrada. Não foi confirmado defeito do OrangeHRM nos cenários exercitados. As falhas anteriores descritas neste relatório foram relacionadas à preparação do ambiente e à automação. Esse resultado se limita aos casos e às condições registrados e não demonstra ausência de defeitos no restante do sistema.

#### Uso de IA

Foi utilizado o Codex, da OpenAI, como apoio à elaboração dos testes, configuração do Maven, diagnóstico de erros e redação da documentação. Os testes foram executados pelo participante.

### Revisão posterior — Issue #8 (15/11/2026)

**Situação:** revisão validada por nova execução integrada do participante, concluída às 17h48min14s em 15/11/2026, conforme o registro abaixo. O BUILD SUCCESS das 14h54 permanece como histórico da versão anterior.

Foram revisados os localizadores e as verificações de datas dos testes de sistema. O CT-SIS-02 passa a localizar o pedido pelo comentário único e verificar separadamente data, tipo, situação Pending Approval e duração. O cancelamento continua verificado na página do próprio pedido; uma tentativa adicional de limpeza registra eventual falha sem substituir a falha original. Essas alterações Java foram compiladas com `mvn -o -f fernando-kunst/pom.xml test-compile`, com BUILD SUCCESS. Essa compilação não executou Selenium.

**CT-UNI-01:** foi acrescentado um método com `STATUS INEXISTENTE`, esperando `InvalidArgumentException`.

**CT-INT-01:** foi acrescentado o ID 5, colaborador 101, tipo 1, validade de 30/11/2026 a 31/12/2026. A consulta na data de 30/11/2026 retornou `[1, 5]`, conforme esperado, confirmando a inclusão nesse ponto do limite inicial. Os outros quatro registros foram preservados.

**Execução PHP pelo Codex no ambiente local:** PHP 8.3, PHPUnit 9.6.16 e banco MySQL local. Resultado: `OK (3 tests, 6 assertions)`, duração de 0,177 segundo. A primeira tentativa de acesso ao MySQL foi bloqueada por uma restrição de execução da ferramenta; a repetição com acesso autorizado ao banco local terminou com sucesso. Não foi necessário alterar o código para resolver essa restrição.

**Data configurável:** o CT-SIS-02 aceita `-Dleave.date=AAAA-MM-DD`, com padrão `2026-11-30`. Para outra data, garantir dia útil aceito pelo sistema, saldo válido e ausência de conflito. O CT-SIS-01 calcula sua própria data. O README apresenta o comando com PHP 8.3 explícito e as pré-condições.

**Rastreabilidade das versões anteriores:**

- [CT-UNI-01 — 94dbf90](https://github.com/masmangan/literate-lamp/commit/94dbf90)
- [CT-INT-01 — 09cfcf7](https://github.com/masmangan/literate-lamp/commit/09cfcf7)
- [Correção de sincronização e identificação — 4f39518](https://github.com/masmangan/literate-lamp/commit/4f39518)
- [Integração ao Maven e leitura da duração — 1ae5f76](https://github.com/masmangan/literate-lamp/commit/1ae5f76)
- [Revisão dos testes e documentação — 414e80f](https://github.com/masmangan/literate-lamp/commit/414e80fd59f23090aaadf376cb779aa11e5cbb56)
- [Atividade desta revisão — Issue #8](https://github.com/masmangan/literate-lamp/issues/8)

**IA nesta revisão:** sugestões auditadas com apoio do Claude Code; avaliação, correções, compilação e execução PHP com apoio do Codex (OpenAI). Nenhum teste Selenium foi executado pelo Codex nesta revisão.

#### Execução integrada da revisão — 15/11/2026, 17h48

O pedido 177 foi criado e confirmado como Cancelled na página do próprio pedido. O identificador consta no relatório local do Surefire da execução das 17h48.

Execução realizada pelo participante com Maven e PHP 8.3 explícito. Resultado Java: `Tests run: 2, Failures: 0, Errors: 0, Skipped: 0`. Resultado PHP: `OK (3 tests, 6 assertions)`, em 0,190 segundo. Resultado final: **BUILD SUCCESS**, duração total de **27,337 segundos**, término em **15/11/2026 às 17h48min14s (UTC−3)**.

Os quatro identificadores de casos foram mantidos. O CT-UNI-01 possui agora dois métodos de teste; por isso o total é de cinco testes automatizados, distribuídos em quatro casos documentados. O CT-INT-01 confirmou `[1, 5]`, incluindo o ponto de fronteira inicial.

<img width="1680" height="726" alt="image" src="https://github.com/user-attachments/assets/f784cdf6-bf47-43e3-b1f2-98f815d42ae1" />

**Ocorrências anteriores à aprovação:** na tentativa concluída às 17h40, a camada `.oxd-form-loader` interceptou cliques nos dois testes Java. Foram acrescentadas esperas pela liberação do formulário e repetição do clique quando interceptado dentro do tempo limite. Na tentativa concluída às 17h44, o CT-SIS-01 passou, mas CAN - Personal não estava disponível para seleção no CT-SIS-02; o teste parou antes de enviar pedido. O participante restaurou a pré-condição e confirmou a disponibilidade do tipo antes da execução aprovada. Não foi determinada a causa da alteração dos dados no servidor compartilhado.

A execução aprovada valida a versão revisada nesses cenários e condições. As limitações de banco reduzido, cobertura parcial e ambiente público compartilhado permanecem. O trecho de console foi fornecido pelo participante; não foram inventados identificadores de pedido nem resultados adicionais.

#### Cobertura de código dos testes PHP

Medição realizada em 15/11/2026 sobre o código em `414e80f`, com apoio do Claude Code, usando PHPUnit 9.6.16 e phpdbg como driver de cobertura. O phpdbg acompanha a instalação do PHP, portanto não foi necessária nenhuma extensão adicional. A medição ficou restrita às duas classes originais exercitadas pelos testes PHP e não executou nenhum teste de sistema. O comando consta no README e pode ser repetido.

| Alvo | Cobertura de linha |
| --- | --- |
| `LeaveRequestService::getLeaveStatusesByNames()` | 100% (3 de 3 linhas executáveis) |
| `LeaveEntitlementDao::getValidLeaveEntitlements()` | 100% (16 de 16 linhas executáveis) |
| Classe `LeaveRequestService` | 2,34% (3 de 128 linhas) |
| Classe `LeaveEntitlementDao` | 3,95% (16 de 405 linhas) |

Os dois métodos sob teste estão totalmente cobertos no critério de linha. Em `getLeaveStatusesByNames()`, a decisão `isset()` tem as duas saídas exercitadas: o caso de nomes válidos cobre o retorno e o caso de nome inexistente, acrescentado nesta revisão, cobre o lançamento da exceção. O método `getValidLeaveEntitlements()` não possui decisões, de modo que a cobertura de linha não informa nada sobre a variação de comportamento da consulta; essa variação é tratada pela tabela de decisão e pelo ponto de fronteira registrados no Plano de Testes.

A cobertura das classes inteiras é baixa porque os casos foram projetados para dois métodos, não para as classes. O número indica o que os testes alcançam e não é utilizado como medida de qualidade.

Não foi utilizado o JaCoCo. O projeto Maven desta contribuição não possui código de produção em Java: as únicas classes Java são os próprios testes de sistema, e o sistema sob teste é a aplicação PHP em execução no servidor de demonstração. Medir cobertura de bytecode Java não informaria nada sobre o código exercitado.

#### Projeto da automação de sistema

Os testes de sistema não implementam o padrão Page Object: a lógica do Selenium está nas próprias classes de teste, em métodos auxiliares internos. A escolha mantém cada caso em um único arquivo, ao custo de menor reaproveitamento caso a interface mude. O padrão é citado na análise do projeto de terceiros em Playwright, no Plano de Testes.