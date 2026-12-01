# 02 – Estrutura

Entregável 2 da A3 (IHC & UX 2026.2): como o **Sentinela** se organiza e por onde a pessoa caminha para cumprir a tarefa principal.

- Personas e requisitos: [`../01-estrategia-escopo`](../01-estrategia-escopo/)
- Wireframes e avaliação: [`../03-esqueleto`](../03-esqueleto/)
- Protótipo navegável: [`../src/sentinela-prototipo.html`](../src/sentinela-prototipo.html)

## Recorte prioritário

Este checkpoint cobre três requisitos funcionais:

| Requisito | O que a pessoa precisa fazer na interface |
|---|---|
| RF03 – Gestão de vulnerabilidades | Consultar a lista de vulnerabilidades e abrir o detalhe de cada uma |
| RF04 – Classificação de riscos | Ver cada vulnerabilidade com sua criticidade, escrita em texto |
| RF07 – Atribuição de responsáveis | Associar responsável e prazo à correção |

A ordenação da lista (RF05) e o estado do tratamento (RF08) aparecem de forma parcial, como apoio a esses três. Login (RF01), usuários (RF02), planos de correção (RF06), dashboard (RF09) e relatórios (RF10) ficam **fora do recorte** deste checkpoint.

**Tarefa principal:** priorizar uma vulnerabilidade e registrar seu encaminhamento (responsável, prazo e início da correção).

## Mapa de navegação

```mermaid
flowchart TD
  A["Entrada no sistema"] --> B["Vulnerabilidades<br/>lista por criticidade"]
  A --> F["Ativos"]
  A --> G["Relatórios"]
  B --> C["Detalhe da vulnerabilidade"]
  C --> D["Atribuir responsável e prazo"]
  C --> E["Alterar status do tratamento"]
  E --> E1["Aberta"]
  E --> E2["Em correção"]
  E --> E3["Corrigida"]
```

Ativos e Relatórios aparecem no menu, mas ficam **fora do recorte** desta etapa.

### Nomes dos menus

| Item | Por que este nome |
|---|---|
| Vulnerabilidades | É o termo que o público técnico já usa |
| Ativos | Sistemas e servidores afetados |
| Relatórios | Resumo para acompanhamento |

## Fluxo prioritário

```mermaid
flowchart TD
  S(["Início"]) --> L["Lista por criticidade"]
  L --> Q{"Há resultados<br/>para os filtros?"}
  Q -- "Não" --> V["Estado vazio:<br/>limpar filtros"] --> L
  Q -- "Sim" --> D["Abre o detalhe"]
  D --> P["Lê 'Por que esta prioridade?'"]
  P --> A["Escolhe responsável e prazo"]
  A --> V2{"Prazo válido?"}
  V2 -- "Não" --> ER["Mensagem de erro no campo"] --> A
  V2 -- "Sim" --> OK1["Atribuição salva + aviso de sucesso"]
  OK1 --> C{"Confirma<br/>'Iniciar correção'?"}
  C -- "Cancelar" --> D
  C -- "Confirmar" --> OK2["Status: Em correção + aviso de sucesso"]
  L -. "falha de rede" .-> NET["Erro de carregamento:<br/>'Tentar novamente'"] --> L
```

### Caminhos alternativos e de erro

| Situação | O que o sistema faz |
|---|---|
| Filtros sem resultado | Explica o motivo e oferece "Limpar filtros" |
| Prazo vazio ou no passado | Mostra a mensagem junto ao campo, mantém o foco nele e não perde o que foi digitado |
| Falha ao carregar a lista | Informa que nada foi alterado e oferece "Tentar novamente" |
| Clique errado em uma ação de status | Diálogo de confirmação com "Cancelar" |
| Vulnerabilidade marcada como corrigida por engano | Botão "Reabrir" no mesmo painel |

## Cenário de uso

> _Substituir pelos nomes e contextos das personas definidas na pasta 01._

**Contexto:** a pessoa abre o Sentinela no início do dia, com várias vulnerabilidades novas.

1. Vê a lista já ordenada, com a mais urgente no topo e a gravidade escrita em texto.
2. Abre a primeira e lê por que ela é prioridade (exposta na internet, exploração ativa conhecida).
3. Atribui à equipe responsável e define o prazo.
4. Inicia a correção e confirma. O status muda para "Em correção" e a lista se atualiza.

## Responsáveis

| Parte | Executor(a) | Revisor(a) | Issue | Commit/PR |
|---|---|---|---|---|
| Mapa de navegação | _nome_ | _nome_ | _#_ | _link_ |
| Fluxo prioritário | _nome_ | _nome_ | _#_ | _link_ |
| Cenário de uso | _nome_ | _nome_ | _#_ | _link_ |
