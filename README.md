# Testes do OrangeHRM: fluxo de licenças

Plano e automação de testes para o módulo de licenças (**Leave**) do [OrangeHRM](https://github.com/orangehrm/orangehrm), um sistema de RH de código aberto.

> Trabalho individual dentro do Trabalho 2 de **Verificação e Validação de Software** (Engenharia de Software, PUCRS, 2026). A versão original está no repositório da turma, na pasta `fernando-kunst` de [literate-lamp](https://github.com/masmangan/literate-lamp).

## O problema

Um colaborador precisa **solicitar um dia de licença** e depois **consultar o pedido** em "My Leave". O objetivo foi verificar essa jornada em três níveis, do código até a tela, e registrar o que cada nível consegue e não consegue garantir.

## O que eu fiz

1. **Escolhi a jornada** e quatro pontos para verificar: campo obrigatório, conversão de status, filtro de saldo por período e o fluxo completo do pedido.
2. **Documentei os casos de teste** com identificador, nível e o que cada um verifica.
3. **Automatizei os quatro casos** e integrei tudo ao Maven, para rodar com um único comando.
4. **Executei os testes**, documentei como medir a cobertura dos testes PHP e registrei resultados e limitações.

## Casos de teste

| Caso | Nível | O que verifica |
| --- | --- | --- |
| CT-UNI-01 | Unitário | Converter nomes de status em identificadores, mantendo a ordem, e rejeitar nome inexistente |
| CT-INT-01 | Integração | Filtrar direitos de licença por colaborador, tipo e período no DAO original, com banco MySQL real, incluindo o limite inicial da validade |
| CT-SIS-01 | Sistema | Obrigatoriedade do campo Leave Type na tela |
| CT-SIS-02 | Sistema | Solicitar um dia de licença, consultar o pedido e cancelá-lo no fim (o teste limpa o que criou) |

## Resultado

Última execução registrada (15/11/2026): `BUILD SUCCESS`, com 2 testes de sistema em Java sem falhas e PHPUnit `OK (3 tests, 6 assertions)`.

## Limitações

- O teste de integração usa uma tabela temporária com esquema reduzido e sem chaves estrangeiras. Ele verifica os filtros da consulta, não a integridade referencial.
- Os testes de sistema rodam no servidor público de demonstração, que é compartilhado e pode ser reiniciado.
- Quatro casos não representam cobertura completa do sistema.

## Tecnologias

- **Testes de sistema:** Java 17, Selenium 4 e JUnit 5
- **Testes unitário e de integração:** PHP 8.3, PHPUnit 9 e MySQL 8
- **Automação da execução:** Maven

## Como executar

Pré-requisitos: JDK 17+, Maven, Chrome, PHP 8.3 com `pdo_mysql`, Composer e MySQL rodando em `127.0.0.1:3306`.

1. Clone o OrangeHRM **ao lado** deste repositório e instale as dependências:

   ```bash
   git clone https://github.com/orangehrm/orangehrm.git ../orangehrm
   git -C ../orangehrm checkout 56e23b3b09e7af29317a0943523b825843fff527
   composer install --working-dir=../orangehrm/src --no-scripts
   ```

2. Crie o banco de testes:

   ```sql
   CREATE DATABASE IF NOT EXISTS orangehrm_fernando_test
   CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

   O teste usa o usuário `root` sem senha. Para outro ambiente, ajuste `src/test/php/bootstrap-integration.php`.

3. No servidor de demonstração, confirme que o colaborador da conta tem saldo de `CAN - Personal` na data do pedido. A data padrão do CT-SIS-02 pode ser trocada com `-Dleave.date=AAAA-MM-DD`.

4. Rode tudo:

   ```bash
   mvn test
   ```

Os resultados Java ficam em `target/surefire-reports` e o resultado PHP em `target/phpunit-results.xml`.

## Estrutura

```text
.
├── pom.xml                      # Maven: JUnit, Selenium e execução do PHPUnit
└── src/test/
    ├── java/br/edu/pucrs/fernando/
    │   ├── LeaveTypeObrigatorioTest.java   # CT-SIS-01
    │   └── SolicitacaoLicencaTest.java     # CT-SIS-02
    └── php/
        ├── LeaveRequestStatusTest.php            # CT-UNI-01
        ├── LeaveEntitlementDaoIntegrationTest.php # CT-INT-01
        └── bootstrap-integration.php
```

## Uso de IA

Usei o Codex (OpenAI) como apoio no planejamento, na implementação, na configuração do ambiente e na redação, e o Claude Code na revisão. As execuções dos testes de sistema foram feitas por mim.
