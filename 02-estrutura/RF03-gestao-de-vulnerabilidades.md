# RF03 — Gestão de Vulnerabilidades

## 1. Objetivo

Definir como o usuário poderá cadastrar, consultar e atualizar vulnerabilidades no sistema Sentinela, mantendo as informações organizadas e acessíveis.

## 2. Fluxo do processo

O fluxo representa as etapas realizadas pelo usuário durante a gestão de uma vulnerabilidade.

```text
[ Acessar Vulnerabilidades ]
             |
             v
[ Consultar lista ou adicionar registro ]
             |
             v
       [ Nova entrada? ]
          /       \
        Sim       Não
         |         |
         v         |
[ Cadastrar       |
  vulnerabilidade ]|
         |         |
         v         |
[ Validar dados ]  |
         |         |
         v         |
[ Registrar dados ]|
         |         |
         +----+----+
              |
              v
[ Exibir lista de vulnerabilidades ]
              |
              v
[ Selecionar registro ]
              |
              v
[ Consultar detalhes ]
              |
              v
[ Atualizar informações, se necessário ]
