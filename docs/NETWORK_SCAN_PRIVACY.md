# KOBRA NETWORK SCAN — privacidade e limites

## Objetivo

Permitir que uma pessoa informe seu @ do Instagram e veja uma experiência personalizada de análise da própria rede, com seleção aleatória de um perfil seguido quando a própria pessoa fornece sua exportação de dados.

## Fluxo atual

1. A pessoa informa um identificador de perfil.
2. Pode escolher following.json, following.html, CSV ou TXT extraído/preparado a partir de seus próprios dados.
3. Confirma que é titular dos dados ou tem autorização para usá-los.
4. O navegador lê o arquivo localmente e extrai os nomes de usuário.
5. O navegador seleciona um perfil aleatório e oferece um link para abrir o perfil no Instagram.
6. A pessoa pode sortear novamente ou limpar os dados.

Sem arquivo importado, o site apresenta uma amostra fictícia. A interface não afirma que a amostra pertence à rede do @ informado.

## Privacidade e segurança

- O arquivo não é enviado ao servidor.
- Não há gravação em banco, cookies de análise, localStorage ou sessionStorage para a lista.
- O conteúdo fica apenas na memória da página durante a sessão.
- O botão de limpeza descarta a lista em memória e redefine a interface.
- O limite de arquivo é 5 MB.
- O usuário deve usar somente sua própria exportação ou dados para os quais tenha autorização.

## Limites da plataforma

A API documentada do Instagram/Meta pode disponibilizar campos públicos e contagens de perfil, mas não uma lista geral de perfis seguidos por qualquer usuário. Não implementamos scraping, coleta de credenciais, acesso a perfis privados ou contorno de permissões.

## Próximas etapas antes de produção

- Adicionar testes unitários para os formatos reais de exportação recebidos em amostras anonimizadas.
- Revisar a extração para variações de idioma/estrutura do pacote de dados do Instagram.
- Adicionar política de privacidade, termos e canal de exclusão de dados.
- Se houver OAuth no futuro, solicitar apenas escopos aprovados e documentar claramente o que a API realmente retorna.
- Manter o modo de demonstração claramente identificado e nunca atribuir um evento de captura a uma pessoa sem evidência técnica verificável.
