**ID do Teste:** 

TF30

**Tipo:** Controle de Falha

Requisito Relacionado: RF09 (Relatórios de Saúde)

Modo de Falha Relacionado: F30

**Descrição:** Garantir a integridade dos dados exportados em PDF, verificando se falhas de processamento geram arquivos corrompidos ou vazios.

Pré-condições: Existir histórico de medicação e atividades registrado no período selecionado.

**Passos:** 1. Acessar a aba de Relatórios.

2. Solicitar a geração do relatório semanal.

3. Simular uma interrupção de conexão ou fechamento do app durante o processamento (buffer).

4. Abrir o arquivo gerado após a conclusão.

Resultado Esperado: O sistema deve garantir que o arquivo só seja disponibilizado se estiver completo e legível. Caso ocorra erro no processamento, o usuário deve ser notificado para tentar novamente, em vez de receber um arquivo corrompido.

**Técnica de teste:**

Análise de Valor de Borda

Feito por: Micael silva