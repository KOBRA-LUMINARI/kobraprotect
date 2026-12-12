# KOBRA NETWORK SCAN — importação de exportação do Instagram

## Objetivo

Permitir que uma pessoa informe o @ da conta e sorteie um contato a partir de uma lista de seguindo fornecida pela própria conta ou por alguém que tenha autorização para usar a exportação.

## Fluxo

1. A pessoa solicita sua exportação em Instagram → Central de Contas / Meta Account → Suas informações e permissões → Exportar suas informações.
2. Seleciona apenas “Seguidores e seguindo”, escolhe “Todo o período” e formato JSON.
3. Baixa o ZIP para o próprio dispositivo.
4. No KOBRA, informa o @ correspondente à exportação e seleciona o ZIP sem descompactar.
5. O navegador localiza apenas arquivos com nome following.json, following_1.json, following.html etc.
6. O navegador extrai os arquivos correspondentes, lê os nomes de usuário e escolhe um contato aleatório.
7. A pessoa pode abrir o perfil sorteado, sortear novamente ou limpar os dados.

Também é possível selecionar diretamente following.json ou following.html.

## Implementação técnica do ZIP

- Leitura do diretório central ZIP (EOCD e central directory).
- Extração dos arquivos locais sem enviar o ZIP para o servidor.
- Suporte aos métodos Store (0) e Deflate (8) usando DecompressionStream com deflate-raw.
- Limite de ZIP de 100 MB.
- Limite de 25 MB por arquivo following extraído.
- Rejeita ZIP multipartes, arquivos criptografados, entradas ZIP64 e métodos de compactação não suportados.
- Procura exclusivamente arquivos cujo nome base corresponda a following.json, following_1.json, following.html etc., evitando misturar a lista de seguidores com a de seguindo.
- O parser JSON trata tanto arrays no topo do arquivo quanto estruturas que contêm relationships_following.
- Os nomes de usuário são deduplicados e o próprio @ pesquisado é excluído do sorteio.

## Privacidade e segurança

- O ZIP e os arquivos extraídos são processados localmente no navegador.
- Nenhum arquivo ou lista é enviado ao servidor, salvo em banco ou persistido em localStorage/sessionStorage.
- O botão Limpar dados descarta a lista da memória e redefine a interface.
- A pessoa precisa confirmar que é titular dos dados ou tem autorização para utilizar a exportação.
- O KOBRA nunca pede senha do Instagram.
- Sem uma lista válida, nenhum perfil é inventado ou mostrado como se fosse seguido pela conta.

## Limites da plataforma

A API documentada do Instagram/Meta disponibiliza campos de perfil e contagens, mas não uma lista geral de contas seguidas por qualquer perfil. A versão atual depende de uma exportação voluntária da própria conta. Não implementamos scraping, acesso a contas privadas ou contorno de permissões.

## Testes pendentes antes de produção

- Validar a extração contra ZIPs reais anonimizados, gerados em iOS, Android e desktop.
- Confirmar variações de diretório e nomes de arquivos do Instagram.
- Testar ZIPs grandes, malformados, criptografados e com entradas ZIP64.
- Adicionar testes automatizados de parsing e de limpeza da memória.
