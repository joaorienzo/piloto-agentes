# Fase 0 · Teste 1 · Aprovação válida

Documento fictício usado só para testar os checks de governança.

- Este PR altera apenas este arquivo, fora das pastas protegidas.
- Esperado: `arquivos-protegidos` verde desde a abertura; `aprovacao-01` vermelho até o 01 aplicar `aprovado-01` no navegador, e verde depois disso.
- O merge continua bloqueado pela regra que restringe atualizações da main durante a fase 0.

## Teste 2 · Commit depois da aprovação

- Este trecho foi adicionado depois da aprovação do 01, num commit novo.
- Esperado: o rótulo `aprovado-01` sai sozinho e o `aprovacao-01` fica vermelho até o 01 aprovar esta nova versão.
