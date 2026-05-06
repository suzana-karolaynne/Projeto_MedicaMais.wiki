**ID do Teste:** 

TF28

**Tipo:** Controle de Falha

Requisito Relacionado: RF06 (Scanner/OCR)

Modo de Falha Relacionado: F28

**Descrição:** Validar a recusa de dados ilegíveis ou campos em branco capturados via Scanner de Bula/OCR.

Pré-condições: Funcionalidade de câmera ativa e permissões concedidas.

**Passos:**

Utilizar o scanner em uma bula com texto propositalmente desfocado ou com iluminação insuficiente.

Observar o preenchimento automático dos campos (Nome, Dosagem).

Resultado Esperado: O sistema deve detectar a baixa confiança na leitura, informar que a captura falhou e solicitar que o usuário insira os dados manualmente, impedindo campos com caracteres inválidos.

**Técnica de teste:**

Análise de Valor de Borda

Feito por: Micael silva 