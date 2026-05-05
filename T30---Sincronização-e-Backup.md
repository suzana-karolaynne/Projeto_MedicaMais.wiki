Com base no que a gente já estruturou e focando em não repetir o que você já listou (do T1 ao T25), aqui estão os seus 5 Testes de Aceite (T26 a T30).

Eles foram desenhados para validar o "caminho feliz" das funcionalidades que mapeamos nos riscos recentes, garantindo que o sistema entregue o que o usuário espera.

ID do Teste: T26
Objetivo: Garantir que o sistema aceite e exiba corretamente unidades de medida específicas para medicamentos líquidos.


Requisito Relacionado: R3 (Registro de Medicação)   

Passos:

Acessar a aba "Adicionar Medicamento".

Preencher o nome do remédio.

No seletor de unidade, escolher a opção "Gotas".

Definir a dose (ex: 20) e clicar em "Salvar".

Resultado Esperado: O medicamento deve ser listado no card principal exibindo claramente a unidade "20 Gotas".

ID do Teste: T27
Objetivo: Validar a exibição de informações de segurança e bula simplificada para o cuidador.


Requisito Relacionado: R3 (Segurança na Medicação)   

Passos:

Acessar a lista de "Meus Medicamentos".

Clicar em um medicamento já cadastrado.

Selecionar a opção "Informações de Segurança" ou ícone de "Bula".

Resultado Esperado: O sistema deve exibir de forma legível as contraindicações e cuidados principais daquela substância.

ID do Teste: T28
Objetivo: Verificar o preenchimento automático de campos através do escaneamento do código de barras da medicação.


Requisito Relacionado: R6 (Funcionalidade de Scanner)   

Passos:

Iniciar o cadastro de um novo medicamento.

Clicar no ícone de "Câmera/Scanner".

Posicionar o código de barras de uma caixa de remédio em frente à câmera.

Resultado Esperado: O sistema deve identificar o produto e preencher automaticamente os campos "Nome" e "Fabricante".

ID do Teste: T29
Objetivo: Garantir que o sistema ajuste os lembretes automaticamente conforme o horário local do dispositivo (Fuso Horário).


Requisito Relacionado: R5 (Sistema de Lembretes)   

Passos:

Configurar um lembrete de medicação.

Alterar o horário/fuso do sistema operacional do celular.

Observar a lista de próximos horários dentro do app MedicaMais.

Resultado Esperado: O aplicativo deve atualizar o horário da próxima dose para coincidir com o novo horário local, mantendo o intervalo correto.

ID_do Teste: T30
Objetivo: Validar a recuperação total de dados e histórico ao realizar login em um novo dispositivo.


Requisito Relacionado: R8 (Sincronização e Backup)   

Passos:

Realizar o logout da conta atual.

Fazer login em um dispositivo diferente (ou reinstalar o app).

Acessar a aba de "Histórico" e "Agenda".

Resultado Esperado: Todos os dados cadastrados anteriormente, incluindo idosos vinculados e registros de doses, devem ser carregados via nuvem.

Feito por: Micael Silva