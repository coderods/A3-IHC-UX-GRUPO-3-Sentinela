# RF04 — Classificação de Riscos

## 1. Objetivo

Definir como o sistema Sentinela classificará as vulnerabilidades cadastradas de acordo com seu nível de criticidade, permitindo identificar o grau de risco associado a cada ocorrência.

## 2. Fluxo do processo

O fluxo representa as etapas necessárias para classificar uma vulnerabilidade.

```text
[ Vulnerabilidade cadastrada ]
              |
              v
[ Consultar informações da vulnerabilidade ]
              |
              v
[ Avaliar características do risco ]
              |
              v
[ Determinar nível de criticidade ]
              |
              v
[ Associar classificação ao registro ]
              |
              v
[ Exibir criticidade na interface ]
