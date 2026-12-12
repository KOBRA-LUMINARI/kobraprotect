# KOBRA PROTECT

Protótipo web responsivo para a experiência de privacidade KOBRA PROTECT.

## O que está nesta versão

- Landing page premium com identidade escura e verde esmeralda.
- Painel demonstrativo de privacidade.
- Cartão de evento com foto e ação **Ver detalhes**.
- Modal com data, hora, conta associada à sessão e dados técnicos de dispositivo em cenário fictício.
- Controles interativos de demonstração para camadas de proteção.
- Seções de transparência técnica sobre detecção de captura, bloqueio de rastreadores e anúncios.

## Importante

Esta versão é um protótipo front-end. Os números, a pessoa, o evento e os metadados exibidos são fictícios. Os botões de proteção apenas demonstram a interface e não ativam bloqueio real no dispositivo.

Uma implementação real exigirá:
- Aplicativo Android nativo para usar os recursos de detecção/bloqueio de captura disponíveis no sistema.
- Aplicativo iOS para receber os avisos de captura permitidos pelo sistema, sem prometer prevenção universal.
- Extensão de navegador e/ou filtro DNS/VPN local para bloqueio de anúncios e rastreadores.
- API autenticada, banco de dados, criptografia, retenção mínima e trilha de auditoria para eventos reais.

Uma conta ou dispositivo associado identifica a sessão autenticada que estava visualizando o conteúdo; não prova quem fisicamente segurava o aparelho ou quem acionou a captura.

## Deploy na Vercel

Importe este repositório na Vercel. O projeto é estático e usa `index.html` como ponto de entrada. Não precisa de build command nem de variáveis de ambiente nesta etapa.


## KOBRA NETWORK SCAN

O Network Scan permite informar o @ da conta e importar o ZIP de exportação do Instagram sem descompactar, ou selecionar diretamente following.json / following.html.

- O usuário deve exportar somente “Seguidores e seguindo”, preferencialmente em JSON e com período “Todo o período”.
- O ZIP é lido no navegador; somente arquivos following*.json ou following*.html são extraídos.
- O KOBRA não envia, armazena ou compartilha a lista importada.
- O sorteio seleciona um perfil que consta na lista fornecida.
- Sem uma lista válida, nenhum contato é inventado ou apresentado como resultado.
- Não há scraping de perfis, acesso a contas privadas, coleta de senhas ou contorno das permissões da plataforma.
- Limites: ZIP de até 100 MB e lista interna de até 25 MB; métodos ZIP Store e Deflate.

A API documentada do Instagram/Meta não oferece uma lista geral de contas seguidas por qualquer perfil. Por isso, esta versão usa uma exportação voluntária, em vez de simular acesso ao vivo.

### Como exportar

Instagram → Perfil → Menu → Central de Contas / Meta Account → Suas informações e permissões → Exportar suas informações → Criar exportação → Exportar para o dispositivo → selecionar apenas “Seguidores e seguindo” → período “Todo o período” → JSON. Depois, envie o ZIP baixado sem descompactar.

## Privacidade do Network Scan

O arquivo importado permanece em memória no navegador durante a sessão. O botão **Limpar dados** descarta a lista, limpa o seletor de arquivo e remove o resultado da interface. Não há persistência em localStorage, chamadas de rede ou upload do arquivo nesta funcionalidade.
