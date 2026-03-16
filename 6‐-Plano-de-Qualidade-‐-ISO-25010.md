# Plano de Qualidade - Projeto Ajuda Idoso (ISO/IEC 25010)

## 1. Atributos de Qualidade Relevantes
Identificamos os pilares críticos para garantir a segurança do idoso e a facilidade de uso pelos familiares:

* **Adequação Funcional:** Garante que o software realize o gerenciamento de remédios e rotinas sem falhas.
* **Usabilidade & Acessibilidade:** Crucial para que familiares e cuidadores (de diferentes idades) operem o sistema sem erros cognitivos.
* **Segurança (Confidencialidade):** Proteção rigorosa dos dados sensíveis e históricos médicos do idoso (em conformidade com a **LGPD**).
* **Confiabilidade:** O sistema deve estar sempre disponível, visto que esquecimentos de medicação podem gerar riscos à vida.
* **Manutenibilidade:** Facilidade de atualizar o código para novos requisitos médicos ou correções de bugs.

---

## 2. Metas Quantitativas e Métricas

Definimos os critérios de sucesso através de métricas objetivas para garantir a qualidade do software:

| Atributo (ISO 25010) | Métrica | Meta (Critério de Aceite) |
| :--- | :--- | :--- |
| **Funcionalidade** | Taxa de sucesso nos Casos de Teste | 100% dos requisitos (RF01 a RF06) aprovados. |
| **Usabilidade** | Escala SUS (System Usability Scale) | Pontuação mínima de 75 (Interface intuitiva). |
| **Acessibilidade** | Validação WCAG 2.1 (Nível AA) | 100% de conformidade em cores e fontes. |
| **Performance** | Tempo de resposta da API (Latência) | Média inferior a 500ms por requisição. |
| **Segurança** | Controle de Acesso e Vulnerabilidades | Zero falhas críticas e conformidade com LGPD. |
| **Qualidade de Código** | Cobertura de Testes (Code Coverage) | Mínimo de 80% das linhas de código testadas. |

---

## 3. Metodologia de Validação e Ferramentas

Para garantir o cumprimento das metas, utilizaremos o seguinte *stack* técnico:

* **Validação de Código:**
    * **Jest/PyTest:** Testes unitários para lógica de agendamento e alertas.
    * **SonarCloud/ESLint:** Análise estática para evitar débitos técnicos e *bugs* estruturais.
* **Validação de Interface e Acessibilidade:**
    * **Lighthouse/Axe DevTools:** Auditoria automática de acessibilidade e performance web.
    * **Testes de Percurso Cognitivo:** Simulação de uso pelas personas (ex: Cuidador registrando remédio).
* **Validação de Integração:**
    * **Postman/Insomnia:** Testes automatizados das rotas de API.
* **Procedimento de CI/CD:** Integração contínua via **GitHub Actions**, onde cada *Pull Request* só é aprovado se passar em todos os testes automatizados.

---

## 4. Validação em Cenário Profissional (Não Viáveis no Projeto)

Em um ambiente corporativo real, aplicaríamos os seguintes métodos avançados:

1.  **Auditoria de Conformidade LGPD:** Contratação de consultoria jurídica e técnica para validar o tratamento de dados de saúde (dados sensíveis), garantindo o direito ao esquecimento e proteção total contra vazamentos.
2.  **Testes de Estresse (Stress Testing):** Uso de **K6** ou **JMeter** para garantir que o sistema não trave caso milhares de famílias acessem os lembretes simultaneamente.
3.  **Monitoramento em Tempo Real (APM):** Implementação de ferramentas como **Datadog** ou **New Relic** para monitorar a saúde do sistema em produção.
4.  **Pentest (Teste de Intrusão):** Simulação de ataques cibernéticos para garantir que os dados médicos do idoso não sejam expostos por falhas no servidor.