## 2 - Regras de Negócio

### Introdução

As regras de negócio definem as restrições e diretrizes que orientam o funcionamento do sistema MedicaMais, garantindo segurança, organização e integridade das informações relacionadas ao cuidado do idoso.

---

### Regras de Negócio

#### RN01 - Controle de cadastro
Cadastro restrito a familiares ou responsáveis autorizados pelo cuidado do idoso.

---

#### RN02 - Níveis de acesso
Permitir a definição de diferentes níveis de acesso entre os usuários cadastrados, conforme seu papel (responsável, familiar ou cuidador).

---

#### RN03 - Controle de edição de dados
Registro e atualização das informações pessoais e de saúde do idoso realizados apenas por usuários autorizados.

---

#### RN04 - Confidencialidade dos dados
Garantia da proteção e confidencialidade dos dados pessoais e médicos do idoso, em conformidade com as normas de privacidade.

---

#### RN05 - Registro de atividades de cuidado
Permitir o registro de tarefas de cuidado, como administração de medicamentos, alimentação e acompanhamento diário.

---

#### RN06 - Distribuição de responsabilidades
Permitir a divisão e atribuição de tarefas entre os membros da família.

---

#### RN07 - Gestão de compromissos de saúde
Permitir o registro de consultas médicas, exames e outros compromissos relacionados à saúde do idoso.

---

#### RN08 - Sistema de lembretes
Emitir notificações para horários de medicação, consultas e atividades importantes.

---

#### RN09 - Histórico de atividades
Manter um histórico das atividades realizadas no cuidado do idoso.

---

#### RN10 - Autenticação de acesso
Acesso ao sistema condicionado à autenticação por login e senha.

---

#### RN11 - Baixa Automática de Estoque
Subtrair automaticamente a dose correspondente do estoque do medicamento no momento em que o status do lembrete de medicação for marcado como "Concluído" pelo cuidador.

---

#### RN12 - Fechamento de Relatório Semanal
Compilar os dados registrados (medicações, histórico e sinais vitais) de segunda-feira a domingo e gerar/fechar automaticamente o relatório semanal até as 23h59 de domingo.

---

#### RN13 - Restrição de Exclusão por Perfil
Usuários classificados como "Cuidadores Secundários" não possuem privilégios para excluir registros de histórico, editar prescrições médicas ou remover perfis de idosos, sendo limitados apenas a ações de leitura e inclusão de dados diários.

---

#### RN14 - Validação de Sinais Vitais
Validar os dados de sinais vitais inseridos, bloqueando o envio de valores irreais (ex.: temperatura fora da faixa fisiológica de 34°C a 43°C) e exibindo uma mensagem de erro na tela.

---

#### RN15 - Limites e Restrições do Chat
Mensagens enviadas no chat limitadas a no máximo 500 caracteres por envio. O envio de anexos não pode exceder 5 MB para evitar sobrecarga no banco de dados.