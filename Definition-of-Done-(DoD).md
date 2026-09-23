# DOCUMENTO OFICIAL - DEFINIÇÃO DE PRONTO (DoD)
**Versão:** 1.0
**Data de Vigência:** Agosto/2026
**Responsável pelo Documento:** Scrum Master
**Público-Alvo:** Equipe de Desenvolvimento, Liderança Técnica e Product Owner

---

## 1. OBJETIVO E PROPÓSITO

A **Definição de Pronto (DoD - Definition of Done)** é o pacto de qualidade da nossa equipe. Este documento estabelece os critérios objetivos e mensuráveis que um **Card** deve atender para ser considerado **concluído**.

> **Nossa premissa fundamental:** A DoD é um **pré-requisito obrigatório** para que o desenvolvedor possa abrir um Pull Request (PR). Sem atender a todos os critérios abaixo, o código **não** entra em revisão.

### Por que isso é estratégico?
- **Redução do Lead Time:** Evita o vai-e-volta entre dev e revisor por erros básicos.
- **Aumento da Qualidade:** Transfere a responsabilidade da entrega para a esteira automatizada e para o desenvolvedor, e não para o revisor.
- **Previsibilidade:** Times que respeitam a DoD entregam *features* com muito menos defeitos em produção.

---

## 2. A MENTALIDADE DO "CLIENTE" (O TESTE DO ESPELHO)

Antes de olharmos para a lista de verificação, precisamos internalizar o seguinte conceito, trazido diretamente da nossa cultura ágil:

> **"Se este código NÃO fosse passar por uma revisão de PR (Pull Request), você se sentiria 100% confortável em entregá-lo diretamente ao cliente em produção?"**

Se a resposta for **"Não"**, o Card **não está pronto** para sair da sua máquina. A revisão de código é uma camada extra de segurança e melhoria técnica, **não** um "detector de bugs primários" ou um "validador de requisitos". O revisor deve focar em arquitetura, performance e boas práticas, e não em descobrir se a funcionalidade faz o que o card pedia.

---

## 3. CHECKLIST OFICIAL DA DEFINIÇÃO DE PRONTO (DoD)

Para que um Card seja enviado para revisão (PR), **todos** os itens abaixo devem estar assinalados como "OK" pelo desenvolvedor responsável:

| # | Critério | Descrição Detalhada |
| :---: | :--- | :--- |
| **1** | **Critérios de Aceite 100% Atendidos** | Todas as regras de negócio e comportamentos especificados no Card foram implementados. O Card deve estar **refinado e bem definido** (caso contrário, o time deve pará-lo antes do desenvolvimento). |
| **2** | **Testes Exaustivos (Pré-Review)** | O desenvolvedor testou o objeto do Card **exaustivamente** em ambiente local. Isso inclui: <br> • Testes de unidade (Unit Tests) <br> • Testes de integração (quando houver) <br> • Cenários felizes (happy path) e infelizes (edge cases / erros). |
| **3** | **Qualidade de Código Automatizada** | O código passou por todas as esteiras de análise estática. **Para Python (nosso stack atual):** <br> • **Black** (formatação obrigatória); <br> • **Linter** (Pylint) com zero avisos críticos ou bloqueantes. |
| **4** | **Autoavaliação (Self-Review)** | O desenvolvedor deve revisar seu próprio código (diff) antes de abrir o PR. Deve garantir que não há *debugar prints*, códigos comentados, *dead code* ou lógicas redundantes. |

---

## 4. O QUE NÃO É DoD?

Para evitar ruídos, deixamos claro que **não** faz parte da DoD (para o ato de *abrir* o PR):

- ❌ A aprovação de outro membro do time (isso é resultado da *Revisão de Código*, etapa posterior).
- ❌ A implantação em produção ou homologação (isso faz parte da esteira de CI/CD).
- ❌ Documentação externa extensa (a menos que explicitamente solicitado no Card).

---

## 5. RESPONSABILIDADES DO TIME

| Papel | Responsabilidade |
| :--- | :--- |
| **Desenvolvedor** | Seguir a checklist à risca. Se faltar 1 item, o PR **não deve ser aberto**. |
| **Scrum Master** | Garantir que a DoD seja entendida, respeitada e atualizada conforme a maturidade do time. |
| **Tech Lead / Revisor** | Rejeitar PRs que claramente violarem a DoD, devolvendo para o autor com o apontamento do item faltante. |
| **Product Owner** | Assegurar que os Cards cheguem na Sprint com Critérios de Aceite claros e objetivos (item 1 da checklist). |

---

## 6. MOTIVAÇÃO E MÉTRICA DE SUCESSO

A adoção rigorosa desta DoD trará benefícios mensuráveis:

- **Redução do tempo médio de PR** (já que revisores não perderão tempo com requisitos ou erros de sintaxe).
- **Aumento do % de primeira aprovação** (menos ciclos de *rework*).
- **Diminuição de bugs em homologação/produção**, pois a qualidade é verificada *antes* da revisão.
