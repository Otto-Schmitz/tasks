# AI Integration

Tasks foi projetado para integração nativa com IA.

## Conceito

Toda task pode ser:
- Human‑only
- AI‑assisted
- AI‑executed

## Fluxo

1) Task criada com aiEligible=true
2) Evento publicado
3) Agent consome evento
4) Agent executa ação
5) Resultado volta como comment/update

## Exemplos de ações

- generate_code
- write_tests
- refactor
- create_pr
- document_feature
