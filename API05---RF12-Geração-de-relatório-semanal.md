<html>
<body>
<!--StartFragment--><html><head></head><body>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Período Válido (Com dados) | Parâmetros de data corretos (ex: 2026-05-25 a 2026-06-01) e existem registros | 200 — OK
P2 | Formato de Data Inválido | Data enviada com formato errado (ex: 25/05/2026) | 400 — Formato de data inválido
P3 | Período Válido (Sem dados) | Parâmetros corretos, mas nenhum sinal vital registrado na semana | 200 — OK (Lista vazia)

</body></html><!--EndFragment-->
</body>
</html>