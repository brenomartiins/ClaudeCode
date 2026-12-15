# Prompt MCP: Geladeira Autônoma e Bru

Leia docs/MCP_PADRAO.md e siga tudo o que está nele.

Contexto: estamos construindo a Geladeira Autônoma, produto da Ativasync para academias. Fluxo: o cliente digita o CPF ou a matrícula na maquininha smart, a geladeira libera o eletroímã, a câmera identifica o produto retirado, a assistente de voz informa o preço, pergunta débito, crédito ou Pix e manda o valor para a maquininha. O estoque baixa sozinho e, no fim do dia, sai um relatório do que deveria ter na geladeira. Cada estabelecimento tem a própria assistente; a da Four Fit se chama Bru e é o primeiro cliente (Four Fit Cross e Four Fit Academia). O sistema vai rodar em Docker na VPS Hostinger.

Objetivo: incluir o servidor MCP no desenho do sistema desde o início, para que o dono de cada academia consulte e gerencie a geladeira conversando com o Claude.

1. Arquitetura
- Inclua o MCP no plano geral do sistema como uma camada que usa os mesmos serviços das telas. Nenhuma regra de negócio só dentro do MCP.
- Tenant = estabelecimento. Uma academia com mais de uma unidade (ex.: Four Fit Cross e Four Fit Academia) vê cada geladeira separada e o total.
- Perfis: dono (tudo do estabelecimento), repositor (estoque e reposição), Ativasync (suporte técnico, sem dados de clientes).

2. Ferramentas de consulta
- estoque_atual: por geladeira, com produtos abaixo do mínimo.
- vendas_periodo: por produto, por forma de pagamento, ticket médio, horários de pico.
- divergencias_do_dia: o que o estoque diz que deveria ter contra o que a câmera e as vendas registraram, com a lista de retiradas sem pagamento confirmado.
- sugestao_reposicao: o que comprar e quanto, pela média de venda dos últimos 14 dias.
- status_equipamentos: geladeira, câmera, maquininha e eletroímã online ou offline, temperatura se houver sensor.
- clientes_compradores: quem mais compra, com CPF mascarado.

3. Ferramentas de ação (duas etapas do padrão)
- preparar_preco / confirmar_preco: altera o preço de um produto.
- preparar_produto / confirmar_produto: cadastra ou desativa um produto.
- preparar_entrada_estoque / confirmar_entrada_estoque: registra a reposição feita.
- preparar_config_assistente / confirmar_config_assistente: ajusta nome, jeito de falar e mensagens da assistente do estabelecimento (ex.: a Bru).

4. Proibido no MCP
- Abrir o eletroímã, disparar cobrança na maquininha ou estornar. Isso só acontece no fluxo físico da geladeira.
- Devolver imagens ou vídeos da câmera. No máximo o produto identificado e o horário.

5. Entregue junto com o plano geral do sistema a lista de tabelas que o MCP vai precisar, para entrarem no banco desde a primeira versão.

Comece pelo plano e espere minha aprovação.
