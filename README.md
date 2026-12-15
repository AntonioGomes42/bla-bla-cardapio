# 🍕 Bla Bla – Lanchonete & Pizzaria

> Cardápio digital com carrinho e envio do pedido por WhatsApp. HTML, CSS e JS puros, sem backend.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Sem backend](https://img.shields.io/badge/backend-nenhum-791D1E)

O cliente navega pelo cardápio, monta o pedido e, ao finalizar, é redirecionado ao WhatsApp da lanchonete com um resumo pronto para o atendimento.

Site de uma única página (`index.html`), sem framework, sem build e sem backend.

## Funcionalidades

**Cardápio**
- 138 itens em 11 categorias: Pizzas, Pizzas Doces, Lanches, Tapiocas, Crepes, Petiscos, Saladas, Sobremesas, Sucos, Bebidas e Bebidas Alcoólicas.
- Destaques na página inicial (carrossel) e atalhos por categoria.
- Busca por nome, descrição ou tipo. Com texto na busca, ela procura em todo o cardápio, mesmo com uma categoria selecionada.
- Aviso discreto de que as imagens são meramente ilustrativas: uma linha abaixo das categorias e outra na tela de cada item.
- Pizzas com escolha de tamanho (Média, Grande e Família) dentro de um único card.
- Pizzas **meio a meio**: o cliente escolhe um segundo sabor da mesma categoria (salgada com salgada, doce com doce). O valor é o do sabor mais caro no tamanho escolhido.
- Bebidas alcoólicas com etiqueta do tipo (Cerveja, Vinho, Bebida destilada, Caipirinha, Caipivodka).

**Pedido**
- Tela do item com quantidade, adicionais (ex.: "Com leite" nos sucos), observações e sugestão de bebida.
- Carrinho com três modos: **Entrega**, **Retirada** e **Mesa**.
- Pagamento: Pix, Cartão ou Dinheiro.
- Nome e telefone são opcionais. Endereço (na entrega) e número da mesa (no modo Mesa) são obrigatórios.
- A taxa de entrega **não** entra no total: a atendente informa o valor pelo WhatsApp. A mensagem termina perguntando o total com a taxa.

**Envio**
- Ao enviar, abre `api.whatsapp.com/send` com a mensagem formatada (emojis, separadores e itens com observações).
- Exemplo do final de uma mensagem de entrega:
  ```
  💰 *TOTAL DOS ITENS: R$ 66,00* _(sem a entrega)_
  💳 *Pagamento:* Pix

  🛵 Poderia me informar quanto ficará o total com a taxa de entrega? Obrigado! 🙏
  ```
- Depois do envio, o carrinho é esvaziado.

**Dados salvos no navegador (`localStorage`)**

| Chave | Conteúdo |
|---|---|
| `blabla_pedido` | Tipo do pedido, nome, telefone, endereço, referência, mesa e forma de pagamento |
| `blabla_carrinho` | Pedido ainda não enviado, com tamanhos, adicionais e observações. Os preços são recalculados pelo cardápio atual ao carregar |

## Estrutura

```
index.html              Site completo (HTML, CSS e JS)
CNAME                   Domínio personalizado do GitHub Pages (blablapizzaria.com.br)
robots.txt              Regras para buscadores
sitemap.xml             Mapa do site
README.md
images/
  icon.svg              Ícone vetorial
  og-image.jpg          Imagem de compartilhamento (1200x630)
  pizzas/               Fotos dos itens, uma pasta por categoria
    calabresa.jpg
icons/
  favicon.ico           Favicon (16, 32 e 48 px)
  favicon-16.png, favicon-32.png, favicon-48.png
  apple-touch-icon.png  Ícone do iPhone (180 px)
  icon-192.png, icon-512.png
  icon-maskable-512.png Ícone para Android (com margem de segurança)
  site.webmanifest      Manifesto para instalar o site como app
```

As pastas `images/` e `icons/` precisam ficar ao lado do `index.html` na publicação.

### Fotos dos itens

- **Tamanho:** 1200 × 900 px (proporção 4:3), JPG ou WebP, de 80 a 150 KB. A mesma foto é usada nos cards, na tela do item, no destaque da página inicial e nas miniaturas, e o site recorta conforme o lugar. Mantenha o prato no centro, com folga nas bordas.
- **Pastas e nomes:** uma pasta por categoria dentro de `images/` (ex.: `images/pizzas/`, `images/lanches/`), com nomes em minúsculas, sem acento e sem espaço (ex.: `x-bacon.jpg`). O GitHub Pages diferencia maiúsculas de minúsculas.
- **Como ligar a foto ao item:** em `IMGS`, no `index.html`, usando o nome do item exatamente como está no cardápio:
  ```js
  var IMGS={
    "Pizza Calabresa":"images/pizzas/calabresa.jpg"
  };
  ```

## Como rodar

Abra o `index.html` no navegador. Para testar como no ar, com ícones e manifesto:

```bash
python3 -m http.server 8000
# acesse http://localhost:8000
```

A única dependência externa é a fonte **Jost** (Google Fonts). Sem internet, o site usa a fonte padrão do sistema.

## Publicar (GitHub Pages)

1. Suba o `index.html` e as pastas `images/` e `icons/` para a raiz do repositório.
2. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. O site fica em `https://<usuario>.github.io/<repositorio>/`.

Qualquer hospedagem de arquivos estáticos (Netlify, Vercel, Cloudflare Pages) também serve.

## Como editar

Tudo fica no início do bloco `<script>` do `index.html`.

**Dados da loja**
```js
var WHATS="5581982241618";        // DDI + DDD + número, só dígitos
var ENDERECO="…";                 // endereço exibido no site
var HORARIOS=[["15h","23h"],["18h","22h"],…]; // [abre, fecha] por dia, de domingo (0) a sábado (6)
var MAPS="https://maps.app.goo.gl/…"; // link do Google Maps
```

**Itens do cardápio** (`CATS`)

Cada categoria tem `id`, `nome`, `ex` (adicionais) e `it` (itens). Cada item é uma lista:

```js
// [nome, descrição, preço, tempo, emoji, preço antigo, tamanhos, tipo]
["Pizza Calabresa", "Molho, queijo mussarela, calabresa…", 38, "", "🍕", 0,
  [["Média",38,"8 fatias"],["Grande",47,"8 fatias"],["Família",55,"12 fatias"]]],
["Heineken", "", 12, "", "🍺", 0, 0, "Cerveja"],
```

- O preço do item é o menor valor quando há tamanhos.
- Os campos de preço antigo, tamanhos e tipo são opcionais (use `0` para pular).
- Adicionais ficam no `ex` da categoria, por exemplo `["🥛","Com leite",2]`.
- Para uma nova categoria, adicione também o ícone em `IC`.

**Fotos dos pratos**

Sem foto, o item mostra uma imagem provisória com o emoji. Para usar fotos reais, veja a seção "Fotos dos itens" em [Estrutura](#estrutura) (tamanho, pastas e como ligar a foto ao item em `IMGS`).

**Carrossel de destaques (muda conforme o dia da semana)**

Em `HERO_DIA`, cada dia (0 = domingo … 6 = sábado) tem sua lista de destaques, no formato `[rótulo, título, nome do item]`:
```js
1:[["Especial da casa","Pizza\nCalabresa","Pizza Calabresa"],
   ["Lanche da casa","X-Bacon\nDuplo","X-Bacon Duplo"]],
```
- O nome do item precisa ser igual ao do cardápio. Use `\n` no título para quebrar a linha.
- **Sempre há pelo menos uma pizza:** se um dia for configurado sem nenhuma pizza (salgada ou doce), o site inclui uma pizza salgada no início, trocando de sabor a cada dia do ano.
- Itens que não existem mais no cardápio são ignorados. Se o dia ficar sem destaques, usa `HERO_PADRAO`.
- O dia é o do aparelho do cliente, e o carrossel muda à meia-noite.

**Outros ajustes**
- `HERO_DIA` e `HERO_PADRAO`: destaques do carrossel da página inicial (veja abaixo).
- `RECS`: bebidas sugeridas em "Combine com uma bebida".
- `NOREC`: categorias que não mostram essa sugestão.

## SEO

Já incluído no `index.html`:
- `title` e `description` com cidade e tipo de comida, `canonical` e `robots`.
- Open Graph e Twitter Cards: ao compartilhar o link (WhatsApp, Facebook, Instagram, X) aparece o logo (`images/og-image.jpg`) com título e descrição.
- Dados estruturados (JSON-LD) do tipo `Restaurant`, com endereço, telefone, horários e o cardápio completo com preços. Horários e cardápio são gerados a partir de `HORARIOS` e `CATS`, então ficam sempre iguais ao site.
- Um `h1` para buscadores (oculto na tela), `noscript` com endereço e WhatsApp, `preconnect` das fontes e `lang="pt-BR"`.
- `robots.txt` e `sitemap.xml`.

**Domínio:** o site usa `https://blablapizzaria.com.br/` em `index.html` (`canonical`, `og:url`, `og:image`, `twitter:image` e JSON-LD), `robots.txt` e `sitemap.xml`. Se o domínio mudar, atualize os três arquivos e o arquivo `CNAME`.

**Domínio próprio no GitHub Pages**
1. Mantenha o arquivo `CNAME` na raiz do repositório (contém só `blablapizzaria.com.br`) e informe o mesmo domínio em *Settings → Pages → Custom domain*.
2. No DNS do domínio, crie 4 registros `A` para `@` (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) e um `CNAME` de `www` para `<usuario>.github.io` (sem o nome do repositório). Apague antes registros `A`/`CNAME` antigos desses dois nomes e **não mexa nos registros `MX`** (e-mail).
3. Quando o GitHub validar o DNS, marque **Enforce HTTPS**.

O que mais ajuda no ranqueamento (fora do código):
1. Criar e manter o **Perfil da Empresa no Google** (Google Meu Negócio), com o mesmo nome, endereço e telefone do site, fotos, horários e o link do cardápio. É o que mais pesa em busca local ("pizzaria perto de mim").
2. Cadastrar o site no **Google Search Console** e enviar o `sitemap.xml`.
3. Testar os dados estruturados no [Teste de Resultados Ricos](https://search.google.com/test/rich-results) e a prévia de compartilhamento no [Depurador do Facebook](https://developers.facebook.com/tools/debug/).
4. Colocar o link do site no Instagram, no Facebook e no perfil do Google, e pedir avaliações aos clientes.
5. Adicionar fotos reais dos pratos em `IMGS`. Fotos e nomes claros ajudam na busca por imagens.

## Observações

- Os pedidos não passam por servidor: tudo acontece no navegador e o atendimento é feito pelo WhatsApp.
- O `localStorage` fica no aparelho do cliente. Em computador compartilhado, os dados do último pedido ficam visíveis ao próximo usuário.
- A mensagem usa emojis. Se algum aparelho exibir "�", troque os emojis na montagem da mensagem (função de envio dentro de `drawC`).

## Repositório

**Descrição sugerida (campo "About")**
> Cardápio digital da Bla Bla Lanchonete & Pizzaria, com carrinho e envio do pedido por WhatsApp. HTML, CSS e JS puros, sem backend.

**Topics sugeridos:** `cardapio-digital` `menu` `restaurant` `pizzaria` `whatsapp-order` `food-ordering` `vanilla-js` `html` `css` `pwa` `static-site`

## Licença

Defina a licença antes de tornar o repositório público (ex.: adicione um arquivo `LICENSE`). Sem licença, o código fica com todos os direitos reservados.
