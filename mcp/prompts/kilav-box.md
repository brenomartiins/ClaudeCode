# Prompt MCP: Kilav Box

Leia docs/MCP_PADRAO.md e siga tudo o que está nele.

Contexto: este é o Kilav Box (App Locker Kilav), sistema dos armários autônomos da franquia Kilav Express em condomínios. Cada armário tem 8 portas iguais, com um cesto (máquina de 10 kg) por porta e travas Tuya. Serviço único de lavagem + secagem por R$ 40, pago na maquininha Stone (débito, crédito ou Pix) com cadastro por CPF, ou por plano mensal no Asaas (5 cestos R$ 160, 10 cestos R$ 300, sem acumular). Avisos ao cliente pelo WhatsApp (API da Meta) com código de 4 dígitos. O motoboy faz duas rondas por dia, por volta de 10h e 18h. A unidade Sideral é a modelo. Roda em Docker na VPS Hostinger. O sistema é confidencial: nada dele sai do servidor além do necessário.

Objetivo: criar o servidor MCP do Kilav Box para que a franqueadora, os franqueados e os operadores acompanhem e organizem a operação conversando com o Claude.

1. Antes do plano, mapeie o que já existe no repositório (tabelas, status dos pedidos, perfis, integrações prontas) e adapte as ferramentas abaixo ao que for real. O que ainda não existir no sistema fica fora do MCP por enquanto.

2. Isolamento e perfis
- O tenant é o franqueado: cada um só vê os próprios armários, clientes, motoboys e números. A franqueadora vê todos, mas só em leitura e com totais por unidade.
- operador: operação da loja dele (pedidos, status, tarefas do motoboy, clientes).
- franqueado: tudo da unidade dele, incluindo números.
- franqueadora: leitura de todas as unidades e comparação entre elas.
- motoboy: sem acesso ao MCP.

3. Ferramentas de consulta
- status_armarios: por condomínio, portas livres, ocupadas com roupa suja, com roupa limpa aguardando retirada, e travas online ou offline.
- pedidos_em_aberto: por etapa (coletar, lavando, secando, entregar, aguardando retirada), com tempo parado em cada etapa e alerta do que passou do prazo.
- plano_da_ronda: o que o motoboy precisa coletar e entregar na próxima ronda (10h ou 18h), agrupado por condomínio.
- buscar_cliente e historico_cliente: pedidos, plano ativo, cestos usados no mês (CPF e telefone mascarados).
- resultado_periodo: pedidos, faturamento por forma de pagamento, assinantes ativos, cancelamentos e ocupação média por armário.
- comparativo_unidades: só franqueadora.

4. Ferramentas de ação (duas etapas do padrão, só operador e franqueado)
- preparar_tarefas_ronda / confirmar_tarefas_ronda: cria as tarefas do motoboy a partir do plano da ronda.
- preparar_mudanca_status / confirmar_mudanca_status: avança um pedido de etapa, com as mesmas regras e avisos de WhatsApp que a tela usa.
- preparar_mensagem_cliente / confirmar_mensagem_cliente: só dentro da janela de 24 horas ou com template aprovado.
- Abrir porta: NÃO crie essa ferramenta agora. Deixe documentado em docs/README_MCP.md como seria (perfil operador, duas etapas, motivo obrigatório, log com foto ou vídeo se houver câmera) para uma versão futura.

5. Fica de fora nesta versão: o módulo financeiro (está em construção), a liberação automática das máquinas e a placa ESP32. Desenhe o código para que entrem depois como novas ferramentas sem refazer nada.

6. Backup: o Kilav Box ainda não tem backup configurado. Inclua no plano um backup diário do banco, com as tabelas novas do MCP.

Comece pelo plano e espere minha aprovação.
