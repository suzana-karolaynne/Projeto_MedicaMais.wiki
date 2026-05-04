# Monitoramento: Rastreabilidade

## Introdução

A rastreabilidade tem como objetivo garantir a relação entre os requisitos do sistema, os modos de falha identificados e os testes desenvolvidos.

Essa abordagem permite acompanhar a cobertura dos testes, identificar possíveis lacunas e garantir que tanto os requisitos quanto os riscos sejam devidamente validados ao longo do desenvolvimento.


## Identificação dos Elementos

Para organização da matriz, foram adotadas as seguintes identificações:

- Requisitos: R1 a R5 (referentes aos RF01 a RF05)
- Modos de Falha: F1 a F5
- Testes de Aceite: T1 a T5
- Testes de Controle de Falha: TF1 a TF5

---

## Matriz de Rastreabilidade

A tabela abaixo apresenta a relação entre testes, requisitos e modos de falha:

Teste | R1 | R2 | R3 | R4 | R5 | R6 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
T1 | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | -
T2 | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | -
T3 | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | -
T4 | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | -
T5 | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | -
T6 | A | - | - | - | - | - | - | - | - | - | - | - | - | - | - | -
T7 | - | A | - | - | - | - | - | - | - | - | - | - | - | - | - | -
T8 | - | - | A | - | - | - | - | - | - | - | - | - | - | - | - | -
T9 | - | - | - | A | - | - | - | - | - | - | - | - | - | - | - | -
T10 | - | - | - | - | - | A | - | - | - | - | - | - | - | - | - | -
TF1 | A | - | - | - | - | - | A | - | - | - | - | - | - | - | - | -
TF2 | - | A | - | - | - | - | - | A | - | - | - | - | - | - | - | -
TF3 | - | - | A | - | - | - | - | - | A | - | - | - | - | - | - | -
TF4 | - | - | - | A | - | - | - | - | - | A | - | - | - | - | - | -
TF5 | - | - | - | - | A | - | - | - | - | - | A | - | - | - | - | -
TF6 | - | - | - | - | - | A | - | - | - | - | - | A | - | - | - | -
TF7 | - | - | A | - | - | - | - | - | - | - | - | - | A | - | - | -
TF8 | A | - | - | - | - | - | - | - | - | - | - | - | - | A | - | -
TF9 | - | - | - | A | - | - | - | - | - | - | - | - | - | - | A | -
TF10 | - | - | - | - | A | - | - | - | - | - | - | - | - | - | - | A



## Legenda

- P: Pendente  
- C: Em construção  
- I: Implementado  
- A: Aprovado  
- R: Reprovado  
- -: Não se aplica  



---

## Considerações

A matriz de rastreabilidade permite visualizar de forma clara a cobertura dos testes em relação aos requisitos e aos modos de falha identificados.

Além disso, a estrutura adotada evidencia o impacto das falhas sobre os requisitos do sistema, contribuindo para uma análise mais completa dos riscos e auxiliando na tomada de decisão durante o desenvolvimento.