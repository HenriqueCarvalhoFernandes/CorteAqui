# CorteAqui — Automação Interna de Pós-Produção 

Ferramenta desktop privada de uso interno para edição local e publicação agendada de vídeos curtos no canal oficial do desenvolvedor.

---

## Termos de Serviço

Ao utilizar o aplicativo **CorteAqui**, o utilizador declara estar ciente e concordar integralmente com os **Termos de Serviço do YouTube** disponíveis em:
- https://www.youtube.com/t/terms

Esta aplicação é de uso exclusivo do próprio desenvolvedor e destina-se apenas ao envio de conteúdos autorizados para o seu canal oficial, em conformidade com as Políticas para Programadores da API do YouTube.

---

## Política de Privacidade

Esta aplicação é uma ferramenta privada de uso exclusivamente interno, executada localmente na estação de trabalho do desenvolvedor.

### Uso de Serviços da API do YouTube e Dados
- O **CorteAqui** utiliza os **Serviços da API do YouTube** (*YouTube Data API v3*) exclusivamente para autenticar o canal do próprio desenvolvedor via OAuth 2.0 (escopos `youtube.upload` e `youtube.readonly`), realizar o upload de vídeos e consultar estatísticas básicas do próprio canal.
- O uso das informações recebidas das APIs do Google segue a **Política de Privacidade do Google**, disponível em:
  - http://www.google.com/policies/privacy

### Armazenamento, Exclusão e Revogação de Acesso
- Nenhum dado de terceiros é coletado, armazenado em servidores externos ou compartilhado.
- Os tokens de autenticação OAuth 2.0 são armazenados apenas localmente no dispositivo do proprietário.
- O utilizador pode **revogar o acesso** do aplicativo aos seus dados e excluir permanentemente os tokens autorizados a qualquer momento através da página de configurações de segurança da Conta Google:
  - https://security.google.com/settings/security/permissions
