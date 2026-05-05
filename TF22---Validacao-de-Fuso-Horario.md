ID do Teste: TF22

Tipo: Controle de Falha

Requisito Relacionado: RF05

Modo de Falha Relacionado: F22

Descrição: Validar se o sistema corrige disparos de alerta quando o fuso horário do dispositivo é alterado.

Pré-condições: Medicamento agendado e dispositivo com fuso horário modificado manualmente.

Passos:

Alterar o fuso horário do celular para uma região diferente.
Aguardar o horário programado (em UTC) para o lembrete.
Resultado Esperado: O lembrete deve tocar no horário real correto, independente do fuso exibido localmente, evitando erros na medicação.
### Técnica de Teste:
Análise de Valor de Borda

Feito por: Mateus Torres