# Modelo de Caso de Teste

## Introdução

Este modelo tem como objetivo padronizar a criação dos casos de teste do sistema MedicaMais, garantindo consistência, clareza e rastreabilidade entre os requisitos, modos de falha e testes desenvolvidos.

Todos os integrantes do grupo devem seguir este padrão na criação de novos testes.


## Estrutura do Caso de Teste

Cada caso de teste deve conter as seguintes informações:

### ID do Teste:
Identificação única do teste (ex: T1, TF1)

### Tipo:
- Aceite (relacionado a requisitos)
- Controle de Falha (relacionado aos modos de falha)

### Requisito Relacionado:
Código do requisito (ex: R1, R2...)

### Modo de Falha Relacionado:
Código da falha (ex: F1, F2...)  
(Caso não se aplique, utilizar "-")

### Descrição:
Breve explicação do objetivo do teste.

### Pré-condições:
Condições necessárias antes da execução do teste.

### Passos:
1. Passo 1  
2. Passo 2  
3. Passo 3  

### Resultado Esperado:
Comportamento esperado do sistema após a execução do teste.

### Técnica de Teste:
Tipo de teste ideal

## Orientações

- Cada teste deve ser criado em uma página separada na Wiki  
- Utilizar a numeração sequencial (T6, T7... / TF6, TF7...)  
- Manter a descrição clara e objetiva  
- Evitar descrições genéricas  
- Garantir coerência com os requisitos e modos de falha  


## Exemplo

### ID do Teste:
T1

### Tipo:
Aceite

### Requisito Relacionado:
R1

### Modo de Falha Relacionado:
-

### Descrição:
Validar o cadastro do idoso com dados válidos.

### Pré-condições:
Usuário autenticado no sistema.

### Passos:
1. Acessar a tela de cadastro  
2. Preencher os dados corretamente  
3. Confirmar o cadastro  

### Resultado Esperado:
O sistema deve cadastrar o idoso com sucesso e exibir os dados.

### Técnica de Teste:
Partição de Equivalência
