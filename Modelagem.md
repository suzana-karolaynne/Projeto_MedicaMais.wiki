# Modelagem

## Introdução

Esta página tem como objetivo organizar e centralizar o acesso aos casos de teste do sistema MedicaMais.

Os testes estão divididos entre testes de aceite e testes de controle de falha, conforme definido no modelo de caso de teste.

Técnicas de Teste Utilizadas

Para a construção dos casos de teste, foram utilizadas técnicas de teste de caixa preta:

*  Partição de Equivalência

Consiste em dividir os dados de entrada em grupos válidos e inválidos, reduzindo a quantidade de testes necessários sem perder cobertura.

*  Análise de Valor de Borda

Foca nos limites dos dados de entrada, onde há maior probabilidade de erro (ex: mínimo, máximo, antes e depois do limite).

*  Tabela de Decisão

Utilizada para representar regras de negócio complexas, combinando condições e ações possíveis do sistema.

Organização dos Casos de Teste

Os testes foram organizados da seguinte forma:

Testes de Aceite → relacionados aos requisitos (R#)
Testes de Falha → relacionados aos modos de falha (F#)

Cada teste possui uma página individual documentada conforme o modelo definido.

Modelo de Caso de Teste

Todos os testes seguem um padrão definido pelo grupo.

 Acesse o modelo aqui:
[[Modelo de Caso de Teste]]

## Testes de Aceite

- [[T1 - Cadastro do idoso]]
- [[T2 - Cadastro de usuário]]
- [[T3 - Registro de medicação]]
- [[T4 - Agenda]]
- [[T5 - Lembretes]]
- [[T6 - Validar campo emergência]]
- [[T7 - Atualizar dados do familiar]]
- [[T8 - Integridade da lista médica]]
- [[T9 - Filtro mensal da agenda]]
- [[T10 - Registro em tempo real]]
- [[T11 ‐ Baixa de Estoque Automática]]
- [[T12 ‐ Geração de Relatório Semanal]]
- [[T13 ‐ Restrição de Perfil]]
- [[T14 ‐ Registro de Sinais Vitais]]
- [[T15 ‐ Envio de Mensagem no Chat]]
- [[T16 ‐ Atualização de Condições de Saúde no Perfil do Idoso]]
- [[T17 - Edição de Horário de Medicação Contínua]]
- [[T18 - Validação de Conflito de Horários na Agenda]]
- [[T19 - Baixa de Lembrete e Registro no Histórico]]
- [[T20 - Consulta Cronológica de Histórico por Data]]
- [[T21 Vinculacao de Cuidador Secundario]]
- [[T22 Edicao de Consulta Medica]]
- [[T23 Filtro por Categoria no Historico]]
- [[T24 Suspensao de Medicacao Continua]]
- [[T25 Exibicao da Tela Inicial]]
- [[T26 - Registro de Medicação]]
- [[T27 - Segurança na Medicação]]
- [[T28 - Funcionalidade de Scanner]]
- [[T29 - Sistema de Lembretes]]
- [[T30 - Sincronização e Backup]]

## Testes de Controle de Falha

- [[TF1 - Cadastro inválido]]
- [[TF2 - Login inválido]]
- [[TF3 - Medicação incorreta]]
- [[TF4 - Falha de notificação]]
- [[TF5 - Data inválida]]
- [[TF6 - Bloqueio de campo vazio]]
- [[TF7 - Teste de carga e paginação]]
- [[TF8 - Validação de tipo de arquivo]]
- [[TF9 - Gatilho de notificação]]
- [[TF10 - Prioridade de push]]
- [[TF11 ‐ Alerta de Estoque Crítico]]
- [[TF12 ‐ Relatório sem Dados]]
- [[TF13 ‐ Tentativa de Acesso URL Proibida]]
- [[TF14 ‐ Validação de Limites Numéricos]]
- [[TF15 ‐ Simulação de Falha de Conexão no Chat]]
- [[TF16 - Tratamento de E-mail Duplicado no Cadastro de Familiar]]
- [[TF17 - Bloqueio de Agendamento Retroativo na Agenda]]
- [[TF18 - Proteção Contra Exclusão de Idoso com Histórico Ativo]]
- [[TF19 - Tratamento de Queda de Conexão ao Confirmar Atividade]]
- [[TF20 - Cancelamento em Cascata de Lembretes ao Excluir Medicação]]
- [[TF21 - Falha na Vinculacao de Perfis]]
- [[TF22 - Validacao de Fuso Horario]]
- [[TF23 Concorrencia na Confirmacao de Medicacao]]
- [[TF24 Tentativa de Edicao por Usuario Somente Leitura]]
- [[TF25 Resiliencia de Alertas no Boot]]
- [[TF26 - Validação de Unidade de Medida]]
- [[TF27 - Teste de Alerta de Interação Medicamentosa]]
- [[TF28 - Erro de Captura de OCR]]
- [[TF29 - Tratamento de Permissão Negada (Câmera)]]
- [[TF30 - Integridade de Exportação de Dados]]

## Observação

Novos testes devem ser adicionados a esta página seguindo a numeração sequencial definida para cada um.