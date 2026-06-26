# 🏟️ Projeto Integrador Arena Pernambuco — Sistema de Gestão de Eventos e Ingressos

![Status](https://img.shields.io/badge/Status-Concluído-success?style=for-the-badge)
![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring&logoColor=white)

## Visão geral

O **Arena Pernambuco** é uma aplicação web fullstack desenvolvida em **Java 17** com **Spring Boot** para gerenciamento de eventos e ingressos. O sistema permite criar e administrar eventos, reservar ingressos, realizar check-ins em uma catraca digital e acompanhar indicadores operacionais por meio de relatórios e dashboard.

Este projeto foi desenvolvido pela **Squad 16** como parte das atividades acadêmicas da **CESAR School**.

## Destaques do projeto

- Cadastro e listagem de eventos com controle de capacidade, data e categoria.
- Reserva de ingressos com geração de identificador único.
- Cancelamento de reservas com devolução automática da vaga ao evento.
- Validação de check-in por catraca digital, com bloqueio de ingressos cancelados, inexistentes ou já utilizados.
- Dashboard administrativo com acompanhamento de ocupação, público presente, vagas restantes e ingressos pendentes.
- Relatórios gerenciais por período, incluindo total de reservas, no-show e taxa de comparecimento.

## Minha contribuição

Minha atuação foi concentrada no **backend**, especialmente na **arquitetura das regras de negócio** e nas **validações lógicas** da aplicação. Fui responsável por estruturar fluxos críticos do sistema e garantir consistência entre reserva, cancelamento e validação de ingresso.

Entre as principais entregas, destaco:

- **Validação de cadastro de eventos:** implementei travas no controller para impedir a criação de eventos com data no passado, validando o timestamp da requisição.
- **Ciclo de vida do ingresso:** desenvolvi a mecânica de reserva, cancelamento e geração de códigos únicos no formato `ARENA-timestamp`.
- **Reembolso lógico da reserva:** ao cancelar um ingresso, o sistema invalida a reserva e devolve automaticamente a vaga para a capacidade disponível do evento.
- **Catraca digital e prevenção de fraudes:** implementei a lógica de validação que bloqueia tentativas de reutilização, uso de ingressos cancelados e códigos inexistentes.

## Funcionalidades

### Gestão de eventos
Criação e listagem de eventos com informações de capacidade, data e categoria, incluindo bloqueio para datas inválidas.

### Reserva de ingressos
Fluxo de reserva com redução da capacidade disponível e geração de identificador exclusivo para cada ingresso.

### Check-in / catraca digital
Rota dedicada para validação de ingressos na entrada do evento, com tratamento de cenários inválidos e prevenção de *double check-in*.

### Cancelamento e reembolso lógico
Área de “Meus Ingressos” para cancelamento de reservas, com atualização imediata da disponibilidade do evento.

### Dashboard em tempo real
Painel administrativo com visão consolidada da lotação, público presente, ingressos pendentes e vagas restantes.

### Relatórios gerenciais
Geração de relatórios filtráveis por período, com métricas de reservas, no-show e taxa de comparecimento.

## Tecnologias e conceitos utilizados

- **Linguagem:** Java 17
- **Framework principal:** Spring Boot
- **Renderização web:** Thymeleaf
- **Persistência:** Spring Data JPA
- **Banco de dados:** H2 Database em modo arquivo
- **ORM / migração de esquema:** Hibernate com `ddl-auto=update`
- **Arquitetura:** MVC (Model-View-Controller)
- **Gerenciador de dependências:** Maven / Maven Wrapper

## Estrutura de persistência

O projeto utiliza o banco **H2** configurado para persistir os dados em arquivo local (`./data/banco-arena`). Isso permite manter eventos e reservas entre reinicializações da aplicação, facilitando testes e demonstrações.

## Capturas de tela

> Substitua os links abaixo pelas imagens reais da aplicação.

```html
<img width="940" alt="Tela Inicial" src="imgs/Screenshot_1.png" />
<img width="940" alt="Ingressos" src="imgs/Screenshot_2.png" />
<img width="940" alt="Tela de Validação" src="imgs/Screenshot_3.png" />
```

## O que este projeto demonstra

Este trabalho evidencia minha experiência prática com:

- desenvolvimento backend em Java;
- modelagem de regras de negócio;
- validações de fluxo e integridade de dados;
- integração entre frontend e backend com templates server-side;
- construção de funcionalidades voltadas a operação real de um sistema.