# Relatório de Teste: Protótipo Sentinela

**Tarefa avaliada:** priorizar uma vulnerabilidade e registrar seu encaminhamento
**Arquivo testado:** `sentinela-prototipo-atualizado_1.html`
**Data do teste:** 30/11/2026
**Grupo:** Vinicius David da Silva, Rodrigo Silva Duarte Remedi, Antonio Souza de Almeida, Gabriel Demétrio Machado
**Trabalho:** ADS, A3 de IHC/UX

---

## 1. O que é o Sentinela

O Sentinela é um sistema web para **gerenciar e priorizar vulnerabilidades** (falhas de segurança). Ele calcula uma nota de prioridade para cada vulnerabilidade, mostra a lista da mais urgente para a menos urgente e permite registrar um plano de correção (responsável, prazo e ações).

O protótipo tem as telas Login, Dashboard, Vulnerabilidades, Planos de correção, Usuários e Relatórios. Os dados são fictícios.

---

## 2. Objetivo do teste

Avaliar a tarefa de **priorizar uma vulnerabilidade e registrar seu encaminhamento**, anotando as dificuldades e os ajustes necessários.

---

## 3. Como testamos

1. Abrimos o arquivo no navegador e entramos com `admin` / `admin123`.
2. Na tela **Vulnerabilidades**, escolhemos a primeira da lista (a de maior prioridade).
3. Na tela **Planos de correção**, criamos um plano para ela (título, responsável, prazo e ações).
4. Voltamos na vulnerabilidade e conferimos se os dados do plano apareceram.
5. Mudamos o status para **Corrigida**.

---

## 4. O que funcionou bem

- A lista já vem ordenada por prioridade.
- O plano de correção tem responsável, prazo e ações.
- Os dados continuam salvos depois de recarregar a página.

---

## 5. Dificuldades encontradas

1. **O sistema não confere se a vulnerabilidade foi mesmo corrigida.** Qualquer pessoa escolhe "Corrigida" em um menu e pronto. Na versão anterior havia uma pergunta de confirmação, e agora ela não existe mais.
2. **Plano e vulnerabilidade ficam separados.** Nos dados de exemplo, uma vulnerabilidade está "Em correção", mas a tela de Planos mostra "Nenhum plano cadastrado".
3. **A prioridade aparece só como número.** Não dá para saber por que uma vulnerabilidade tem aquela nota (a explicação da versão anterior foi removida).
4. **Não existe histórico nem aviso ao responsável.** Não fica registrado quem mudou o status.
5. **A classificação tem falhas.** Nenhuma vulnerabilidade fica como "Alta", e duas empatam em 100.
6. **Dois problemas visuais:** o botão "Sair" aparece sem texto visível no topo da tela (texto branco em fundo branco), e o status "Em correção" aparece como uma barrinha sem texto legível na lista (veja o print `08`).

---

## 6. Ajustes propostos

1. **Validação automática:** em vez de marcar "Corrigida" direto, o usuário clica em "Solicitar validação". O sistema reavalia e muda o status para **Corrigida** (se a falha sumiu) ou **Reaberta** (se ela continua).
2. **Juntar plano e vulnerabilidade**, para os dados não ficarem em dois lugares.
3. **Mostrar os fatores da prioridade** na tela da vulnerabilidade (gravidade, exposição, exploração ativa e criticidade do ativo).
4. **Criar um histórico simples** com quem mudou o status e quando.

---

## 7. Resultado do teste

| Pergunta | Resultado |
|---|---|
| Conseguimos priorizar a vulnerabilidade? | Parcialmente: a nota existe, mas não é explicada |
| Conseguimos registrar o encaminhamento? | Sim, pelo plano de correção |
| O sistema verifica se foi corrigida? | Não |

## 8. Evidências (prints)

Os prints estão na pasta `evidencias/`:

| Print | O que mostra |
|---|---|
| `01-login.png` | Tela de login |
| `02-dashboard.png` | Dashboard com os cartões de risco |
| `03-vulnerabilidades-ordenadas.png` | Lista ordenada por prioridade (só número, sem explicação) |
| `04-planos-vazio.png` | Tela de Planos de correção mostrando "Nenhum plano cadastrado" |
| `05-novo-plano.png` | Formulário do plano preenchido |
| `06-plano-salvo.png` | Plano salvo na lista |
| `07-status-corrigida-sem-confirmacao.png` | Status "Corrigida" escolhido com progresso em 20% |
| `08-resultado-corrigida-imediata.png` | Resultado: vulnerabilidade vira "Corrigida" na hora, sem confirmação |

---

## 9. Conclusão

O protótipo evoluiu: agora existe plano de correção com responsável e prazo, e os dados ficam salvos. O principal problema que ainda falta resolver é que **o sistema não avalia sozinho se a vulnerabilidade foi resolvida**. Os próximos passos são a validação automática, juntar plano e vulnerabilidade, mostrar por que a prioridade é aquela e criar um histórico.
