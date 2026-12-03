<p align="center">
  <img src="icon.png" alt="Ícone do Gestão Financeira" width="96" height="96">
</p>

<h1 align="center">Gestão Financeira</h1>

<p align="center">
  Controle o caixa de hoje e saiba como ele estará amanhã.<br>
  <a href="https://gestao-financeira-faculdade.github.io/fm-frontend/"><strong>Acessar o app</strong></a>
</p>

---

## O que é

O **Gestão Financeira** é um sistema web para pequenas e médias empresas organizarem o financeiro do dia a dia:
o que a empresa tem a pagar, o que tem a receber e quanto dinheiro deve sobrar (ou faltar) nas próximas semanas.

Funciona no navegador do computador ou do celular e pode ser instalado como aplicativo (PWA).

## O que dá para fazer

- **Contas a pagar e a receber** — cadastre lançamentos com vencimento, categoria e cliente ou fornecedor,
  e acompanhe o que está em aberto, pago ou atrasado.
- **Pagamentos parciais** — registre quando uma conta é paga em partes, sem perder o histórico de cada pagamento.
- **Previsão de caixa** — veja quanto dinheiro a empresa deve ter nos próximos 30, 60 ou 90 dias, do cenário mais
  apertado ao mais folgado, para se planejar antes de o problema chegar.
- **Painel de indicadores** — saldo, o que vence hoje, contas atrasadas e inadimplência do mês em uma única tela.
- **Notas e comprovantes** — anexe documentos fiscais a cada lançamento.
- **Relatórios** — exporte os dados para análise ou para a contabilidade.
- **Histórico de alterações** — saiba quem mudou o quê e quando, em qualquer registro.
- **Usuários e permissões** — cada pessoa vê e faz apenas o que o seu perfil permite.

## Repositórios

| Repositório | O que contém |
| --- | --- |
| [fm-frontend](https://github.com/gestao-financeira-faculdade/fm-frontend) | Aplicativo web (Angular 18, PrimeNG, Tailwind), instalável como PWA |
| [fm-backend](https://github.com/gestao-financeira-faculdade/fm-backend) | API REST (Java 25, Spring Boot 4, PostgreSQL, Redis) e o motor de previsão de caixa em C++20/OpenCL |

## Como funciona por dentro

A previsão de caixa usa simulação de Monte Carlo: o sistema gera milhares de cenários possíveis para as entradas e
saídas futuras e resume o resultado em faixas, do pior ao melhor caso. Esse cálculo roda em um motor C++ paralelo,
chamado pela API via gRPC. A API segue arquitetura hexagonal, autenticação JWT e guarda trilha de auditoria de cada
alteração.

Os detalhes técnicos, como rodar localmente e como publicar estão no README de cada repositório.

---

<p align="center"><sub>Projeto acadêmico desenvolvido na faculdade.</sub></p>
