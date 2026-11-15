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

**Resultado observado:** o teste localizou o pedido pendente, conferiu o tipo, a data e a duração de 1 dia e executou o cancelamento. A verificação de cancelamento procura um registro com os mesmos dados e status Cancelled. Como o ambiente mantém pedidos cancelados de execuções anteriores, essa verificação ainda precisa identificar exclusivamente o pedido recém-criado.

**Situação:** passou na execução observada, com a limitação de identificação do cancelamento descrita acima.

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


#### Ajustes na automação

Nas execuções anteriores, o teste leu uma coluna incorreta ao verificar a duração do pedido e apresentou StaleElementReferenceException durante a atualização da tabela.

A automação foi corrigida para localizar a coluna pelo título Number of Days e buscar novamente os elementos quando suas referências ficarem inválidas. Essas falhas não comprovam defeitos do OrangeHRM.

#### Limitações

O teste de integração utiliza o DAO e o mapeamento Doctrine originais, conectados ao MySQL local. Foram inseridos quatro registros em uma tabela temporária com esquema reduzido e sem chaves estrangeiras. O caso verifica os filtros da consulta, mas não valida a integridade referencial nem a instalação completa do sistema.

Os testes de sistema utilizam a demonstração pública do OrangeHRM. Seus dados podem ser alterados por outros usuários ou reinicializados.

#### Uso de IA

Foi utilizado o Codex, da OpenAI, como apoio à elaboração dos testes, configuração do Maven, diagnóstico de erros e redação da documentação. Os testes foram executados pelo participante.