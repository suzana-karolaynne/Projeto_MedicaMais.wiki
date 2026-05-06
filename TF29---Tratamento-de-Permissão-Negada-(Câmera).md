**ID do Teste:**

TF29

**Tipo:** Controle de Falha

Requisito Relacionado: RF06 (Permissões de Hardware)

Modo de Falha Relacionado: F29

**Descrição:** Verificar se o sistema gerencia corretamente a revogação de permissão da câmera durante o uso de funções de scanner.

Pré-condições: App aberto na funcionalidade de scanner.

**Passos:** 1. Minimizar o app e ir nas configurações do sistema operacional.

2. Revogar manualmente a permissão de câmera para o MedicaMais.

3. Retornar ao app e tentar realizar uma nova captura.

Resultado Esperado: O aplicativo não deve travar; ele deve detectar a falta de permissão e exibir uma tela instrutiva orientando o usuário a habilitar o acesso à câmera para continuar.

**Técnica de teste:**

Tabela de Decisão

Feito por: Micael silva