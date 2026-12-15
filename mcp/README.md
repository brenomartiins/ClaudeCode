# Servidores MCP dos projetos

Cada sistema ganha um servidor MCP próprio, que depois vira um conector no Claude. Esta pasta guarda o padrão comum e um prompt por sistema. Cada projeto lê só o dele.

## Arquivos

| Arquivo | Para quê |
| --- | --- |
| `MCP_PADRAO.md` | Regras comuns a todos: OAuth, isolamento por estabelecimento, ações em duas etapas, auditoria, LGPD, deploy na VPS |
| `prompts/estetisync.md` | Estetisync, com a Élevée como clínica piloto |
| `prompts/painel-ativasync.md` | Painel interno da Ativasync |
| `prompts/four-burn.md` | Four Burn (four-burn-control) |
| `prompts/kilav-box.md` | Kilav Box (App Locker Kilav) |
| `prompts/geladeira-autonoma.md` | Geladeira Autônoma e assistente Bru |

## Ordem sugerida

| Ordem | Sistema | Repositório | Por quê |
| --- | --- | --- | --- |
| 1 | Estetisync | brenomartiins/estetisync | Já atende pacientes da Élevée, é onde a IA gera retorno primeiro |
| 2 | Painel Ativasync | brenomartiins/ativasync-painel | Opera clientes e cobranças e liga o MCP por clínica |
| 3 | Four Burn | four-burn-control | Já no ar, risco baixo, bom para treinar |
| 4 | Kilav Box | repositório do Kilav Box | Entra quando os armários estiverem operando |
| 5 | Geladeira Autônoma (Bru) | a definir | Entra quando o sistema da geladeira existir |

## Como usar em cada projeto

1. Abra o Claude Code na pasta do projeto e ative o modo de planejamento.
2. Cole o pedido abaixo, trocando `<arquivo>` pelo prompt do sistema (ex.: `kilav-box.md`):

```text
Leia mcp/MCP_PADRAO.md e mcp/prompts/<arquivo> do repositório brenomartiins/ClaudeCode (use a cópia local ou o gh). Copie o MCP_PADRAO.md para docs/MCP_PADRAO.md deste projeto e siga o prompt. Use só esse prompt, ignore os dos outros sistemas.
```

3. Revise o plano que ele devolver e só então libere a implementação.
4. Teste com o MCP Inspector antes de publicar.
5. Publique na VPS sem reiniciar os outros sistemas.
6. No Claude, abra Configurações → Conectores → Adicionar conector personalizado, cole o endereço `https://…/mcp` e faça o login.

## Checklist antes de liberar cada MCP

Nenhum MCP vai para a equipe ou para cliente sem passar por estes itens.

- [ ] Plano revisado e aprovado antes de qualquer código
- [ ] Testes automatizados passando, incluindo o de isolamento entre estabelecimentos
- [ ] MCP Inspector: login OAuth funciona e cada ferramenta responde
- [ ] Usuário de um perfil restrito não vê as ferramentas que não pode usar
- [ ] Toda ação pede prévia e confirmação, e uma prévia vencida é recusada
- [ ] Os outros containers da VPS continuaram no ar durante o deploy
- [ ] Backup inclui as tabelas novas (tokens e auditoria)
- [ ] Conectado no Claude (Configurações → Conectores → Adicionar conector personalizado) e testado com 5 pedidos reais em português
- [ ] Conexão revogada pela tela do sistema e conferido que o Claude perde o acesso
- [ ] docs/README_MCP.md criado

No Estetisync e na Geladeira, ligue o MCP primeiro só para o cliente da casa (Élevée e Four Fit) e espere 2 semanas de uso antes de oferecer para outras clínicas ou academias.
