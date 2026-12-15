# Prompt MCP: Four Burn

Leia docs/MCP_PADRAO.md e siga tudo o que está nele.

Contexto: este é o Four Burn (repositório four-burn-control), sistema das aulas do Four Burn na Four Fit Cross, no ar em burn.fourfitcross.com.br. Stack: TypeScript/Node, React 18 + Vite + Tailwind, servidor Express + Socket.IO (o cronômetro roda no servidor), banco SQLite nativo (node:sqlite), integração com a API oficial da Tuya para os refletores RGB, lógica da metodologia em shared/, testes Vitest + Playwright. Roda em Docker na VPS Hostinger, atrás de HTTPS.

Objetivo: criar o servidor MCP do Four Burn para que eu e os coaches consultemos e preparemos as aulas conversando com o Claude.

1. Antes do plano, mapeie o que o sistema já faz (telas, rotas, eventos do Socket.IO, tabelas) e me mostre a lista. As ferramentas abaixo são um ponto de partida: ajuste aos nomes e às funções reais.

2. Perfis
- admin (Breno): tudo.
- coach: consulta tudo e prepara aulas; aciona cronômetro e luzes só da aula que conduz.

3. Ferramentas de consulta
- aulas_do_dia: horários, coach, treino programado e status (agendada, em andamento, encerrada).
- estado_da_aula: em qual bloco está, tempo restante e cor atual das luzes, lendo do servidor.
- buscar_treino e listar_treinos: treinos cadastrados, com blocos, tempos e intensidades.
- historico_aulas: aulas dadas por período, por coach e por treino.
- status_luzes: quais refletores Tuya estão online ou offline.

4. Ferramentas de ação (duas etapas do padrão)
- criar_rascunho_treino: monta um treino seguindo as regras da metodologia em shared/ e salva como rascunho. Se o treino violar alguma regra da metodologia, devolva o erro e não salve.
- preparar_publicar_treino / confirmar_publicar_treino: vincula um treino a uma aula futura.
- preparar_controle_aula / confirmar_controle_aula: iniciar, pausar, retomar ou encerrar o cronômetro. Se a aula estiver em andamento, a prévia avisa isso com destaque. Todo comando passa pela mesma lógica do servidor que as telas usam, para todo mundo conectado por Socket.IO ver a mudança na hora.
- preparar_cor_luzes / confirmar_cor_luzes: muda a cor ou a cena dos refletores fora da aula, para teste.

5. Segurança específica
- Nunca exponha as credenciais da Tuya nem ids de dispositivo completos.
- O MCP não pode travar o cronômetro: chamadas à Tuya e ao banco com timeout, e nenhum cálculo pesado na thread do servidor de aula.
- Teste com Playwright: um comando pelo MCP aparece na tela da aula aberta no navegador.

6. Backup: o Four Burn ainda não tem backup configurado. Inclua no plano um backup diário do SQLite (com as tabelas novas do MCP) e me diga onde sugere guardar.

Comece pelo plano e espere minha aprovação.
