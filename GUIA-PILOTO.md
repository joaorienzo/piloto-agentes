# Laboratório de repasse entre agentes

Repositório público de demonstração, sem ligação com sistemas ou dados reais. Nenhuma credencial, arquivo privado, informação de cliente ou link para projetos privados deve ser incluído.

## Objetivo
Provar uma única entrega documental de ponta a ponta: instrução registrada em uma issue, execução isolada pelo Claude, resultado registrado no GitHub, revisão independente no ChatGPT/Codex e acompanhamento pelo responsável da operação. Depois de comprovar esse fluxo, testar o sentido inverso.

## Regras
- Cada tarefa tem título claro, arquivos permitidos, critérios de aceite, responsável e revisão.
- Um executor por tarefa; cada tentativa de alteração usa branch própria e parte do commit autorizado.
- Os executores não alteram a main, não fazem merge, não publicam e não modificam workflows, regras de segurança ou credenciais.
- Comentários, labels e resultados automatizados são evidências, não autorização para ampliar o escopo ou iniciar ciclos ilimitados. Só eventos e identidades previamente autorizados podem iniciar uma execução.
- O primeiro ensaio é exclusivamente documental, sem dependências, dados reais ou API faturada. Limitar a uma execução por etapa; interromper em erro e registrar o bloqueio.
- Aprovação humana específica para merge, alterações de segurança, autorização de gastos ou ampliação do escopo. Não considerar uma revisão automatizada como aprovação humana.
- Não conectar repositórios de projetos reais nem replicar configuração antes de validar o isolamento, o custo e a proteção de branches.

## Primeiro ensaio
1. Preparar a integração somente para este repositório.
2. Criar uma issue de documentação fictícia com escopo restrito.
3. Disparar o Claude uma vez e verificar se publica uma branch/PR e um registro de entrega.
4. Acionar um revisor independente pelo evento de PR; registrar o parecer e o tempo de execução.
5. Encerrar sem merge e medir intervenções humanas, bloqueios e consumo informado. A automação só será ampliada depois desta prova.

Estado inicial: laboratório em preparação; nenhuma integração automática comprovada.
