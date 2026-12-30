# LH bet — pacote atualizado

O pacote usa os bundles mais recentes do ZIP enviado, mantém os jogos e a estrutura visual do front-end, aplica a identidade LH bet em laranja e inclui o backend Pix do primeiro pacote.

## Servidor e rotas

Ao iniciar o backend com `cd backend && npm start`, o Express serve o front-end na raiz e devolve `index.html` para rotas internas sem extensão, incluindo `/launch`. Arquivos estáticos ausentes continuam retornando 404 e caminhos `/api` desconhecidos retornam JSON 404.

## Imagens e identidade

O ZIP mais recente continha 39 entradas, mas somente uma imagem local: `upload-us.f-1-g-h.com/.../Lo.png`, a antiga mascote/logo 9BM. Não havia capas dos jogos no arquivo. Para corrigir as imagens ausentes, recuperei da origem `https://9bm52.com` os arquivos estáticos atualmente disponíveis e incluí ícone, wordmark e imagem social locais da LH bet. As referências hashadas atuais do bundle (`-r2-`) foram todas recuperadas; também foram incluídos os três fundos/ícones CSS usados em outras telas. A marca antiga é substituída nos metadados, no ícone PWA e nos elementos de logo/texto renderizados dinamicamente.

No inventário de 2.379 caminhos estáticos do bundle, 1.304 foram baixados e 1.075 responderam HTTP 404 na origem. Essas ausências concentram-se em variantes antigas de tema e telas não usadas em todas as versões. Os recursos hashados atuais necessários pelo bundle estão presentes. O pacote foi verificado quanto a referências locais quebradas em tags HTML e `url()` do CSS principal.

## API e jogos

Os jogos continuam usando os bundles originais da versão enviada e dependem da API externa configurada no HTML (`api2.0-j-x-h.com`), incluindo CORS, domínio autorizado, disponibilidade e respostas dessa API. Não alterei nem reproduzi os servidores dos jogos. Não foi possível validar login, catálogo ou jogos ponta a ponta sem uma implantação autorizada da API.

## Pix e produção

O backend Pix preservado do primeiro pacote é demonstrativo. Ele usa armazenamento JSON e não autentica a identidade da conta ao creditar saldo. Antes de qualquer depósito real, implemente armazenamento transacional, autenticação/autorização de sessão, proteção contra concorrência, validação de webhook e revisão legal/comercial. Configure `MP_ACCESS_TOKEN`, `PUBLIC_URL` e `MP_WEBHOOK_SECRET` conforme `backend/README.md`.

Depois de publicar em domínio próprio, atualize `og:url` e confirme a URL oficial da API autorizada para essa implantação.
