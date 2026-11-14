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

### Uso de IA

Usei o Codex (OpenAI) para auxiliar na implementação, no diagnóstico da falha e na redação deste registro.