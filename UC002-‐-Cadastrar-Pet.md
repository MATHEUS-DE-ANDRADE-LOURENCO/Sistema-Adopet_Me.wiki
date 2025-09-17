# Caso de Uso: UC002 – Cadastrar Pet

| **Campo**               | **Detalhes**                                                                                                                                                                  |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**        | UC002 – Cadastrar Pet                                                                                                                                                          |
| **Nome**                 | Cadastrar Pet                                                                                                                                                                 |
| **Atores**               | **Primário**: ONG                                                                                                                                                             |
| **Sumário**              | Permite que uma ONG cadastre um animal e defina suas características principais.                                                                                             |
| **Complexidade**         | Média                                                                                                                                                                        |
| **Regras de Negócio**    | -                                                                                                                                                                            |
| **Pré-condições**        | A ONG deve estar logada na plataforma.                                                                                                                                         |
| **Pós-condição**         | O perfil do animal será adicionado à base de pets da plataforma.                                                                                                             |
| **Pontos de Inclusão**   | -                                                                                                                                                                            |
| **Pontos de Extensão**   | -                                                                                                                                                                            |

---

## Fluxos

### Fluxo Principal

| **Ações do Ator**                                         | **Ações do Sistema**                                                        |
| --------------------------------------------------------- | --------------------------------------------------------------------------- |
| 1. ONG acessa a plataforma e seleciona cadastrar animal   | 2. Sistema apresenta a tela de cadastro de animal                            |
| 3. ONG insere informações do animal (nome, espécie, raça, faixa de idade) | 4. Sistema valida as informações inseridas                                   |
| 4. ONG confirma o cadastro do animal                      | 5. Sistema confirma que o cadastro foi concluído                            |

### Fluxos Alternativos

| **Fluxo Alternativo**                            | **Ações do Ator**                             | **Ações do Sistema**                                                      |
| ------------------------------------------------ | -------------------------------------------- | ------------------------------------------------------------------------- |
| **Fluxo Alternativo – ONG deseja cadastrar múltiplos animais** | 4. ONG seleciona opção de cadastro múltiplo | 5. Sistema permite adicionar informações de outros animais                |
|                                                  | 5. ONG adiciona informações de outros animais| 6. Sistema valida e armazena os dados de cada animal                    |

### Fluxos de Exceção

| **Fluxo de Exceção**            | **Ações do Ator**                                             | **Ações do Sistema**                                                       |
| ------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------- |
| **Campos não preenchidos**      | 3. ONG insere dados do animal, mas não insere algum dado obrigatório | 4. Sistema informa que campos obrigatórios não foram preenchidos e não conclui o cadastro |

---
## Diagrama de Sequência

<img width="677" height="397" alt="image" src="https://github.com/user-attachments/assets/4217fb37-a8a3-489f-99b2-11d71c4546ce" />
