# ZePe Fotos

Site de venda e entrega de fotos de eventos (corridas, jogos, shows, casamentos e formaturas), com painel administrador, login de clientes e explicação de pagamentos por cartão e Pix.

- **Site (demonstração):** https://leandrormctba-volvo.github.io/zepe-fotos/
- **Vídeo explicativo com voz:** [assets/video/zepe-fotos-tutorial.mp4](assets/video/zepe-fotos-tutorial.mp4) (também na página *Como funciona* do site)
- **Guia escrito:** [GUIA-ACESSOS-E-PAGAMENTOS.md](GUIA-ACESSOS-E-PAGAMENTOS.md)

## Acessos de teste

- Administrador: `admin@zepefotos.com.br` / `zepe2026`
- Cliente: `mariana@exemplo.com` / `mariana123`
- Galeria privada: *Laura Andrade* / `laura2026`

> Demonstração: todos os dados são fictícios e ficam salvos só no navegador (localStorage). Nenhum pagamento é cobrado.

## Como funciona por dentro

Site estático (HTML, CSS e JavaScript), sem servidor. As senhas da demonstração são guardadas com hash SHA-256. Para a versão real: Supabase (logins e banco) + Mercado Pago (cartão e Pix).
