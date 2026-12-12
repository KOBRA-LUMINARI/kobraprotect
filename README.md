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
