## Plano de Qualidade - Projeto MedicaMais (ISO/IEC 25010)

### Introdução

Este plano de qualidade tem como objetivo definir os atributos, métricas e métodos de validação que serão utilizados para garantir a qualidade do sistema MedicaMais, com base no modelo de qualidade ISO/IEC 25010.

Considerando que o sistema atua diretamente no cuidado com o idoso, foram priorizados atributos que garantem segurança, confiabilidade e facilidade de uso.



### 1. Atributos de Qualidade Relevantes

Os principais atributos considerados são:

- **Adequação Funcional**: Garante que o sistema atenda corretamente aos requisitos definidos.
- **Usabilidade e Acessibilidade**: Permite que usuários de diferentes perfis utilizem o sistema com facilidade.
- **Segurança (Confidencialidade)**: Protege dados sensíveis conforme a LGPD.
- **Confiabilidade**: Garante disponibilidade contínua do sistema.
- **Manutenibilidade**: Facilita correções e evolução do sistema.



### 2. Metas Quantitativas e Métricas

| Atributo (ISO 25010) | Métrica | Meta (Critério de Aceite) |
|----------------------|--------|----------------------------|
| Adequação Funcional | Taxa de sucesso nos testes | 100% dos requisitos (RF01 a RF06) aprovados |
| Usabilidade | Escala SUS | Pontuação mínima de 75 |
| Acessibilidade | WCAG 2.1 (Nível AA) | 100% de conformidade |
| Performance | Tempo de resposta da API | Média inferior a 500ms |
| Segurança | Controle de acesso | Zero falhas críticas |
| Manutenibilidade | Cobertura de testes | Mínimo de 80% |



### 3. Metodologia de Validação e Ferramentas

#### Validação de Código
- Jest / PyTest → Testes unitários  
- SonarCloud / ESLint → Análise estática  

#### Validação de Interface e Acessibilidade
- Lighthouse / Axe DevTools → Auditoria automática  
- Testes de percurso cognitivo → Simulação de uso real  

#### Validação de Integração
- Postman / Insomnia → Testes de API  

#### Integração Contínua
- GitHub Actions → Execução automática de testes em cada Pull Request  



### 4. Validação em Cenário Profissional

Em um ambiente corporativo, seriam aplicadas práticas adicionais:

- Auditoria de conformidade com a LGPD  
- Testes de estresse (K6 / JMeter)  
- Monitoramento em tempo real (Datadog / New Relic)  
- Testes de intrusão (Pentest)  



### Considerações Finais

A aplicação das práticas descritas garante que o sistema atenda aos padrões de qualidade exigidos, reduzindo riscos e aumentando a confiabilidade do produto final.