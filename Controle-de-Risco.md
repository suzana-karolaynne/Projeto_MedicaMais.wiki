# Controle de Risco

## Introdução

O controle de risco do sistema MedicaMais foi realizado com base na técnica FMEA (Failure Mode and Effects Analysis), que permite identificar possíveis falhas no sistema, compreender seus impactos e definir ações para prevenir ou reduzir seus efeitos.

Considerando que o sistema está diretamente relacionado ao cuidado com o idoso, onde inclui medicação, consultas e rotinas, a análise de risco se torna essencial para garantir segurança, confiabilidade e organização das informações.

## Tabela FMEA

A seguir são apresentados alguns dos principais modos de falha identificados no sistema, levando em consideração situações reais de uso pelos familiares e cuidadores:

| ID | Função | Modo de Falha | Efeito | Causa | Severidade (S) | Ocorrência (O) | Detecção (D) | RPN | Ação de Controle |
|----|--------|--------------|--------|-------|----------------|----------------|--------------|-----|-----------------|
| F1 | Cadastro do idoso | Cadastro realizado sem contato de emergência | Dificuldade em acionar ajuda em situações críticas | Usuário ignora campo obrigatório | 9 | 4 | 3 | 108 | Bloquear envio do formulário até preenchimento do campo e destacar visualmente |
| F2 | Autenticação | Acesso ao sistema com credenciais incorretas aceitas | Exposição de dados sensíveis do idoso | Falha na validação de login | 10 | 2 | 4 | 80 | Implementar validação de credenciais com retorno de erro ao usuário |
| F3 | Registro de medicação | Cadastro de medicamentos com horários conflitantes | Possível administração incorreta ou duplicada de medicamentos | Falta de verificação de conflito de horários | 9 | 5 | 5 | 225 | Exibir alerta ao detectar horários iguais ou próximos |
| F4 | Sistema de lembretes | Lembrete de medicação não exibido no horário correto | Esquecimento da medicação, podendo comprometer a saúde do idoso | Falha no agendamento interno do sistema | 10 | 3 | 6 | 180 | Realizar testes de envio automático e registrar falhas de execução |
| F5 | Agenda de consultas | Agendamento de consulta em data passada | Compromisso inválido registrado, causando confusão na agenda | Falta de validação de data | 7 | 4 | 3 | 84 | Impedir seleção de datas anteriores à atual no calendário |
| F6 | Histórico de atividades | Logs de cuidados ficam órfãos ou inacessíveis | Perda de rastreabilidade sobre quem realizou a atividade | Deleção física de usuário (cuidador) sem tratar chaves estrangeiras | 8 | 3 | 4 | 96 | Implementar soft delete ou manter o registro com a etiqueta "Usuário Removido" |
| F7 | Registro de medicação | Lentidão crítica no carregamento da listagem | Usuário não consegue visualizar os remédios a tempo (timeout) | Consulta ao banco de dados sem paginação ou índices adequados | 7 | 5 | 3 | 105 | Implementar paginação no backend e indexação em colunas de data e ID |
| F8 | Cadastro do idoso | Upload de arquivos maliciosos ou scripts no campo de foto | Comprometimento da segurança do servidor e dos dados de outros usuários | Falta de validação de extensão e MIME type no upload | 10 | 2 | 5 | 100 | Validar extensões (ex: .jpg, .png) e processar imagens via buffer seguro |
| F9 | Agenda de consultas | Alteração de consulta confirmada sem aviso aos envolvidos | Desencontro do idoso com o médico/cuidador | Falta de gatilho (trigger) de notificação na rota de update da agenda | 8 | 4 | 4 | 128 | Implementar serviço automático de notificação ao detectar mudança de status ou data |
| F10 | Sistema de lembretes | Notificação de remédio ignorada pelo sistema operacional | Idoso não recebe o alerta e perde a dose do medicamento | Lembrete enviado sem prioridade máxima no payload de push | 10 | 5 | 7 | 350 | Configurar prioridade "Alta" no serviço de push e tratar permissões de bateria |
| F11 | Controle de Estoque | Medicamento acaba sem aviso prévio | Interrupção do tratamento por falta de insumo | Falha no gatilho de "estoque baixo" | 9 | 4 | 4 | 144 | Implementar alerta visual e notificação quando o estoque atingir 5 unidades/doses |
| F12 | Relatórios de Saúde | Geração de relatório com dados zerados ou incompletos | Decisão médica baseada em informações erradas | Falha na query de consolidação de dados semanais | 8 | 3 | 5 | 120 | Validar consistência de dados antes da geração do PDF/Visualização |
| F13 | Gestão de Acessos | Cuidador visualiza dados financeiros/pessoais da família | Quebra de privacidade e exposição de dados sensíveis | Configuração incorreta de permissões (ACL) | 7 | 2 | 6 | 84 | Aplicar máscara de dados e níveis de acesso distintos para Cuidadores e Familiares |
| F14 | Registro de Bio-sinais | Cadastro de pressão arterial ou glicose com valores impossíveis | Alarme falso de emergência ou erro de triagem | Falha de validação de limite de campos numéricos | 8 | 5 | 3 | 120 | Implementar travas de valores mínimos e máximos (ex: Pressão > 30) |
| F15 | Chat de Comunicação | Mensagem de emergência do cuidador não é entregue | Família não é avisada de uma intercorrência em tempo real | Falha na conexão com o socket/servidor de mensagens | 10 | 3 | 5 | 150 | Implementar confirmação de leitura e fallback para SMS/Push em caso de falha no chat |
| F16 | Cadastro de familiar | Tentativa de cadastro com e-mail já existente | Duplicação de conta e erro de acesso | Falta de validação de unicidade no banco de dados | 7 | 3 | 3 | 63 | Validar unicidade do e-mail e exibir erro amigável |
| F17 | Agenda de consultas | Agendamento retroativo não bloqueado | Inconsistência na agenda e no histórico de cuidados | Falta de restrição no calendário do frontend/backend | 7 | 4 | 2 | 56 | Bloquear seleção de data no passado e exibir alerta |
| F18 | Gerenciamento de Perfil | Exclusão de idoso com histórico ativo | Perda irreversível de dados médicos vitais | Ausência de trava de exclusão com chave estrangeira ativa | 9 | 2 | 4 | 72 | Bloquear exclusão definitiva e sugerir inativação (arquivamento) |
| F19 | Histórico de atividades | Falha de conexão ao confirmar cuidado | Perda do registro de administração de medicação | Falta de armazenamento local (cache) no app | 8 | 4 | 4 | 128 | Salvar confirmação localmente e sincronizar ao reconectar |
| F20 | Sistema de lembretes | Manutenção de lembretes após exclusão do remédio | Alarme fantasma disparado, gerando confusão | Lembretes não são cancelados em cascata | 8 | 3 | 4 | 96 | Excluir/inativar gatilhos automaticamente ao deletar a medicação raiz |
| F21 | Cadastro de usuários familiares | Cuidador cadastrado sem visualização do perfil do idoso | Cuidador fica impossibilitado de acessar a agenda e acompanhar as rotinas | Falha na gravação da tabela associativa de vínculo cuidador-idoso no banco de dados | 8 | 4 | 3 | 96 | Garantir transação atômica (rollback) no cadastro caso a vinculação falhe |
| F22 | Sistema de lembretes | Disparo do alerta em fuso horário incorreto | Administração do medicamento na hora errada caso haja viagem ou mudança de região | Falta de normalização do horário para UTC antes de salvar no banco | 9 | 3 | 4 | 108 | Padronizar salvamento de datas em UTC e converter no frontend |
| F23 | Histórico de atividades | Dupla confirmação de uma mesma dose de medicação | Risco grave de superdosagem se dois cuidadores marcarem juntos | Ausência de controle de concorrência para requisições simultâneas | 10 | 4 | 5 | 200 | Implementar trava de concorrência e validar status antes da confirmação |
| F24 | Registro de medicação | Edição de dosagem feita por usuário com nível apenas de leitura | Alteração incorreta do tratamento, prejudicando a saúde do paciente | Validação da permissão do usuário feita apenas no frontend (API Bypass) | 9 | 2 | 6 | 108 | Validar os tokens e níveis de permissão (ACL) nos middlewares das rotas |
| F25 | Sistema de lembretes | Alerta não recuperado após o celular ser desligado/descarregado | Idoso fica sem a medicação pois o lembrete pendente não tocou no reinício | Falta de serviço (broadcast receiver) para reavaliar alarmes no boot | 10 | 5 | 6 | 300 | Registrar um serviço em background para reescalonar alarmes após o boot |ID | Função | Modo de Falha | Efeito | Causa | Severidade (S) | Ocorrência (O) | Detecção (D) | RPN | Ação de Controle
F26 | Registro de medicação | Seleção de unidade de medida incorreta (ex: gotas em vez de ml) | Administração de dosagem errada, gerando risco à saúde | Interface ambígua ou erro de seleção do usuário | 10 | 3 | 4 | 120 | Implementar ícones visuais distintos e confirmação de unidade para doses líquidas
F27 | Registro de medicação | Interação medicamentosa não detectada pelo sistema | Reação adversa grave por mistura de substâncias incompatíveis | Ausência de cruzamento de dados entre medicamentos cadastrados | 10 | 2 | 6 | 120 | Implementar alerta automático ao detectar cadastro de remédios com interação conhecida
F28 | Registro de medicação | Falha na leitura de dados via Scanner/OCR | Cadastro de nome ou dosagem errada no perfil do idoso | Baixa qualidade da câmera ou iluminação inadequada na bula | 8 | 4 | 3 | 96 | Validar dados lidos com banco de dados oficial e exigir revisão manual antes de salvar
F29 | Sistema de lembretes | Disparo de alerta em fuso horário incorreto após viagem | Medicação administrada fora da janela terapêutica correta | O sistema não sincroniza o offset do fuso horário local com o servidor | 9 | 3 | 4 | 108 | Normalizar horários em UTC e disparar alerta de "ajuste de fuso" ao detectar mudança
F30 | Gestão de Dados | Falha na sincronização de dados com a nuvem | Perda de registros históricos de medicação e consultas | Queda de conexão persistente ou erro no token de autenticação | 9 | 2 | 5 | 90 | Implementar fila de sincronização (offline-first) com aviso de "Dados pendentes"

## Matriz FMEA

## Matriz FMEA

A matriz abaixo apresenta uma visão geral dos riscos mapeados (F1 a F25), considerando:

- Severidade: Baixa (1–3), Média (4–6), Alta (7–10)
- Ocorrência: Baixa (1–3), Média (4–6), Alta (7–10)

| Severidade \ Ocorrência | Baixa (1–3) | Média (4–6) | Alta (7–10) |
|------------------------|------------|------------|------------|
| **Alta (7–10)**        | F2, F8, F13, F18, F24 | F1, F4, F6, F9, F11, F12, F15, F19, F20, F21, F22, F23 | F3, F7, F10, F14, F25 |
| **Média (4–6)**        | - | F5, F16, F17 | - |
| **Baixa (1–3)**        | - | - | - |
---
Os modos de falha com maior RPN (ex: F10, F23 e F25) foram priorizados para implementação de testes e ações corretivas, por apresentarem maior risco ao sistema e ao usuário final.

## Ações de Controle Baseadas em Testes

As ações de controle foram definidas com base na criação de testes que simulam situações reais de falha no sistema.

### TF1 – Cadastro sem contato de emergência
- **Descrição:** Verificar se o sistema impede o cadastro do idoso sem o preenchimento do contato de emergência.
- **Modo de Falha:** F1  

### TF2 – Tentativa de login inválido
- **Descrição:** Validar o comportamento do sistema ao inserir credenciais incorretas.
- **Modo de Falha:** F2  

### TF3 – Conflito de horários de medicação
- **Descrição:** Testar o cadastro de medicamentos com horários iguais ou muito próximos.
- **Modo de Falha:** F3  

### TF4 – Falha no envio de lembrete
- **Descrição:** Verificar se o sistema dispara corretamente notificações no horário programado.
- **Modo de Falha:** F4  

### TF5 – Seleção de data inválida na agenda
- **Descrição:** Tentar cadastrar uma consulta em data anterior à atual.
- **Modo de Falha:** F5  

### TF6 – Exclusão de Cuidador com Histórico
- **Descrição:** Verificar se o sistema impede a exclusão de um cuidador com registros e aplica soft delete.
- **Modo de Falha:** F6  

### TF7 – Timeout na Listagem de Medicação
- **Descrição:** Validar o tempo de carregamento e a paginação da listagem de remédios.
- **Modo de Falha:** F7  

### TF8 – Upload de Arquivo Malicioso
- **Descrição:** Tentar enviar um arquivo executável (.exe) no campo de foto do perfil.
- **Modo de Falha:** F8  

### TF9 – Alteração de Consulta sem Notificação
- **Descrição:** Alterar a data de uma consulta confirmada e verificar se o alerta automático é disparado.
- **Modo de Falha:** F9  

### TF10 – Prioridade de Push Notification
- **Descrição:** Simular envio de lembrete com dispositivo em modo de economia de energia.
- **Modo de Falha:** F10  

### TF11 – Alerta de Estoque Crítico
- **Descrição:** Tentar administrar um remédio cujo estoque atinja 5 unidades e verificar se o alerta é exibido.
- **Modo de Falha:** F11

### TF12 – Relatório sem Dados
- **Descrição:** Tentar gerar um relatório de um idoso sem registros no período e verificar a mensagem de erro amigável.
- **Modo de Falha:** F12

### TF13 – Tentativa de Acesso URL Proibida
- **Descrição:** Forçar o acesso a uma página administrativa com perfil de Cuidador e validar o bloqueio.
- **Modo de Falha:** F13

### TF14 – Validação de Limites Numéricos
- **Descrição:** Tentar cadastrar valores vitais impossíveis (ex: frequência cardíaca 999) e verificar o bloqueio.
- **Modo de Falha:** F14

### TF15 – Simulação de Falha de Conexão no Chat
- **Descrição:** Simular queda de internet durante o envio de mensagem e verificar o alerta de erro no envio.
- **Modo de Falha:** F15

### TF16 – Tratamento de E-mail Duplicado no Cadastro de Familiar
- **Descrição:** Validar a restrição do sistema ao tentar cadastrar um familiar utilizando um e-mail já existente.
- **Modo de Falha:** F16

### TF17 – Bloqueio de Agendamento Retroativo na Agenda
- **Descrição:** Validar o impedimento de registrar compromissos com datas ou horários que já passaram.
- **Modo de Falha:** F17

### TF18 – Proteção Contra Exclusão de Idoso com Histórico Ativo
- **Descrição:** Validar o bloqueio da exclusão de um perfil de idoso que já possui registros de atividades e cuidados associados.
- **Modo de Falha:** F18

### TF19 – Tratamento de Queda de Conexão ao Confirmar Atividade (Modo Offline)
- **Descrição:** Validar a capacidade do sistema de armazenar dados localmente caso o dispositivo perca a internet no momento da confirmação de um cuidado.
- **Modo de Falha:** F19

### TF20 – Cancelamento em Cascata de Lembretes ao Excluir Medicação
- **Descrição:** Validar se o sistema inativa corretamente todos os gatilhos de notificação futuros vinculados a um medicamento que foi removido.
- **Modo de Falha:** F20

### TF21 – Falha na Vinculação de Perfis
- **Descrição:** Simular falha na etapa do banco de dados ao gravar o vínculo e verificar se o cadastro do cuidador sofre rollback para não ficar isolado.
- **Modo de Falha:** F21

### TF22 – Validação de Fuso Horário
- **Descrição:** Alterar o fuso horário do dispositivo e verificar se o lembrete de medicação toca no momento exato e sincronizado com o servidor.
- **Modo de Falha:** F22

### TF23 – Concorrência na Confirmação de Medicação
- **Descrição:** Enviar duas requisições simultâneas de confirmação da mesma dose e verificar se o sistema bloqueia a segunda requisição, evitando duplicidade.
- **Modo de Falha:** F23

### TF24 – Tentativa de Edição por Usuário Somente Leitura (API Bypass)
- **Descrição:** Enviar requisição direta para a API de medicação usando um token de usuário sem permissão de edição e verificar se o backend bloqueia a ação.
- **Modo de Falha:** F24

### TF25 – Resiliência de Alertas no Reboot
- **Descrição:** Agendar um lembrete, reiniciar o dispositivo móvel, e verificar se o sistema operacional reescalona e dispara o alerta corretamente após o boot.
- **Modo de Falha:** F25


## Considerações

A análise realizada permitiu identificar pontos críticos do sistema que podem impactar diretamente o cuidado com o idoso. As ações de controle definidas buscam minimizar esses riscos por meio de validações e testes específicos.

A estrutura adotada também facilita a expansão da análise, permitindo que novos modos de falha sejam adicionados conforme o desenvolvimento do sistema evolui.