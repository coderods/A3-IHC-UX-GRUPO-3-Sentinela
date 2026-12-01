# 03 – Esqueleto

Entregável 3 da A3 (IHC & UX 2026.2): wireframes de baixa fidelidade e avaliação inicial do **Sentinela**.

- Fluxo e mapa: [`../02-estrutura`](../02-estrutura/)
- Protótipo navegável (alta fidelidade): [`../src/sentinela-prototipo.html`](../src/sentinela-prototipo.html)

> Os wireframes abaixo são esquemas em texto. Se a turma exigir imagem, redesenhe-os no Figma ou no papel seguindo a mesma estrutura e coloque o link ou a foto em [`../evidencias`](../evidencias/).

## Recorte

RF03 (consultar vulnerabilidades e ver o detalhe), RF04 (classificação por criticidade) e RF07 (responsável e prazo). A lista ordenada por risco (RF05) e o estado do tratamento (RF08) aparecem como apoio.

## W1 – Lista por criticidade (RF03 e RF04)

```
┌──────────────────────────────────────────────────────────────┐
│ [escudo] Sentinela        Vulnerabilidades  Ativos  Relatórios│
├──────────────────────────────────────────────────────────────┤
│ Vulnerabilidades por prioridade                              │
│ A lista começa pelo que deve ser corrigido primeiro.         │
│                                                              │
│ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐                  │
│ │ 2      │ │ 2      │ │ 2      │ │ 0      │                  │
│ │Críticas│ │ Altas  │ │ Médias │ │ Baixas │  (em aberto)     │
│ └────────┘ └────────┘ └────────┘ └────────┘                  │
│                                                              │
│ Buscar [__________]  Gravidade [Todas v]  Status [Todos v]   │
│ [Limpar filtros]                                             │
│                                                              │
│ 7 vulnerabilidades encontradas                               │
│ ┌────────────┬──────────────────────┬──────────┬───────────┐ │
│ │ Prioridade │ Vulnerabilidade      │ Gravidade│ Status    │ │
│ ├────────────┼──────────────────────┼──────────┼───────────┤ │
│ │ 100 ████   │ Injeção de SQL…      │ [Crítica]│[Aberta]   │ │
│ │ 100 ████   │ Biblioteca de logs…  │ [Crítica]│[Em correção]│
│ │  57 ██     │ Certificado TLS…     │ [Alta]   │[Aberta]   │ │
│ │  …                                                       │ │
│ └────────────┴──────────────────────┴──────────┴───────────┘ │
└──────────────────────────────────────────────────────────────┘
```

Clicar em uma linha abre W2.

## W2 – Detalhe, responsável e prazo (RF03 e RF07)

```
                         ┌─────────────────────────────────────┐
  (lista escurecida)     │                          [Fechar]   │
                         │ [Crítica · prioridade 100]           │
                         │ Injeção de SQL no login             │
                         │ O campo de usuário aceita comandos… │
                         │                                     │
                         │ ┌ Por que esta prioridade? ───────┐ │
                         │ │ Gravidade (CVSS 9.8): +59       │ │
                         │ │ Exposto na internet: +20        │ │
                         │ │ Exploração ativa conhecida: +15 │ │
                         │ │ Ativo de alta criticidade: +10  │ │
                         │ │ (soma limitada a 100)           │ │
                         │ └─────────────────────────────────┘ │
                         │ Ativo ........ portal-clientes      │
                         │ Responsável .. Equipe de Backend    │
                         │ Prazo ........ Não definido         │
                         │ Status ....... Aberta               │
                         │                                     │
                         │ ┌ Atribuir responsável e prazo ───┐ │
                         │ │ Responsável [Equipe de Backend v]│ │
                         │ │ Prazo       [__/__/____]        │ │
                         │ │ (mensagem de erro, se houver)   │ │
                         │ │ [Salvar atribuição]             │ │
                         │ └─────────────────────────────────┘ │
                         │ [Iniciar correção]                  │
                         └─────────────────────────────────────┘
```

## W3 – Confirmação e sucesso

```
        ┌───────────────────────────────────────┐
        │ Iniciar correção?                     │
        │ Esta vulnerabilidade passará para     │
        │ "Em correção" e o responsável será    │
        │ avisado.                              │
        │                                       │
        │            [Cancelar] [Iniciar correção]│
        └───────────────────────────────────────┘

        ┌────────────────────────────────────────────┐
        │ Correção iniciada: Injeção de SQL no login │   (aviso temporário)
        └────────────────────────────────────────────┘
```

## W4 – Estados de exceção

```
Erro de carregamento                 Lista vazia
┌──────────────────────────────┐     ┌──────────────────────────────┐
│ Não foi possível carregar    │     │ Nenhuma vulnerabilidade com  │
│ as vulnerabilidades          │     │ esses filtros                │
│ A conexão falhou. Seus dados │     │ Remova algum filtro ou busque│
│ não foram alterados.         │     │ por outro termo.             │
│ [Tentar novamente]           │     │ [Limpar filtros]             │
└──────────────────────────────┘     └──────────────────────────────┘

Prazo inválido (dentro de W2)
│ Prazo [__/__/____]                                   │
│ O prazo não pode ser uma data que já passou.         │
│ Escolha hoje ou uma data futura.                     │
```

## Como os wireframes atendem ao enunciado

| Exigência | Onde aparece |
|---|---|
| Criticidade com rótulo textual | W1 e W2: etiqueta "Crítica", "Alta", "Média" ou "Baixa" (a cor só reforça) |
| Estado do tratamento | W1 (coluna Status) e W2 (campo Status): Aberta, Em correção, Corrigida |
| Confirmação | W3: diálogo antes de mudar o status |
| Recuperação de erros | W4: nova tentativa, limpar filtros e mensagem no campo de prazo |

## Avaliação inicial

### 1. Avaliação heurística (Nielsen)

Feita pelo grupo sobre o protótipo. _Revisar e acrescentar o que os outros integrantes encontrarem._

| Heurística | Resultado | Observação |
|---|---|---|
| Visibilidade do estado do sistema | Atende | Carregamento, contagem de resultados e avisos de sucesso |
| Correspondência com o mundo real | Atende em parte | "CVSS" e "exploração ativa" exigem conhecimento técnico (público-alvo é técnico) |
| Controle e liberdade | Atende | Cancelar na confirmação, Reabrir e Esc para fechar |
| Consistência | Atende | Mesmos termos de status em toda a interface |
| Prevenção de erros | Atende | Confirmação antes de alterar status e data mínima no campo de prazo |
| Reconhecimento em vez de memória | Atende | Regra da prioridade visível no detalhe |
| Flexibilidade e eficiência | **Falha** | Não há ordenação alternativa nem atalhos |
| Estética e design minimalista | Atende | Foco em prioridade, gravidade e status |
| Ajuda a reconhecer e corrigir erros | Atende | Mensagens dizem o que houve e como resolver |
| Ajuda e documentação | **Falha** | Não explica o que significa a nota de 0 a 100 fora do detalhe |

### 2. Teste da tarefa

**Tarefa:** "Escolha a vulnerabilidade mais urgente, defina quem vai corrigir e até quando, e inicie a correção."
**Participantes:** 2 pessoas de fora do grupo, cada uma testando sozinha, sem ajuda.

| Participante | Concluiu? | Tempo | Onde hesitou | Comentário |
|---|---|---|---|---|
| P1 | _preencher_ | _preencher_ | _preencher_ | _preencher_ |
| P2 | _preencher_ | _preencher_ | _preencher_ | _preencher_ |

### 3. Dificuldades e ajustes

| # | Dificuldade | Origem | Ajuste |
|---|---|---|---|
| 1 | A nota de prioridade não tem legenda na lista | Heurística | Planejado: legenda curta no cabeçalho da coluna |
| 2 | Não dá para reordenar a lista | Heurística | Planejado: ordenar por prazo e por status |
| 3 | _incluir o que aparecer no teste_ | Teste | _preencher_ |

## Responsáveis

| Parte | Executor(a) | Revisor(a) | Issue | Commit/PR |
|---|---|---|---|---|
| W1 – Lista | _nome_ | _nome_ | _#_ | _link_ |
| W2 – Detalhe e atribuição | _nome_ | _nome_ | _#_ | _link_ |
| W3 e W4 – Confirmação e erros | _nome_ | _nome_ | _#_ | _link_ |
| Avaliação heurística e teste | _nome_ | _nome_ | _#_ | _link_ |
