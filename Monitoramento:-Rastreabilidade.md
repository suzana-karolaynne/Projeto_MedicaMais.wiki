# Monitoramento: Rastreabilidade

## Introdução

A rastreabilidade tem como objetivo garantir a relação entre os requisitos do sistema, os modos de falha identificados e os testes desenvolvidos.

Essa abordagem permite acompanhar a cobertura dos testes, identificar possíveis lacunas e garantir que tanto os requisitos quanto os riscos sejam devidamente validados ao longo do desenvolvimento.

## Identificação dos Elementos

Para organização da matriz, foram adotadas as seguintes identificações:

- Requisitos: R1 a R6 (referentes aos RF01 a RF06)
- Modos de Falha: F1 a F20, F21 a F25 (conforme tabela original + novos)
- Testes de Aceite: T1 a T10, T16 a T20, T21 a T25
- Testes de Controle de Falha: TF1 a TF10, TF16 a TF20, TF21 a TF25

---

## Matriz de Rastreabilidade

A tabela abaixo apresenta a relação entre testes, requisitos e modos de falha:

Teste | R1 | R2 | R3 | R4 | R5 | R6 | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 | F11 | F12 | F13 | F14 | F15 | F16 | F17 | F18 | F19 | F20 | F21 | F22 | F23 | F24 | F25
:--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---:
| *T1* | A | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *T2* | - | A | - | - | - | - | - | - | - | - | - | - | - | - |
| *T3* | - | - | A | - | - | - | - | - | - | - | - | - | - | - |
| *T4* | - | - | - | A | - | - | - | - | - | - | - | - | - | - |
| *T5* | - | - | - | - | A | - | - | - | - | - | - | - | - | - |
| *T6* | A | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *T7* | - | A | - | - | - | - | - | - | - | - | - | - | - | - |
| *T8* | - | - | A | - | - | - | - | - | - | - | - | - | - | - |
| *T9* | - | - | - | A | - | - | - | - | - | - | - | - | - | - |
| *T10* | - | - | - | - | - | A | - | - | - | - | - | - | - | - |
| *T16* | A | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *T17* | - | - | A | - | - | - | - | - | - | - | - | - | - | - |
| *T18* | - | - | - | A | - | - | - | - | - | - | - | - | - | - |
| *T19* | - | - | - | - | A | A | - | - | - | - | - | - | - | - |
| *T20* | - | - | - | - | - | A | - | - | - | - | - | - | - | - |
| *T21* | - | A | - | - | - | - | - | - | - | - | - | - | - | - |
| *T22* | - | - | - | A | - | - | - | - | - | - | - | - | - | - |
| *T23* | - | - | - | - | - | A | - | - | - | - | - | - | - | - |
| *T24* | - | - | A | - | - | - | - | - | - | - | - | - | - | - |
| *T25* | - | - | - | - | A | - | - | - | - | - | - | - | - | - |
| *T26* | - | - | - | - | *A* | - | - | - | - | - | - | - | - | - |
| *T27* | - | - | *A* | - | - | - | - | - | - | - | - | - | - | - |
| *T28* | - | - | - | - | - | *A* | - | - | - | - | - | - | - | - |
| *T29* | *A* | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *T30* | *A* | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *TF1* | A | - | - | - | - | - | A | - | - | - | - | - | - | - |
| *TF2* | - | A | - | - | - | - | - | A | - | - | - | - | - | - |
| *TF3* | - | - | A | - | - | - | - | - | A | - | - | - | - | - |
| *TF4* | - | - | - | A | - | - | - | - | - | A | - | - | - | - |
| *TF5* | - | - | - | - | A | - | - | - | - | - | A | - | - | - |
| *TF6* | - | - | - | - | - | A | - | - | - | - | - | - | - | - |
| *TF7* | - | - | A | - | - | - | - | - | - | - | - | - | - | - |
| *TF8* | A | - | - | - | - | - | - | - | - | - | - | - | - | - |
| *TF9* | - | - | - | A | - | - | - | - | - | - | - | - | - | - |
| *TF10* | - | - | - | - | A | - | - | - | - | - | - | - | - | - |
| *TF16* | - | A | - | - | - | - | - | - | - | - | - | - | - | - |
| *TF17* | - | - | - | A | - | - | - | - | - | - | - | - | - | - |
| *TF18* | A | - | - | - | - | A | - | - | - | - | - | - | - | - |
| *TF19* | - | - | - | - | - | A | - | - | - | - | - | - | - | - |
| *TF20* | - | - | A | - | A | - | - | - | - | - | - | - | - | - |
| *TF21* | - | A | - | - | - | - | - | - | - | A | - | - | - | - |
| *TF22* | - | - | - | - | A | - | - | - | A | - | - | - | - | - |
| *TF23* | - | - | A | - | - | - | - | - | - | A | - | - | - | - |
| *TF24* | - | - | A | - | - | - | - | - | - | - | A | - | - | - |
| *TF25* | - | - | - | - | A | - | - | - | - | - | - | A | - | - |
| *TF26* | - | - | - | - | *A| - | - | - | - | - | **A* | - | - | - |
| *TF27* | - | - | *A* | - | - | - | - | - | - | - | - | *A* | - | - |
| *TF28* | *A* | - | - | - | - | - | - | - | - | - | - | - | *A* | - |
| *TF29* | *A* | - | - | - | - | - | - | - | - | - | - | - | - | *A* |
| *TF30* | *A* | - | - | - | - | - | - | - | - | - | - | - | - | - |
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