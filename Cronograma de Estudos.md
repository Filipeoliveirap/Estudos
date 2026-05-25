# 📚 Cronograma de Estudos — Programação

> Plano de estudos adaptado à rotina real do Filipe: faculdade à tarde, estudos de manhã e noite, IFCharge como projeto de pesquisa, Domus como projeto contínuo.

---

## 🎯 Princípios

- **Consistência > intensidade.** 5 dias mantidos batem 7 dias por duas semanas.
- **Estudo aplicado.** Sempre que possível, o que se estuda alimenta diretamente Domus ou IFCharge.
- **Dia ruim acontece.** Não compensa no dia seguinte — só retoma normal.
- **Anotação obrigatória** no diário do dia (com tracking de horas).
- **Revisão semanal** no sábado (15 min): o que funcionou, o que ajustar.

---

## 📍 Diagnóstico (auto-avaliação atual)

| Área | Nível | Foco |
|---|---|---|
| Back-end (Spring/Java) | Teoria sólida, falta prática | Revisar rápido + aplicar em Domus/IFCharge |
| Front-end (React/TS) | Conceitos OK, fluência fraca | Prática deliberada de sintaxe e lógica |
| CSS | Ponto mais fraco | CSS Battle + atenção em todo desafio |
| Algoritmos (LeetCode/Java) | Começando | 1 questão/dia, NeetCode 150 |
| SQL/PostgreSQL | Médio | Aplicado a casos do Domus/IFCharge |
| React Native | Já fez disciplina, esfriou | Reativar gradualmente; entra forte no mês 3 |

---

## ⏰ Estrutura do Dia

### Tarde
Faculdade.

### Manhã
- **LeetCode** — 1 questão em Java (NeetCode 150, na ordem) **— inegociável diário**
- **Estudo da técnica/estrutura** que a questão ensinou (HashMap, two pointers, etc.)
- **Se sobrar tempo:** começa o tema do dia OU adianta Domus

### Noite
- **Tema do dia** (rotação semanal abaixo)
- **Domus** (em paralelo ou sequência)
- **IFCharge entra embutido** nos dias relevantes (não vira bloco separado)

### Domingo
OFF. Descanso é parte do plano. LeetCode também pode folgar.

---

## 📅 Rotação Semanal

| Dia | Tema | Atende |
|---|---|---|
| Seg | **Back-end (Spring/Java)** | Domus + IFCharge |
| Ter | **Front-end (React + TS)** | Domus + base pra RN |
| Qua | **SQL / PostgreSQL** | Domus + IFCharge |
| Qui | **Back-end (Spring/Java)** — segunda dose | Domus + IFCharge |
| Sex | **Front-end (React + TS, depois RN)** — segunda dose | Domus + IFCharge (futuro) |
| Sáb | **Arquitetura e Fundamentos** | Geral + IFCharge |
| Dom | OFF | — |

---

## 🧩 LeetCode — Método Diário

1. Ler enunciado com calma, traduzir se precisar
2. Escrever algoritmo em **português, como comentários**, antes de codar
3. Tentar por **20 min** cronometrados
4. Travou: pedir ajuda OU olhar solução, entender, **fechar e reimplementar do zero**
5. Anotar o padrão aprendido no diário

Subir pra 2 questões/dia quando a primeira estiver saindo em 20-30 min.

---

## 🔋 IFCharge — Como Encaixa

**Stack:** React Native (front), Spring Boot (back), PostgreSQL.
**Carga obrigatória:** 8h/semana. Função: full stack (back firme + front gradual).

### Estratégia

- IFCharge **não compete** com os blocos de estudo — **é** a aplicação prática deles.
- Back-end (seg/qui): revisar conceito + aplicar em task real do IFCharge (ou Domus, alternando).
- SQL (qua): exercício curto + modelagem do PostgreSQL do IFCharge.
- Front-end (ter/sex): mês 1-2 prioriza React + TS pro Domus; mês 3+ uma das doses migra pra React Native do IFCharge.
- Dailies, sprint planning, review e retro contam dentro das 8h.

### Tópicos prioritários pro IFCharge (semanas iniciais)
- Modelagem de entidades (servidores, créditos, sessões de carregamento)
- Endpoints REST básicos (CRUD + auth)
- Integração com API do SUAP (autenticação via token externo)
- DTOs, validação, tratamento de exceção
- Documentação da API (Swagger/OpenAPI)

---

## 🗓️ Plano Trimestral

### Mês 1 — Reativação + Fundação
- **LeetCode:** Arrays & Hashing (~15 questões) + começo de Two Pointers
- **Back-end:** revisar DI, controllers, JPA, validação, DTOs **na prática** (Domus/IFCharge)
- **Front-end:** TypeScript básico + tipar componentes do Domus
- **CSS:** CSS Battle 2x/semana (warm-up de 15 min)
- **SQL:** modelagem do PostgreSQL do IFCharge + joins, group by

### Mês 2 — Aprofundamento
- **LeetCode:** Two Pointers + Sliding Window + Stack (~20 questões)
- **Back-end:** Spring Security, tratamento global de exceção, testes JUnit, integração SUAP
- **Front-end:** hooks tipados, Context tipado, React Query, performance
- **CSS:** Frontend Mentor 1 desafio/semana (com foco em layout responsivo)
- **SQL:** window functions, índices, otimização

### Mês 3 — Integração + React Native
- **LeetCode:** Binary Search + Linked List + Trees básico (~20 questões)
- **Back-end:** rota crítica do IFCharge (autorização de carregamento, fluxo PUSH pro hardware)
- **Front-end:** **uma das doses migra pra React Native** aplicada ao IFCharge
- **Mock interviews** em [pramp.com](https://pramp.com)
- **Revisão profunda** dos projetos pra entrevistas

---

## 🔁 Rotação de Tópicos (semana a semana)

### Back-end (Seg e Qui) — Revisão + Prática
- Sem 1: DI, controllers, estrutura de projeto Spring (revisão rápida + aplicação)
- Sem 2: JPA / Hibernate / repositórios
- Sem 3: DTOs, validação (Bean Validation)
- Sem 4: Tratamento global de exceção (`@ControllerAdvice`)
- Sem 5: Spring Security (auth básica + JWT)
- Sem 6: Integração com API externa (caso SUAP) + testes JUnit

### Front-end (Ter e Sex)
- Sem 1: TypeScript básico (tipos primitivos, interface, type, union, narrowing)
- Sem 2: TS com React — tipar props, `useState<T>`, eventos, refs
- Sem 3: hooks avançados tipados (useReducer, useMemo, useCallback)
- Sem 4: Context API tipado + custom hooks
- Sem 5: React Query tipado + consumo de API (Domus)
- Sem 6: padrões de componentização + ponte pra React Native

### Arquitetura (Sáb)
- REST + boas práticas de API
- Autenticação (JWT, OAuth, sessions)
- DTOs e padrão de camadas
- SOLID
- Padrões de projeto essenciais
- Clean architecture
- Cache, filas, mensageria
- CI/CD, Docker
- Testes (unit, integração, E2E)

---

## 🎨 CSS — Plano Específico (ponto mais fraco)

CSS aparece em todo dia de front-end como aquecimento e dentro de cada desafio.

- **Aquecimento (15-20 min, ter e sex):** CSS Battle ou recriar componente visto no dia
- **Desafio (1x/semana):** Frontend Mentor com foco em layout
- **Estudo dirigido quando necessário:** Flexbox, Grid, posicionamento, responsividade (media queries), animações simples

Recursos: [CSS Battle](https://cssbattle.dev), [Frontend Mentor](https://frontendmentor.io), [CSS Tricks Almanac](https://css-tricks.com/almanac/), [Flexbox Froggy](https://flexboxfroggy.com), [Grid Garden](https://cssgridgarden.com).

---

## ⚠️ Regras de Sobrevivência

- **LeetCode diário é inegociável** — nem que seja só 1 questão fácil
- **Domus em horário definido** — pra deixar tempo real registrado no diário
- **IFCharge nas 8h da semana** — distribuídas, não acumuladas no fim
- **Dia ruim:** retoma normal, não compensa
- **Revisão semanal** no sábado (15 min): olhar tracking de horas, ajustar carga

---

## 🆘 Semana Apertada

Ordem de prioridade quando faltar tempo:

1. **LeetCode** — mesmo que seja só 1 questão
2. **IFCharge** (carga obrigatória de 8h é compromisso com a equipe)
3. **Tema do dia em versão reduzida** — só revisão OU só prática
4. **Domus** — pode pausar 1 semana sem prejuízo grave

---

## 🔗 Recursos

### LeetCode / Algoritmos (Java)
- [neetcode.io/practice](https://neetcode.io/practice) — NeetCode 150

### TypeScript
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Type Challenges (typehero.dev)](https://typehero.dev)
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app)

### React / CSS
- [Frontend Mentor](https://frontendmentor.io)
- [CSS Battle](https://cssbattle.dev)
- [Flexbox Froggy](https://flexboxfroggy.com) e [Grid Garden](https://cssgridgarden.com)
- [React Docs](https://react.dev)

### React Native (mês 3+)
- [React Native Docs](https://reactnative.dev/docs/getting-started)
- [Expo Docs](https://docs.expo.dev) 

### Back-end
- [Spring Docs](https://docs.spring.io/spring-boot/index.html)
- Canal Michelli Brito (Java/Spring em PT-BR)

### SQL / PostgreSQL
- [SQLZoo](https://sqlzoo.net) e [HackerRank SQL](https://www.hackerrank.com/domains/sql)
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com)

### Entrevistas
- [pramp.com](https://pramp.com)

---

## ✅ Checklist Diário

- [ ] LeetCode: 1 questão resolvida e reimplementada
- [ ] Tema do dia (manhã ou noite)
- [ ] Tempo no Domus registrado
- [ ] Tempo no IFCharge registrado
- [ ] 3-5 linhas de anotação no diário do dia

---

*Cronograma vivo — ajustar na revisão semanal de sábado, com base no tracking de horas da semana.*
