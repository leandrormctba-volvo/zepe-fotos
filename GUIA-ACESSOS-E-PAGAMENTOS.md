# ZePe Fotos: guia de acessos e pagamentos

Este é um guia passo a passo, em português simples. Ele também está no site, na página **Como funciona**, junto com o vídeo explicativo.

> **Importante:** esta versão é uma **demonstração**. Os logins, pedidos e pagamentos são simulados e ficam salvos só no navegador de quem está usando. Nenhum valor é cobrado. Não use senhas reais.

---

## 1. Como acessar o site

1. Abra no navegador (computador ou celular): **https://leandrormctba-volvo.github.io/zepe-fotos/**
2. Na página inicial, digite o nome do evento na busca (por exemplo, *corrida*).
3. O link do **Painel administrador** fica no rodapé do site. Você também pode abrir direto: `.../zepe-fotos/#/admin`

### Acessos de teste

| Quem | E-mail / link | Senha |
|---|---|---|
| Administrador | admin@zepefotos.com.br | zepe2026 |
| Cliente | mariana@exemplo.com | mariana123 |
| Cliente | joao@exemplo.com | joao1234 |
| Galeria privada (formatura) | Laura Andrade | laura2026 |
| Galeria privada (casamento) | Helena & Rafael | hr1411 |

Para voltar tudo ao início, use **Reiniciar demonstração**, no rodapé.

---

## 2. Como criar o seu login de administrador

1. Na primeira vez que o site for publicado, abra o **Painel administrador**.
2. Se ainda não existir nenhum administrador, aparece a tela **Crie seu login de administrador**.
3. Preencha seu nome, seu e-mail e uma senha forte (8+ caracteres, com letras e números). Clique em **Criar administrador**.
4. Quem preencher primeiro vira o dono do painel, então faça isso assim que o site for ao ar.
5. Nas próximas vezes, entre pela tela **Painel administrador** com seu e-mail e senha.
6. Para dar acesso a um assistente, use **Administradores** no painel: nome, e-mail e uma senha provisória.

---

## 3. Como os clientes criam o login deles

1. O cliente clica em **Cadastre-se** (no topo) ou é levado para lá ao finalizar uma compra.
2. Preenche nome, e-mail, celular e senha (mínimo de 8 caracteres, letras e números). A barrinha colorida mostra a força da senha.
3. Aceita os termos e clica em **Criar minha conta**.
4. Nas próximas vezes, usa **Entrar**. Se esquecer a senha, usa **Esqueci minha senha** e recebe um código.
5. Em **Minha conta**, ele vê os pedidos e baixa as fotos compradas.

Clientes de **galeria privada** (casamento, formatura) não precisam de cadastro: você cria a senha em **Senhas de galerias** e o site monta a mensagem pronta para o WhatsApp.

---

## 4. Como receber por cartão e Pix (Mercado Pago)

O jeito mais simples é usar o **Mercado Pago (Checkout Pro)**. Ele recebe cartão de crédito, débito e Pix, e confirma o pagamento automaticamente.

1. **Crie uma conta** em mercadopago.com.br, de preferência como MEI ou empresa (CNPJ).
2. **Crie uma aplicação**: entre em *Seu negócio → Configurações → Credenciais* (ou no portal mercadopago.com.br/developers), clique em *Criar aplicação*, dê o nome **ZePe Fotos** e escolha *Pagamentos online / Checkout Pro*.
3. **Copie as credenciais:**
   - **Public Key**: pode ficar no site.
   - **Access Token**: é **secreto**, como a senha do seu caixa. Fica só no servidor (por exemplo, nas variáveis de ambiente do Supabase). **Nunca** coloque no site nem no GitHub.
4. **Teste:** use as credenciais de teste e os cartões de teste do Mercado Pago para fazer compras de mentira.
5. **Configure o aviso automático (webhook):** em *Webhooks*, informe o endereço do servidor que recebe a confirmação. É ele que libera as fotos sozinho quando o pagamento é aprovado.
6. **Ative a produção:** troque para as credenciais de produção. O dinheiro passa a cair na sua conta Mercado Pago e você transfere para o seu banco quando quiser.

**Taxas:** variam conforme o prazo de recebimento (consulte a tabela atual no Mercado Pago). O Pix costuma ter a menor taxa.

---

## 5. Como receber via Pix

### Opção A: Pix pelo Mercado Pago (recomendado)
1. Na sua conta Mercado Pago, cadastre uma **chave Pix** (CNPJ, e-mail ou celular).
2. Pronto: no Checkout Pro, o cliente escolhe Pix, paga pelo QR Code e o Mercado Pago **confirma na hora**. O site libera as fotos sozinho.

### Opção B: Pix direto no seu banco
1. Cadastre uma chave Pix no seu banco e informe a chave em **Painel → Pagamentos** (campo *Chave Pix*).
2. Sem integração, você precisa **conferir cada pagamento no extrato** e liberar o pedido na mão, em *Pedidos e vendas*.
3. Para confirmação automática, o banco exige contratar a **API Pix** (normalmente só para CNPJ, com certificado digital). Pergunte ao gerente do seu banco.

---

## 6. O que falta para a versão real

| Parte | Ferramenta sugerida | Para quê |
|---|---|---|
| Logins e banco de dados | **Supabase** (tem plano grátis) | Contas de clientes e administradores, pedidos, eventos |
| Armazenamento das fotos | Supabase Storage ou Cloudflare R2 | Fotos originais protegidas; só a versão com marca d'água fica pública |
| Pagamentos | **Mercado Pago** | Cartão e Pix com confirmação automática |
| Selfie / reconhecimento facial | AWS Rekognition ou serviço similar | Comparar o rosto com as fotos do evento |
| Endereço próprio | Registro.br (`zepefotos.com.br`) | Domínio com a sua marca |

As telas deste protótipo já estão prontas para essas conexões.
