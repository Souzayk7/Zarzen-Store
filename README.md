# Zarzen Store

Site institucional e catálogo demonstrativo da Zarzen.

## Tecnologias
- HTML, CSS e JavaScript (sem dependências de build)
- Preparado para hospedagem estática gratuita no Cloudflare Pages

## Desenvolvimento local
Abra `index.html` em um navegador ou sirva a pasta com um servidor HTTP estático.

## Publicação no Cloudflare Pages
- Framework preset: **None**
- Build command: deixar vazio
- Build output directory: `/`

## Segurança e funcionalidades
A versão inicial usa catálogo e carrinho demonstrativos. Os formulários de autenticação e botões Google/Apple são apenas a interface; **não coletam nem armazenam credenciais** até a integração com um provedor de autenticação.
A próxima etapa deve configurar autenticação real, autorização administrativa no servidor e políticas de acesso ao banco. Nunca colocar chaves secretas ou credenciais administrativas no código público.

Os produtos e preços atuais são exemplos, não ofertas reais.