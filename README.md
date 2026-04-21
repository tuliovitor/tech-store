<div align="center">

# ⚡ TechStore

**Uma loja de tecnologia com filtros por categoria e busca em tempo real — projeto construído ao vivo durante um bootcamp de 7 dias.**

![Preview Desktop](./assets/preview-desktop.png)

[![Deploy](https://img.shields.io/badge/🚀_Deploy-GitHub_Pages-222?style=for-the-badge)](https://tuliovitor.github.io/techstore)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)

</div>

---

## 📌 Sobre o projeto

A **TechStore** foi desenvolvida durante o **Bootcamp Programador de IA em 7 dias**, ministrado por Rodolfo Mori. O projeto foi construído ao vivo, acompanhando cada etapa do zero — estrutura HTML, estilização CSS e lógica JavaScript.

Mais do que replicar o que estava sendo ensinado, o objetivo pessoal foi **entender cada decisão tomada durante a live** e ser capaz de reproduzir a mesma lógica em projetos futuros de forma independente.

O resultado é uma loja de tecnologia com catálogo dinâmico, filtros por categoria e busca em tempo real — tudo em JavaScript puro, sem frameworks.

---

## 🎬 Demonstração

| Desktop | Mobile |
|---|---|
| ![Desktop](./assets/preview-desktop.png) | ![Mobile](./assets/preview-mobile.jpg) |

---

## ✨ Funcionalidades

- **Catálogo de 8 produtos** renderizado dinamicamente via JavaScript — nenhum card está no HTML
- **Filtro por categoria** — Smartphones, Notebooks, Fones, Acessórios e SmartWatches
- **Busca em tempo real** — filtra pelo nome do produto a cada caractere digitado
- **Filtros combinados** — busca e categoria funcionam juntos simultaneamente
- **Hero banner** com gradiente laranja → azul para campanha de Black Friday
- **Hover nos cards** com elevação via `translateY` e troca de sombra
- **Totalmente responsivo** — layout em grid adaptado para mobile com coluna única

---

## 🧱 Stack

| Tecnologia | Uso |
|---|---|
| HTML5 semântico | Estrutura da página com `header`, `nav`, `main` e `footer` |
| CSS3 com custom properties | Design system com variáveis de cor e grid responsivo |
| JavaScript vanilla | Renderização dos cards, filtros e busca em tempo real |
| Font Awesome 6 | Ícones das categorias e da busca |

> Nenhuma dependência de frontend além do Font Awesome via CDN. Zero `npm install`.

---

## 🗂️ Estrutura do projeto

```
techstore/
├── index.html      # Estrutura da página (sem cards — renderizados via JS)
├── scripts.js      # Dados dos produtos, filtros e renderização
└── style.css       # Design system, grid e responsividade
```

---

## 🧠 Decisões técnicas

### Filtros combinados com dois predicados independentes

A filtragem aplica categoria e texto de busca como predicados separados dentro de um único `.filter()`. Isso significa que os dois filtros se combinam naturalmente sem lógica extra:

```javascript
let produtosFiltrados = produtos.filter(prd => {
  let passouCategoria = (categoriaAtual === "all" || prd.categoria === categoriaAtual);
  let passouPesquisa  = prd.nome.toLowerCase().includes(textoPesquisa);
  return passouPesquisa && passouCategoria;
});
```

Trocar a categoria não reseta a busca, e digitar na busca não reseta a categoria — os dois estados coexistem.

---

### Estado de categoria sincronizado com a UI

A função `trocarCategoria()` é responsável por duas coisas ao mesmo tempo: atualizar o estado interno `categoriaAtual` e refletir o botão ativo visualmente. Dessa forma, a UI nunca fica dessincronizada com o que está sendo filtrado:

```javascript
function trocarCategoria(categoria) {
  categoriaAtual = categoria;
  todosBotoes.forEach(botao => {
    botao.classList.remove("active");
    if (botao.getAttribute("data-category") === categoria) {
      botao.classList.add("active");
    }
  });
  mostrarProdutos();
}
```

---

### Renderização via template string

Os cards são gerados como HTML string e inseridos de uma vez via `innerHTML`, evitando múltiplas operações no DOM:

```javascript
produtosFiltrados.forEach((prd) => {
  htmlProdutos += `<div class="product-card">
    <img src="${prd.imagem}" alt="${prd.nome}">
    ...
  </div>`;
});
containerProdutos.innerHTML = htmlProdutos;
```

---

## 📈 Processo de desenvolvimento

| Etapa | O que foi feito |
|---|---|
| 01 | Estrutura HTML com `header`, barra de categorias, hero e `main` |
| 02 | Design system em CSS com variáveis de cor e estilização do header |
| 03 | Array de produtos e função `mostrarProdutos()` com renderização via JS |
| 04 | Filtro por categoria com atualização do botão ativo |
| 05 | Busca em tempo real com `input` event listener |
| 06 | Combinação dos dois filtros em um único `.filter()` |
| 07 | Responsividade para mobile com grid de coluna única |

---

## 💡 O que eu aprenderia diferente

- Teria separado os dados dos produtos em um arquivo `data.js` desde o início, para manter o `scripts.js` focado apenas na lógica
- Teria adicionado um estado de "nenhum resultado encontrado" quando a combinação de filtros retorna zero produtos
- Teria usado `textContent` ao invés de interpolar diretamente no template string para evitar possíveis problemas com nomes de produtos que contenham caracteres especiais

---

## 👨‍💻 Autor

**TULIO VITOR**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/tuliovitor)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tuliovitor)

---

<div align="center">

Feito com muito ☕ e muito ⚡

</div>
