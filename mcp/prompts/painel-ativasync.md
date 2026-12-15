# Prompt MCP: Painel Ativasync

Leia docs/MCP_PADRAO.md e siga tudo o que está nele.

Contexto: este é o painel interno da Ativasync (repositório brenomartiins/ativasync-painel), em painel.ativasync.com.br, na VPS Hostinger em Docker. Ele controla os SaaS da empresa: clientes, produtos (Estetisync e, depois, a Geladeira Autônoma), criação e bloqueio de usuários do Estetisync, cobranças (boleto, recorrência e link de cartão parcelado), financeiro da empresa e métricas do servidor.

Objetivo: criar o servidor MCP do painel para que eu opere a Ativasync conversando com o Claude.

1. Mapeie o que o painel já tem pronto e adapte as ferramentas abaixo ao que for real. O que ainda não existir fica fora por enquanto.

2. Acesso
- Um único perfil: admin. Lista fechada de e-mails autorizados no .env (hoje só o meu).
- Login no OAuth com segundo fator (TOTP por app autenticador). Se o painel ainda não tiver 2FA, inclua no plano.
- Access token de 30 minutos.

3. Ferramentas de consulta
- resumo_negocio: clientes ativos por produto, MRR, novos e cancelados no mês, inadimplência.
- buscar_cliente e detalhe_cliente: plano, produto, valor, status do pagamento, data de renovação, uso do sistema e uso do MCP (chamadas por dia).
- cobrancas_em_aberto: vencidas e a vencer em 7 dias.
- financeiro_empresa: entradas, saídas e resultado do mês.
- saude_servidor: CPU, memória, disco, containers rodando ou parados, último backup de cada sistema e certificados HTTPS perto de vencer. Somente leitura: sem reiniciar nada pelo MCP.

4. Ferramentas de ação (duas etapas do padrão)
- preparar_cliente / confirmar_cliente: cadastra uma clínica ou academia e cria o primeiro usuário no produto.
- preparar_cobranca / confirmar_cobranca: boleto, recorrência ou link de cartão parcelado, mostrando valor, vencimento e taxa na prévia.
- preparar_bloqueio / confirmar_bloqueio e o mesmo para desbloqueio: suspende ou reativa o acesso de um cliente. A prévia mostra quantos usuários serão afetados e se há cobrança em aberto.
- preparar_recurso_mcp / confirmar_recurso_mcp: liga ou desliga a flag mcp_habilitado de uma clínica do Estetisync.

5. Segurança específica
- A comunicação do painel com os produtos usa uma chave de serviço própria por produto, guardada no .env, nunca exposta ao Claude.
- O painel lê dos produtos só totais e status. Nenhum dado de paciente ou de aluno passa pelo painel nem pelo MCP dele.
- Toda ação confirmada gera um registro no log de auditoria e um aviso por e-mail para mim.

Comece pelo plano e espere minha aprovação.
