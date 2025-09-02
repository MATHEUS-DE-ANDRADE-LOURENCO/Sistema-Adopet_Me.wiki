# Caso de Uso: UC001 – Buscar Pet

## Identificador
**UC001 – Buscar Pet**

## Nome
Buscar e sinalizar interesse em adoção

## Atores
- **Primário**: Tutor
- **Secundário**: ONG

## Sumário
O tutor realiza uma busca de pets disponíveis com base em filtros e manifesta interesse em um pet específico, notificando a ONG responsável.

## Complexidade
Média

## Regras de Negócio
- Apenas tutores autenticados podem realizar buscas.
- O tutor só pode sinalizar interesse em um pet por vez.

## Pré-condições
- Tutor deve estar autenticado na plataforma.
- Pets disponíveis cadastrados pela ONG devem estar ativos no sistema.

## Pós-condição
- ONG é notificada sobre o interesse do tutor.
- O sistema registra o interesse para consultas futuras.

## Pontos de Inclusão
- [UC002 – Autenticar Tutor]

## Pontos de Extensão
- [UC003 – Filtrar Pets por Preferência]

---

## Fluxo Principal

| **Ações do Ator**                                     | **Ações do Sistema**                                                        |
| ----------------------------------------------------- | --------------------------------------------------------------------------- |
| 1. Tutor seleciona a opção de buscar pet.             | 2. Sistema apresenta a interface de pesquisa com filtros disponíveis.       |
| 3. Tutor insere critérios de busca (espécie, idade, porte). | 4. Sistema retorna lista de pets que atendem aos critérios.                  |
| 5. Tutor seleciona um pet de interesse.               | 6. Sistema apresenta detalhes do pet e opção de manifestar interesse.       |
| 7. Tutor confirma interesse em adotar o pet.          | 8. Sistema registra o interesse e envia notificação para a ONG responsável. |

---

## Fluxos Alternativos

### **FA01 – Nenhum pet encontrado**

| **Ações do Ator**           | **Ações do Sistema**                             |
| --------------------------- | ------------------------------------------------ |
| 1. Tutor insere critérios.  | 2. Sistema informa que não há pets correspondentes. |

### **FA02 – Tutor desiste do processo**

| **Ações do Ator**           | **Ações do Sistema** |
| --------------------------- | -------------------- |
| 1. Tutor sai da busca.      | 2. Sistema retorna à tela inicial. |

---

## Fluxos de Exceção

### **FE01 – Falha de comunicação com a ONG**

| **Ações do Ator**                      | **Ações do Sistema**                                                   |
| -------------------------------------- | ---------------------------------------------------------------------- |
| 1. Tutor confirma interesse em um pet. | 2. Sistema tenta notificar a ONG, mas falha. Apresenta mensagem de erro e orienta o tutor a tentar novamente mais tarde. |

---
