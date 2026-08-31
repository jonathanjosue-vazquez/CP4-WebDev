# EcoTrend

## Sobre o projeto
EcoTrend é um e-commerce fictício especializado em produtos sustentáveis e ecológicos — roupas e acessórios, beleza e cuidados pessoais, itens para casa e tecnologia verde. O projeto foi desenvolvido como Checkpoint 04 da disciplina **Web Development with JS** (FIAP), com foco em manipulação do DOM, consumo de dados via JSON/Fetch, persistência com `localStorage` e fluxo assíncrono com Promises/async-await.

## Funcionalidades
- Catálogo de produtos carregado dinamicamente a partir de um arquivo JSON (nenhum produto é escrito manualmente no HTML/JSX).
- Loading spinner exibido durante o carregamento dos produtos e durante o checkout.
- Filtros dinâmicos por categoria, faixa de preço (mín./máx.) e busca por nome — tudo sem recarregar a página.
- Carrinho de compras dinâmico em sidebar: adicionar produto, aumentar/diminuir quantidade, remover item, ver subtotal e total geral.
- Persistência do carrinho em `localStorage` (o carrinho continua disponível ao fechar e reabrir o navegador).
- Checkout simulado com 3 etapas assíncronas (validação → processamento → confirmação), usando `Promise` e `async/await`.
- Tratamento de erros amigável: falha no fetch, JSON inválido, lista vazia, carrinho vazio e falha simulada no checkout.
- Layout responsivo (desktop, tablet e celular).

## Tecnologias
- React 18 + Vite
- JavaScript (sem TypeScript)
- CSS puro (sem frameworks de CSS)
- Fetch API
- localStorage
- JSON
- Font Awesome (ícones) e Google Fonts (tipografia)

## Como executar
Pré-requisitos: [Node.js](https://nodejs.org/) 18 ou superior.

```bash
# 1. instalar as dependências
npm install

# 2. rodar em modo desenvolvimento
npm run dev

# 3. gerar a versão de produção
npm run build

# 4. pré-visualizar a versão de produção localmente
npm run preview
```

O app abre por padrão em `http://localhost:5173`.

## Publicando (Vercel ou GitHub Pages)

**Vercel:** importe o repositório no [vercel.com](https://vercel.com), framework preset "Vite", comandos padrão (`npm run build`, pasta `dist`).

**GitHub Pages:**
```bash
npm run build
# publique o conteúdo da pasta dist/ na branch gh-pages
# (ex.: usando a extensão "gh-pages" do npm ou a aba Pages do repositório)
```
O `vite.config.js` já usa `base: "./"`, então o build funciona tanto na raiz de um domínio quanto em um subcaminho de projeto (`usuario.github.io/repositorio/`).

## Estrutura
```
src/
├── api/
│   └── storeApi.js        # "Fake API": fetch() do JSON + checkout simulado (Promise/async-await)
├── components/
│   ├── Header.jsx          # topo com logo e botão do carrinho
│   ├── ProductCard.jsx      # card individual de produto
│   ├── ProductList.jsx      # grade de produtos filtrados
│   ├── Filters.jsx          # filtros de categoria, preço e busca
│   ├── Cart.jsx             # sidebar do carrinho
│   ├── CartItem.jsx         # item individual dentro do carrinho
│   ├── Checkout.jsx         # fluxo de finalização de compra
│   └── Loading.jsx          # spinner de carregamento
├── context/
│   └── CartContext.jsx      # estado global do carrinho + localStorage
├── hooks/
│   └── useLocalStorage.js   # hook genérico de persistência
├── data/ (public/data/)
│   └── products.json        # catálogo de produtos (16 itens, 4 categorias)
├── App.jsx                  # orquestra fetch, filtros e telas
└── main.jsx                 # ponto de entrada do React
```

Veja também `APRESENTACAO.md` para a tabela de verificação de requisitos e perguntas/respostas para a apresentação ao professor.

## Integrantes
- Nome completo — RM: _____
- Nome completo — RM: _____
- Nome completo — RM: _____
- Nome completo — RM: _____
- Nome completo — RM: _____
