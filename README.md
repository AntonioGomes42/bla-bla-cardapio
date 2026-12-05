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
- Pizzas com escolha de tamanho (Média, Grande e Família) dentro de um único card.
- Bebidas alcoólicas com etiqueta do tipo (Cerveja, Vinho, Bebida destilada, Caipirinha, Caipivodka).

**Pedido**
- Tela do item com quantidade, adicionais (ex.: "Com leite" nos sucos), observações e sugestão de bebida.
- Carrinho com três modos: **Entrega**, **Retirada** e **Mesa**.
- Pagamento: Pix, Cartão ou Dinheiro.
- Cupom de desconto (percentual sobre os itens).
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
| `blabla_pedido` | Tipo do pedido, nome, telefone, endereço, referência, mesa e forma de pagamento (o cupom não é salvo) |
| `blabla_carrinho` | Pedido ainda não enviado, com tamanhos, adicionais e observações. Os preços são recalculados pelo cardápio atual ao carregar |

## Estrutura

```
index.html              Site completo (HTML, CSS e JS)
images/
  icon.svg              Ícone vetorial
icons/
  favicon.ico           Favicon (16, 32 e 48 px)
  favicon-16.png, favicon-32.png, favicon-48.png
  apple-touch-icon.png  Ícone do iPhone (180 px)
  icon-192.png, icon-512.png
  icon-maskable-512.png Ícone para Android (com margem de segurança)
  site.webmanifest      Manifesto para instalar o site como app
```

As pastas `images/` e `icons/` precisam ficar ao lado do `index.html` na publicação.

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
var HORARIO="Todos os dias, das 9h às 22h20";
var MAPS="https://maps.app.goo.gl/…"; // link do Google Maps
```

**Cupons**
```js
var CUPONS={"BLABLA10":0.1};      // código: desconto (0.1 = 10%)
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

Sem foto, o item mostra uma imagem provisória com o emoji. Para usar fotos reais:
```js
var IMGS={"Pizza Calabresa":"images/pizza-calabresa.jpg"};
```

**Outros ajustes**
- `HERO`: slides de destaque da página inicial (o nome precisa existir no cardápio).
- `RECS`: bebidas sugeridas em "Combine com uma bebida".
- `NOREC`: categorias que não mostram essa sugestão.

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