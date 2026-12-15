# Site da Clinical Dents

Site institucional estático (HTML + CSS, sem build). Hospedagem gratuita na Cloudflare Pages.

- `index.html`: conteúdo da página. As avaliações do Google ficam na lista `avaliacoes`, no script do fim do arquivo.
- `estilo.css`: visual. A estrutura vem do Squarespace e a identidade do Figma: azul #0F4C81, azul-claro #E3F2FD, Manrope nos títulos e Inter no texto.
- `img/`: logo e fotos. As fotos reais da clínica entram aqui.

Links que o site usa:
- Agendamento: https://clinical-dents-agenda.clinical-dents-agenda.workers.dev
- WhatsApp: https://wa.me/message/XMSF65SVYYFJF1
- Instagram: https://www.instagram.com/clinicaldents0/

Quando o domínio sair, adicionar `<link rel="canonical">`, `og:image` com a URL completa e o `sitemap.xml`.

## Páginas
- `index.html` (início), `servicos.html` (/servicos) e `duvidas.html` (/duvidas). O topo e o rodapé são copiados em cada página: ao mudar um, mude nos três.
- Na Cloudflare, `/servicos` abre `servicos.html` automaticamente.
