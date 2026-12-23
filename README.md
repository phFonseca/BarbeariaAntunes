# Barbearia Antunes — site institucional

Site institucional responsivo em HTML semântico, CSS e JavaScript puro. Sem dependências de execução e sem sistema de agendamento.

## Estrutura

- index.html: conteúdo, metadados SEO/social, dados estruturados e seções institucionais.
- css/style.css: identidade visual editorial e componentes.
- css/responsive.css: menu móvel e ajustes para telas menores.
- js/main.js: menu acessível e ano automático no rodapé.

## Informações comerciais

Endereço: Rua dos Salesianos, 637, Planalto, Belo Horizonte - MG, CEP 31730-730, Brasil.
Telefone e WhatsApp: +55 31 97573-2403.
E-mail: barbeariaantuness@gmail.com.
Instagram: @barbearia_antuness (https://www.instagram.com/barbearia_antuness/).
Atendimento: terça-feira a sábado, das 09h às 20h.

O site mantém o monograma tipográfico BA. As imagens em `assets/services/` são conceituais, licenciadas pelo Pexels e não representam clientes, trabalhos nem o estabelecimento Barbearia Antunes. As fontes e autoria estão listadas abaixo.

### Pendências para próxima atualização

- Receber e integrar o logotipo oficial, quando existir.
- Receber e integrar fotografias reais da Barbearia Antunes. Não usar as imagens conceituais como registro da casa ou de seus trabalhos.

### Créditos das imagens conceituais

- `corte.jpg` — [Antoni Shkraba / Pexels](https://www.pexels.com/photo/barber-cutting-hair-4625627/)
- `corte-barba.jpg` — [Pavel Danilyuk / Pexels](https://www.pexels.com/photo/close-up-shot-of-a-bearded-man-getting-a-haircut-7518733/)
- `barba.jpg` — [Pavel Danilyuk / Pexels](https://www.pexels.com/photo/a-barber-cutting-a-client-s-beard-7518732/)
- `sobrancelha.jpg` — [cottonbro studio / Pexels](https://www.pexels.com/photo/man-plucking-eyebrows-with-tweezers-5891063/)
- `pigmentacao.jpg` — [cottonbro studio / Pexels](https://www.pexels.com/photo/person-holding-white-and-brown-pack-3993146/)
- `tratamento.jpg` — [Pavel Danilyuk / Pexels](https://www.pexels.com/photo/a-barber-using-blow-dry-to-his-customer-7518752/)
- `platinado.jpg` — [Curtis Loy / Pexels](https://www.pexels.com/photo/a-dark-picture-of-a-young-man-with-dyed-platinum-hair-17938031/)
- `reflexo.jpg` — [Teddy Yang / Pexels](https://www.pexels.com/photo/young-man-with-dyed-platinum-hair-in-a-beige-t-shirt-15952334/)

As imagens foram baixadas em dimensões reduzidas do CDN do Pexels para uso local. Consulte a [licença Pexels](https://www.pexels.com/license/) para os termos de reutilização.

## SEO e Google Search Console

- `robots.txt` permite rastreamento e aponta para `sitemap.xml`.
- `sitemap.xml` lista somente a URL pública canônica `https://phfonseca.github.io/BarbeariaAntunes/`.
- Os metadados sociais usam uma arte tipográfica própria; ela não apresenta fotos de clientes ou do estabelecimento.
- Para preparar o Search Console, adicione a propriedade de prefixo de URL `https://phfonseca.github.io/BarbeariaAntunes/`, conclua um método de verificação oferecido pelo Google, envie `https://phfonseca.github.io/BarbeariaAntunes/sitemap.xml` no relatório **Sitemaps** e use **Inspeção de URL** para solicitar o rastreamento da página inicial. Este projeto não tem confirmação de verificação no Search Console.
- Como este é um site GitHub Pages de projeto, o arquivo publicado em `/BarbeariaAntunes/robots.txt` não substitui o `robots.txt` no caminho raiz do host (`https://phfonseca.github.io/robots.txt`). Para controlar regras na raiz do domínio, será necessário publicar esse arquivo no site de usuário `phFonseca.github.io` ou usar um domínio próprio com controle de hospedagem compatível.
- Sitemap e solicitação de rastreamento não garantem indexação ou posição. O resultado depende de rastreamento, relevância, concorrência e outros fatores externos.

## Executar localmente

Abra index.html em um navegador moderno ou use um servidor estático. As fontes e o mapa incorporado são carregados de serviços externos e precisam de conexão.

## Publicação

O workflow em .github/workflows/pages.yml publica o conteúdo estático no GitHub Pages usando GitHub Actions.
