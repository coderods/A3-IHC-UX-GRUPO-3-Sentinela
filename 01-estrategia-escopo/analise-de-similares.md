# Análise de Similares — Sentinela

> Sistema de Gestão e Priorização de Vulnerabilidades
> Pasta sugerida no repositório: `01-estrategia-escopo/analise-de-similares.md`

## 1. Objetivo desta análise

Comparar o **Sentinela** com dois sistemas conhecidos do mesmo domínio, para decidir com base em evidência **o que implementar, o que descartar e onde concentrar esforço**. Os dois sistemas foram escolhidos por serem de código aberto (o grupo pode consultar a documentação e o repositório) e por cobrirem o mesmo problema: reunir vulnerabilidades de várias fontes em um só lugar e ajudar a decidir o que corrigir primeiro.

| | DefectDojo | Faraday |
|---|---|---|
| Origem | Projeto da comunidade OWASP | Plataforma open source da Faraday Security |
| Foco principal | Gestão de vulnerabilidades de aplicações (AppSec / DevSecOps) | Gestão colaborativa de vulnerabilidades e pentest |
| Público típico | Times de desenvolvimento e segurança | Times de pentest, red team, SOC e MSSPs |
| Licença da versão gratuita | BSD 3-Clause (Community) | GPL-3.0 (Community) |
| Modelo | Gratuito + versão Pro paga | Gratuito + versões comerciais |
| Repositório | https://github.com/DefectDojo/django-defectdojo | https://github.com/infobyte/faraday |

---

## 2. Sistema similar 1 — DefectDojo

**O que é:** uma central que recebe resultados de dezenas de ferramentas de segurança, normaliza tudo em um formato único e acompanha cada vulnerabilidade até a correção.

**Principais funcionalidades**

- **Importação de resultados de scanners** (centenas de formatos suportados) e API REST para automação.
- **Deduplicação:** o mesmo problema reportado várias vezes vira um único registro, preservando a data da primeira descoberta.
- **SLA de correção por severidade**, com alertas quando o prazo estoura.
- **Falso positivo e aceite de risco:** o aceite exige justificativa e data de expiração, o que gera trilha de auditoria e evita que o risco aceito seja esquecido.
- **Priorização por risco:** combina severidade, criticidade do ativo e sinais como EPSS (probabilidade de exploração). Parte desse recurso fica na versão paga.
- **Integração com Jira e ferramentas de ticket**, e métricas como MTTR (tempo médio de correção).
- **Organização em Produtos → Engagements → Testes → Findings.**

**Pontos fortes:** maturidade, modelo de dados bem pensado, fluxo de triagem completo.
**Pontos fracos:** interface densa e com muitas opções; curva de aprendizado alta; recursos avançados de priorização, SSO e automações ficam na versão Pro.

## 3. Sistema similar 2 — Faraday

**O que é:** plataforma colaborativa que centraliza achados de pentest e de scanners, organizada por espaços de trabalho.

**Principais funcionalidades**

- **Workspaces:** cada projeto/equipe tem seu espaço com ativos, serviços e vulnerabilidades.
- **Plugins para dezenas de ferramentas** e CLI para enviar resultados direto do terminal.
- **Agentes** que executam varreduras agendadas e devolvem os resultados.
- **Deduplicação, filtros personalizados, tags e edição em massa.**
- **Dashboard**, exportação CSV e relatórios (PDF/Word) em planos pagos.
- **Compatibilidade com CVSS v4**, notificações e integrações com sistemas de chamados.
- **Pontuação inteligente por contexto** (Faraday Enrichment), que é produto comercial.

**Pontos fortes:** boa organização por projeto, trabalho em equipe, filtros e ações em massa.
**Pontos fracos:** muito voltado a quem faz pentest; priorização avançada é paga; relatórios e limites de uso variam conforme o plano.

---

## 4. O que o Sentinela deve implementar

Itens que aparecem nos dois sistemas e são o "núcleo" esperado de qualquer ferramenta da área.

| Prioridade | Funcionalidade | Inspirada em | Observação para o escopo do grupo |
|---|---|---|---|
| Alta | **Importação de CSV** (e, se der tempo, JSON de um scanner aberto como OWASP ZAP ou Trivy) | Ambos | Já está nos wireframes; manter como porta de entrada dos dados |
| Alta | **Cadastro de ativos** (sistemas/servidores) com **criticidade** | Ambos | A criticidade do ativo é a base da priorização |
| Alta | **Cálculo de prioridade** combinando severidade (CVSS), criticidade do ativo e tempo em aberto | DefectDojo | Fórmula simples, transparente e explicada na tela |
| Alta | **Ciclo de vida do status:** novo → em análise → em correção → corrigido / falso positivo / risco aceito | DefectDojo | Define o fluxo da tela de detalhe |
| Alta | **Dashboard** com totais por severidade e por status | Ambos | Primeira tela do sistema |
| Média | **SLA por severidade** com indicador de prazo vencido | DefectDojo | Pode ser só um campo de data limite + selo visual |
| Média | **Aceite de risco com justificativa e data de expiração** | DefectDojo | Diferencial de qualidade com baixo custo |
| Média | **Filtros, busca, tags e ações em massa** na lista | Faraday | Alto impacto de usabilidade (ótimo para o A3 de IHC/UX) |
| Média | **Deduplicação simples** (mesmo CVE + mesmo ativo = um registro) | Ambos | Regra fácil de implementar e de explicar |
| Baixa | **Exportação de relatório** (CSV ou PDF) | Faraday | Só depois do núcleo estar pronto |
| Baixa | **Histórico/auditoria** de mudanças de status | DefectDojo | Útil, mas pode ficar como melhoria futura |

## 5. O que o Sentinela deve descartar (ou deixar para depois)

Recursos que existem nos similares, mas **não cabem no escopo** de um projeto acadêmico em grupo e ocupariam tempo que faria falta no essencial.

- **Centenas de integrações com scanners:** bastam CSV e, no máximo, um formato extra.
- **Agentes de varredura agendada e execução de scans:** o Sentinela *gerencia* vulnerabilidades, não as descobre.
- **SSO (SAML/OAuth), MFA e RBAC avançado:** login simples com dois perfis (admin e analista) é suficiente.
- **Integração bidirecional com Jira/ServiceNow/GitHub:** pode virar apenas um campo "link do chamado".
- **Automação por regras, API/CLI completos e dashboards customizáveis:** complexidade alta, valor baixo para a entrega.
- **Módulos de pentest** (workspaces de engajamento, ataque automatizado): fora do tema do grupo.
- **Hierarquia complexa de dados** (Produto → Engagement → Teste): simplificar para Ativo → Vulnerabilidade.

## 6. Onde dar mais atenção

Pontos em que os similares são criticados ou onde o Sentinela pode se destacar.

1. **Simplicidade e usabilidade.** Os dois sistemas têm interface densa e curva de aprendizado alta. Uma interface clara, com poucas telas e linguagem direta, é o maior diferencial possível para um trabalho de IHC/UX.
2. **Priorização explicável.** Mostrar *por que* uma vulnerabilidade está no topo (ex.: "CVSS 9.8 + ativo crítico + aberta há 30 dias") gera confiança. Nos similares, a priorização avançada fica escondida em versões pagas.
3. **Redução de ruído.** Deduplicação e fila de triagem evitam sobrecarga de alertas. Esse é o problema central que os dois sistemas tentam resolver.
4. **Fluxo de triagem completo.** Falso positivo e aceite de risco com expiração são detalhes que dão credibilidade ao sistema.
5. **Visão para gestores.** Painel com poucos indicadores claros (abertas, vencidas, críticas, MTTR) atende quem não é técnico.
6. **Qualidade dos dados de entrada.** Validar o CSV, avisar sobre linhas inválidas e mostrar um resumo da importação.
7. **Acessibilidade e responsividade**, critérios que pesam em IHC.

## 7. Resumo comparativo

| Critério | DefectDojo | Faraday | Sentinela (proposta) |
|---|---|---|---|
| Foco | AppSec / DevSecOps | Pentest e equipes de segurança | Gestão e priorização para equipes pequenas |
| Importação de dados | Centenas de formatos | Dezenas de plugins | CSV (+ 1 formato opcional) |
| Deduplicação | Sim | Sim | Regra simples |
| Priorização | Avançada (parte paga) | Contextual (paga) | Fórmula transparente e explicada |
| SLA | Sim | Limitado | Prazo por severidade |
| Aceite de risco | Sim, com expiração | Não é foco | Sim, com justificativa e expiração |
| Integrações | Muitas | Muitas | Campo de link para chamado |
| Curva de aprendizado | Alta | Média/alta | Baixa (objetivo de UX) |

## 8. Conclusão

O DefectDojo mostra como é um **fluxo completo de triagem** (SLA, falso positivo, aceite de risco) e o Faraday mostra como **organizar e filtrar** grandes volumes de dados em equipe. O Sentinela não precisa competir em quantidade de integrações: deve entregar o essencial desses dois com uma **experiência mais simples, priorização explicada e foco em quem precisa decidir o que corrigir primeiro**.

## 9. Fontes consultadas

- Documentação do DefectDojo: https://docs.defectdojo.com/
- Plataforma e blog do DefectDojo: https://defectdojo.com/
- Faraday Security: https://faradaysec.com/
- Repositório do Faraday no GitHub: https://github.com/infobyte/faraday

> Observação: funcionalidades e planos (gratuito x pago) mudam com o tempo. Confirmar nas documentações oficiais antes da entrega final.
