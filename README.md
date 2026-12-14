# ULTRON

Assistente pessoal local e em nuvem, com interface web, API e integração com modelos locais e provedores externos.

## Objetivo

Manter o agente e o controle do computador na máquina do usuário, usando a nuvem para os componentes que podem ser hospedados com segurança: interface, autenticação, dados sincronizados e serviços auxiliares.

## Arquitetura planejada

- **Agente local:** execução de ferramentas e automações autorizadas no computador.
- **API:** camada de comunicação entre a interface, o agente e os serviços.
- **Interface web:** painel responsivo para conversar e acompanhar o estado do Ultron.
- **Banco em nuvem:** PostgreSQL/Supabase para dados sincronizados e configurações não secretas.
- **Modelos:** Ollama local e provedores remotos configurados por variáveis de ambiente.

## Segurança

- Nunca versionar chaves de API, tokens, senhas, arquivos `.env`, perfis locais, bancos de dados ou backups.
- Usar variáveis de ambiente e os segredos do ambiente de hospedagem.
- Aplicar autenticação e Row Level Security (RLS) às tabelas expostas.
- Exigir confirmação antes de ações destrutivas ou sensíveis.
- Não conceder ao painel web acesso irrestrito ao computador local.

## Estado

Repositório inicial. A implementação será adicionada após importar o código-fonte local validado e revisar os arquivos para remover segredos e dados pessoais.

## Desenvolvimento

Consulte o `.gitignore` antes de adicionar arquivos. Faça alterações em branches e valide os testes antes de publicar.
