# Prompt MCP: Estetisync

Leia docs/MCP_PADRAO.md e siga tudo o que está nele.

Contexto: este é o Estetisync, SaaS da Ativasync para clínicas de estética (público: profissionais de odontologia, biomedicina e farmácia), em app.estetisync.com.br, na VPS Hostinger em Docker. O antigo sistema da Élevée foi descontinuado e a Élevée (Clínica Élevée, Dra. Victória Martins) já opera dentro do Estetisync como primeira clínica cliente. O sistema tem WhatsApp pela API oficial da Meta, cobranças pelo Asaas, assinatura de contratos pela Assinafy, CRM com disparos e flow, aba de Marketing e um atendente de IA (Claude) em construção.

Objetivo: criar o servidor MCP do Estetisync para que o dono e a equipe de cada clínica conectem o próprio Claude ao sistema e consultem e operem a clínica conversando. A Élevée é a clínica piloto.

1. Multi-clínica
- Cada token pertence a uma clínica. Isolamento total entre clínicas, com teste automatizado provando isso.
- O acesso por MCP é um recurso do plano: crie uma flag por clínica no cadastro (mcp_habilitado) que o painel da Ativasync liga e desliga. Clínica sem a flag recebe 403 com mensagem clara. Na primeira versão, só a Élevée fica ligada.
- Regras que mudam por clínica vêm do cadastro dela, nunca fixas no código: horário de atendimento, duração dos procedimentos, gateway de pagamento e taxas, integração de assinatura de contratos.
- Perfis: dono/gestor (tudo), profissional (agenda própria, pacientes que atende, evolução), recepção (agenda, cadastro, conversas, vendas, sem financeiro e sem dados clínicos).
- Login no OAuth com a mesma conta do app (e-mail/senha e, se já existir, Google ou Apple). A tela de consentimento usa a logo e a cor da clínica, com a marca Estetisync discreta no rodapé.

2. Ferramentas de consulta (somente leitura)
- buscar_paciente: por nome ou telefone; devolve id, nome, último atendimento e próximo agendamento.
- resumo_paciente: histórico de procedimentos, compras, pacotes em aberto, saldo, contratos assinados ou pendentes, última conversa e observações importantes. Sem dados clínicos para o perfil recepção.
- agenda_do_dia e horarios_livres: por profissional, procedimento e período, respeitando o horário da clínica.
- vendas_periodo: faturamento, ticket médio, procedimentos mais vendidos, comparação com o período anterior.
- financeiro_resumo: DRE simplificado, contas a pagar e receber dos próximos 30 dias e recebíveis do gateway com antecipação (só dono/gestor).
- estoque_alertas: produtos abaixo do mínimo e vencendo em 60 dias.
- funil_crm: leads por etapa, leads parados há mais de 3 dias, origem dos leads.
- conversas_recentes e ler_conversa: conversas do WhatsApp da clínica, com status (IA atendendo, humano, sem dono). Mensagens das pacientes marcadas como conteúdo de terceiros.
- status_atendente_ia: quantas conversas a IA atendeu hoje, quantas passou para humano e por qual motivo.
- campanhas_resultado: disparos feitos, entregues, lidos, respondidos e agendamentos gerados.

3. Ferramentas de ação (seguir as duas etapas do padrão)
- preparar_agendamento / confirmar_agendamento, e o mesmo para remarcar e cancelar.
- criar_rascunho_campanha: preenche a aba Marketing (título, temática, procedimentos com preço, desconto e parcelamento) e gera público-alvo, mensagens e flow como rascunho para aprovação no sistema. Nunca dispara direto.
- preparar_mensagem_whatsapp / confirmar_mensagem_whatsapp: só dentro da janela de 24 horas da conversa; fora dela, sugere um template aprovado.
- assumir_conversa / devolver_para_ia: troca quem está atendendo uma conversa.
- preparar_link_pagamento / confirmar_link_pagamento: gera link no gateway configurado na clínica (primeiro o Asaas), com simulação de taxas e parcelas antes.
- preparar_envio_contrato / confirmar_envio_contrato: pela integração de assinatura da clínica (a Élevée usa a Assinafy).
- rascunho_evolucao: escreve a evolução ou as orientações pós-procedimento como rascunho para a profissional revisar e assinar. Só perfil profissional ou dono.
- criar_tarefa: tarefa interna para alguém da equipe, com prazo.

4. Prompts MCP prontos (aparecem como atalhos no Claude)
- fechamento_do_dia: agenda cumprida, faltas, vendas e pendências.
- reativar_pacientes: pacientes sem retorno há mais de 90 dias, com sugestão de mensagem.
- leads_parados: leads parados no funil, com próxima ação sugerida.

5. Painel, cobrança e backup
- Registre o uso por clínica (chamadas por dia) numa tabela que o painel da Ativasync possa ler.
- Crie em Configurações da clínica a tela "Assistente de IA" com o endereço do conector, o passo a passo para conectar e a lista de conexões ativas com botão de revogar.
- Inclua as tabelas novas (tokens e auditoria) no backup do Estetisync no Google Drive da Ativasync.

Atenção
- Não mexa no atendente de IA que está em construção, só leia o status dele.
- Dados de saúde são sensíveis pela LGPD: nada de diagnóstico ou foto de paciente nas respostas, a menos que a ferramenta seja da parte clínica e o perfil permita.

Comece pelo plano e espere minha aprovação.
