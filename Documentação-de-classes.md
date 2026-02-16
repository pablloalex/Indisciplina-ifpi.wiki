
# 1. Visão Geral

O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações em ambiente escolar.  

A estrutura utiliza **herança (generalização)** para especializar o tipo `Pessoa` em `Aluno`, `Responsavel` e `Servidor`, além de associações que conectam o fluxo desde o registro da infração até a aplicação da penalidade, notificação e assinatura.

---

# 2. Diagrama de Classes

---

# 3. Catálogo de Classes

| Classe        | Descrição                                                                 | Atributos Principais |
|--------------|--------------------------------------------------------------------------|----------------------|
| Pessoa       | Superclasse que representa qualquer usuário do sistema.                 | nome, email, whatsapp |
| Aluno        | Subclasse de Pessoa. Representa o estudante envolvido na infração.      | matricula, curso |
| Responsavel  | Subclasse de Pessoa. Representa o responsável legal pelo aluno.         | parentesco |
| Servidor     | Subclasse de Pessoa. Representa funcionário da instituição.             | siape |
| Cargo        | Representa o cargo exercido pelo servidor.                              | professor, coordenador, direcao |
| Infracao     | Representa a ocorrência registrada contra um aluno.                     | data, tipo |
| Penalidade   | Representa a punição aplicada a uma infração.                           | descricao, tipo, data |
| Notificacao  | Representa a notificação enviada referente à infração.                  | resposta |
| Curso        | Representa o curso ao qual o aluno pertence.                            | nome, codigo |
| Assinatura   | Representa a confirmação formal da penalidade.                          | dataAssinatura |

---

# 4. Dicionário de Dados

## Classe: Pessoa

| Atributo   | Tipo           | Descrição                                 | Regras/Restrições |
|------------|---------------|-------------------------------------------|------------------|
| nome       | String(100)   | Nome completo da pessoa.                  | Obrigatório |
| email      | String(100)   | Email para login e notificações.          | Obrigatório, Único |
| whatsapp   | String(20)    | Número de contato via WhatsApp.           | Opcional |

---

## Classe: Aluno

| Atributo   | Tipo           | Descrição                                 | Regras/Restrições |
|------------|---------------|-------------------------------------------|------------------|
| matricula  | String(50)    | Identificador único do aluno.             | Obrigatório, Único |
| curso      | Curso         | Curso ao qual o aluno está vinculado.     | Obrigatório |

---

## Classe: Responsavel

| Atributo    | Tipo          | Descrição                                   | Regras/Restrições |
|-------------|--------------|---------------------------------------------|------------------|
| parentesco  | String(50)   | Grau de parentesco com o aluno.             | Obrigatório |

---

## Classe: Servidor

| Atributo | Tipo         | Descrição                                | Regras/Restrições |
|----------|-------------|------------------------------------------|------------------|
| siape    | String(20)  | Identificador funcional do servidor.     | Obrigatório, Único |

---

## Classe: Cargo

| Atributo    | Tipo         | Descrição                                  | Regras/Restrições |
|-------------|-------------|--------------------------------------------|------------------|
| professor   | String(50)  | Indica função de professor.                | Opcional |
| coordenador | String(50)  | Indica função de coordenador.              | Opcional |
| direcao     | String(50)  | Indica função de direção.                  | Opcional |

---

## Classe: Infracao

| Atributo | Tipo       | Descrição                                  | Regras/Restrições |
|----------|-----------|--------------------------------------------|------------------|
| data     | Date      | Data em que a infração ocorreu.            | Obrigatório |
| tipo     | String(100)| Tipo ou classificação da infração.        | Obrigatório |

---

## Classe: Penalidade

| Atributo  | Tipo         | Descrição                                   | Regras/Restrições |
|-----------|-------------|---------------------------------------------|------------------|
| descricao | String(255) | Descrição detalhada da penalidade.          | Obrigatório |
| tipo      | String(100) | Tipo de penalidade aplicada.                | Obrigatório |
| data      | Date        | Data da aplicação da penalidade.            | Obrigatório |

---

## Classe: Notificacao

| Atributo | Tipo | Descrição                                          | Regras/Restrições |
|----------|------|----------------------------------------------------|------------------|
| resposta | Date | Data de resposta do responsável à notificação.    | Opcional |

---

## Classe: Curso

| Atributo | Tipo         | Descrição                         | Regras/Restrições |
|----------|-------------|-----------------------------------|------------------|
| nome     | String(100) | Nome do curso.                    | Obrigatório |
| codigo   | String(20)  | Código identificador do curso.    | Obrigatório, Único |

---

## Classe: Assinatura

| Atributo       | Tipo | Descrição                                      | Regras/Restrições |
|----------------|------|------------------------------------------------|------------------|
| dataAssinatura | Date | Data em que a penalidade foi assinada.         | Obrigatório |

---

# 5. Regras de Negócio

1. Toda infração deve estar vinculada a um aluno.
2. Uma infração pode gerar uma penalidade.
3. Toda penalidade deve possuir uma assinatura para validação.
4. Um aluno deve estar vinculado a exatamente um curso.
5. O email de Pessoa deve ser único no sistema.
6. O siape do Servidor deve ser único.
7. A matrícula do Aluno deve ser única.

---
```
