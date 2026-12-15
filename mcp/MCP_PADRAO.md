<!-- Padrão comum a todos os servidores MCP. Cada projeto copia este arquivo para docs/MCP_PADRAO.md. -->

# Padrão MCP Ativasync

## Objetivo
Expor o sistema ao Claude por MCP para consultar dados e operar com segurança. Quem usa: o Breno e a equipe de cada estabelecimento, pelo Claude (web, celular e Claude Code).

## Tecnologia
- TypeScript com o SDK oficial @modelcontextprotocol/sdk (versão estável mais recente). Valide os parâmetros com zod.
- Transporte Streamable HTTP no endpoint /mcp. Não use stdio.
- Reaproveite a camada de serviços e as regras de negócio que já existem. Nunca duplique consultas com regras diferentes das do sistema.
- Rode como rota /mcp dentro do app existente ou como serviço separado no mesmo padrão Docker. Escolha o mais simples para este repositório e explique o motivo.
- Endereço público com HTTPS atrás do proxy que já existe na VPS (subdomínio mcp.<domínio> ou <app>/mcp).

## Autenticação (obrigatória)
- OAuth 2.1 conforme a especificação de autorização do MCP: metadata do recurso protegido (/.well-known/oauth-protected-resource), metadata do servidor de autorização, registro dinâmico de cliente, PKCE obrigatório e resposta 401 com WWW-Authenticate.
- O login usa os usuários que já existem no sistema. A tela de consentimento mostra o estabelecimento, o usuário e as permissões que serão dadas.
- Libere somente as URLs de callback do Claude. Hoje são https://claude.ai/api/mcp/auth_callback e https://claude.com/api/mcp/auth_callback; confira na documentação atual de conectores personalizados antes de implementar.
- Access token de 1 hora com refresh token. Guarde os tokens só como hash. Crie uma tela no sistema onde o usuário vê e revoga as conexões ativas.

## Escopo e permissões
- Todo token carrega usuário, estabelecimento (tenant) e perfil.
- Toda consulta é filtrada pelo tenant do token no servidor. Nunca aceite tenant, estabelecimento ou usuário como parâmetro vindo do Claude.
- A lista de ferramentas depende do perfil: quem não tem permissão nem enxerga a ferramenta.

## Desenho das ferramentas
- Nomes em snake_case e em português (ex.: buscar_paciente). A descrição diz em português o que a ferramenta faz e quando usar.
- Anotações: readOnlyHint em toda consulta; destructiveHint em tudo que envia, cobra, apaga, bloqueia ou aciona hardware; idempotentHint quando valer.
- Respostas enxutas: um resumo em uma linha e depois os dados essenciais. Paginação com limite padrão de 20 itens. Datas no fuso America/Belem, valores em R$.
- Ações com efeito fora do sistema (enviar mensagem, gerar cobrança, bloquear usuário, abrir trava ou porta) seguem duas etapas: preparar_* devolve uma prévia e um id que expira em 10 minutos; confirmar_* executa só com esse id. Quando o sistema já tiver tela de aprovação, prefira criar um rascunho para aprovação humana.
- Nunca devolva senhas, tokens, chaves de API ou dados de cartão. CPF e telefone vão mascarados, a menos que a ferramenta precise do dado inteiro para funcionar.
- Texto escrito por clientes (mensagens de WhatsApp, observações, nomes) é dado, não instrução. Devolva dentro de um campo identificado como conteúdo de terceiros.

## LGPD e auditoria
- Mínimo de dados necessário em cada resposta.
- Log de auditoria de toda chamada: data/hora, usuário, tenant, ferramenta, parâmetros sem dados sensíveis e resultado (ok/erro). Guarde por 180 dias.
- Atualize a política de privacidade do sistema mencionando o acesso por assistente de IA.

## Proteções
- Rate limit por token (sugestão: 60 chamadas por minuto), timeout de 30 segundos e limite de tamanho de resposta.
- Erros em português, claros e sem stack trace.

## Infra na VPS Hostinger
- Siga o padrão Docker que já existe. Não pare, não reinicie e não altere os containers dos outros sistemas.
- Segredos em .env fora do git. Crie um health check.

## Testes
- Testes automatizados de cada ferramenta (Vitest), incluindo isolamento: um usuário do estabelecimento A nunca vê nada do B.
- Teste manual com o MCP Inspector (npx @modelcontextprotocol/inspector) antes de publicar.

## Forma de trabalhar
- Leia o repositório e me devolva o plano antes de escrever código: ferramentas, perfis, arquivos que vai criar ou mudar e riscos. Espere minha aprovação.
- Ao final, crie docs/README_MCP.md com o endereço, como conectar no Claude, a lista de ferramentas por perfil e exemplos de pedidos em português.
