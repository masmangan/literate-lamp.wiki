# Trabalho 2 — Testes do OrangeHRM

Esta Wiki reúne o planejamento e os resultados dos testes realizados pela turma no OrangeHRM. Cada participante identifica sua contribuição nas páginas e nas Issues do repositório.

## Introdução

O OrangeHRM é um sistema de gestão de recursos humanos com funcionalidades como cadastro de colaboradores e gerenciamento de licenças. Nesta contribuição, Fernando Engelmann Kunst testa a jornada de solicitação de um dia de licença no módulo Leave e consulta do pedido em My Leave.

- [Descrição do sistema](https://www.orangehrm.com/)
- [Código-fonte oficial](https://github.com/orangehrm/orangehrm)
- [Servidor público de demonstração](https://opensource-demo.orangehrmlive.com/)

## Organização do relatório

As quatro seções pedidas no enunciado estão distribuídas assim:

- **Introdução:** esta página, nas seções Introdução e Preparação e execução.
- **Objetivos:** [Plano de Testes](https://github.com/masmangan/literate-lamp/wiki/Plano-de-Testes), seção Objetivos — jornada do usuário.
- **Casos de teste:** [Plano de Testes](https://github.com/masmangan/literate-lamp/wiki/Plano-de-Testes), seção Casos de teste planejados, com a análise crítica dos testes existentes e as técnicas utilizadas.
- **Resultado dos testes:** [Relatório da Execução dos Testes](https://github.com/masmangan/literate-lamp/wiki/Relatorio-da-Execucao-dos-Testes), com resultados, evidências, correções na automação e limitações.

O [código e as instruções](https://github.com/masmangan/literate-lamp/tree/main/fernando-kunst) estão na pasta `fernando-kunst`, com testes, dependências e preparação do ambiente.

## Preparação e execução — Fernando Kunst

Os testes de sistema usam Java, Selenium e JUnit contra o servidor de demonstração. Os testes unitário e de integração usam PHP e PHPUnit sobre o código original do OrangeHRM. A integração acessa um MySQL local exclusivo para testes. Não é necessário compilar ou instalar toda a aplicação web localmente para esta configuração.

O clone do OrangeHRM deve ficar ao lado de literate-lamp. Foi utilizado o commit `56e23b3b09e7af29317a0943523b825843fff527`, com as dependências instaladas por `composer install --working-dir=../orangehrm/src --no-scripts`, a partir da raiz de literate-lamp.

Com Java, Maven, PHP com pdo_mysql e MySQL preparados, execute na raiz de literate-lamp. No ambiente macOS utilizado, indique o PHP 8.3 explicitamente:

```bash
mvn -f fernando-kunst/pom.xml "-Dphp.executable=$(brew --prefix php@8.3)/bin/php" test
```

O Maven compila os testes Java para Java 17 e executa os casos Java e PHP. Em outro ambiente com PHP compatível no PATH, também é possível executar:

```bash
mvn -f fernando-kunst/pom.xml test
```

O [README de Fernando Kunst](https://github.com/masmangan/literate-lamp/blob/main/fernando-kunst/README.md) detalha versões, clone do código, criação do banco `orangehrm_fernando_test`, preparação do saldo de licença e localização dos relatórios. Essas pré-condições devem ser atendidas antes da execução.

## Uso de IA

A contribuição de Fernando Kunst utilizou o Codex (OpenAI) como apoio ao planejamento, análise, implementação, diagnóstico de erros e redação, incluindo esta revisão da Wiki. Os resultados registrados são provenientes das execuções realizadas pelo participante. O Claude Code foi utilizado como apoio à revisão independente.
