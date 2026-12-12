# KOBRA NETWORK SCAN — privacidade e limites

## Objetivo

Permitir que uma pessoa informe um @ do Instagram e sorteie um contato a partir de uma lista de seguindo que ela forneça e esteja autorizada a utilizar.

## Fluxo atual

1. A pessoa informa o identificador do perfil.
2. Seleciona following.json, following.html, CSV ou TXT da própria exportação ou de dados cujo uso esteja autorizado.
3. Confirma que tem autorização para utilizar a lista.
4. O navegador lê o arquivo localmente e extrai os nomes de usuário da lista de seguindo.
5. O navegador seleciona um perfil aleatório e oferece um link para abrir o perfil no Instagram.
6. A pessoa pode sortear novamente ou limpar os dados.

Sem uma lista válida, nenhum contato é inventado ou exibido como resultado.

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
- Manter resultados vinculados somente a dados efetivamente fornecidos e verificados.
