## Plano de Qualidade - Projeto MedicaMais (ISO/IEC 25010)

### Introdução

Este plano de qualidade tem como objetivo definir os atributos, métricas e métodos de validação que serão utilizados para garantir a qualidade do sistema MedicaMais, com base no modelo de qualidade ISO/IEC 25010.

Considerando que o sistema atua diretamente no cuidado com o idoso, foram priorizados atributos que garantem segurança, confiabilidade e facilidade de uso.

---

### 1. Atributos de Qualidade Relevantes

Os principais atributos de qualidade considerados para o sistema MedicaMais são:

- **Completude Funcional**: Garantia de que todas as funcionalidades necessárias para o acompanhamento do idoso estejam disponíveis no sistema.

- **Correção Funcional**: Garantia de que os resultados apresentados pelo sistema sejam corretos e consistentes.

- **Acessibilidade**: Possibilidade de utilização do sistema por usuários com diferentes níveis de conhecimento tecnológico.

- **Operabilidade**: Facilidade de navegação e execução das funcionalidades pelos familiares e cuidadores.

- **Confidencialidade**: Proteção dos dados pessoais e médicos do idoso contra acessos não autorizados.

- **Integridade**: Garantia de que as informações armazenadas não sejam alteradas indevidamente.

- **Disponibilidade**: Capacidade do sistema de permanecer acessível quando necessário.

- **Modificabilidade**: Facilidade para realizar correções e evoluções futuras no sistema.

---

### 2. Metas Quantitativas, Métricas e Metodologia de Qualidade

| Atributo de Qualidade | Métrica | Meta (Critério de Aceite) | Metodologia de Qualidade |
|----------------------|----------|----------------------------|--------------------------|
| Completude Funcional | Taxa de sucesso nos testes | 100% dos requisitos (RF01 a RF06) aprovados | Testes unitários com Jest / PyTest |
| Correção Funcional | Taxa de aprovação dos casos de teste | 100% dos testes executados sem falhas críticas | Testes funcionais e de integração |
| Acessibilidade | WCAG 2.1 (Nível AA) | 100% de conformidade | Lighthouse / Axe DevTools |
| Operabilidade | Escala SUS | Pontuação mínima de 75 | Testes de percurso cognitivo |
| Confidencialidade | Controle de acesso | Zero falhas críticas de segurança | Análise estática com SonarCloud / ESLint |
| Integridade | Consistência dos dados | 100% dos registros armazenados corretamente | Testes de validação e integração |
| Disponibilidade | Tempo de funcionamento do sistema | Disponibilidade durante toda a execução dos testes | Testes de integração |
| Modificabilidade | Cobertura de testes | Mínimo de 80% | GitHub Actions para execução automática dos testes |

---

### 3. Validação em Cenário Profissional

Em um ambiente corporativo, seriam aplicadas práticas adicionais:

- Auditoria de conformidade com a LGPD
- Testes de estresse (K6 / JMeter)
- Monitoramento em tempo real (Datadog / New Relic)
- Testes de intrusão (Pentest)

---

### Considerações Finais

A aplicação das práticas descritas garante que o sistema atenda aos padrões de qualidade exigidos, reduzindo riscos e aumentando a confiabilidade do produto final.

