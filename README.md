# 🎨 Bulma CSS Framework

## 📌 O que é o Bulma?

O **Bulma** é um framework **CSS moderno e responsivo**, criado para facilitar o desenvolvimento de interfaces web de forma rápida, organizada e padronizada.

Ele funciona exclusivamente com **classes CSS**, sem utilizar JavaScript, o que torna seu uso mais simples, leve e fácil de aprender, especialmente para iniciantes no desenvolvimento front-end.

Com o Bulma, é possível criar layouts responsivos, formulários, botões, tabelas, grids e diversos componentes visuais utilizando apenas HTML e CSS.

---

## 📖 História do Bulma

O Bulma foi criado por **Jeremy Thomas** e lançado em **2016**.

O objetivo principal do framework era oferecer uma alternativa mais simples e moderna aos frameworks tradicionais, focando em:

- Uso exclusivo de CSS
- Código limpo e organizado
- Facilidade de leitura e manutenção
- Layouts responsivos baseados em Flexbox

Desde então, o Bulma ganhou destaque principalmente em projetos educacionais, pessoais e institucionais.

---

## 🏢 Empresas e Projetos que Utilizam Bulma

O Bulma é utilizado em diversos **sites, dashboards, projetos internos e aplicações web**, principalmente por equipes que buscam **simplicidade, rapidez no desenvolvimento e controle total do CSS**.

Algumas empresas e plataformas conhecidas **já utilizaram ou utilizam o Bulma em partes de seus produtos, protótipos ou sistemas internos**, incluindo:

- **Docker** — uso em páginas internas, dashboards e documentação
- **Twitch** — uso em projetos e ferramentas internas
- **DigitalOcean** — uso em interfaces administrativas e protótipos

⚠️ **Importante:**  
O Bulma não costuma ser utilizado como framework principal de grandes aplicações públicas dessas empresas, mas sim em:
- Ferramentas internas  
- Painéis administrativos  
- Páginas institucionais  
- Prototipação rápida de interfaces  

Isso acontece porque o Bulma é **leve, modular e fácil de adaptar**, permitindo que equipes criem layouts consistentes sem depender de JavaScript.

---

## 💡 Por que empresas escolhem o Bulma?

- Código CSS limpo e organizado
- Curva de aprendizado baixa
- Sistema de colunas simples e responsivo
- Fácil personalização sem conflitos
- Ideal para projetos pequenos, médios e internos

Por esses motivos, o Bulma é bastante adotado por **desenvolvedores, estudantes e empresas** que precisam criar interfaces modernas de forma rápida e eficiente.

---

## ⭐ Vantagens do Bulma

### ✅ Framework 100% CSS
- Não utiliza JavaScript
- Não depende de bibliotecas externas
- Mais leve e fácil de integrar

### 📱 Responsividade nativa
- Baseado em **Flexbox**
- Funciona automaticamente em celulares, tablets e desktops
- Layouts se adaptam ao tamanho da tela

### 🧩 Componentes prontos
- Botões
- Cards
- Formulários
- Navbar
- Sistema de grid

Tudo isso apenas com classes CSS.

### 🧠 Fácil de aprender
- Sintaxe simples
- Ideal para iniciantes
- Ótimo para estudos e trabalhos acadêmicos

### 🛠️ Código organizado
- Facilita a manutenção
- Mantém padrão visual
- Ajuda no trabalho em equipe

---

## 🎯 Quando usar o Bulma?

O Bulma é ideal para:

- Projetos educacionais
- Trabalhos escolares
- Prototipagem rápida
- Sites institucionais simples
- Projetos que priorizam CSS puro

---


# 📦 Instalação e Uso do Bulma CSS

Este guia explica como **instalar e começar a usar o framework CSS Bulma** em um projeto HTML, mesmo que você nunca tenha utilizado Bulma antes.

O **Bulma** é um framework **100% CSS**, ou seja:

- Não utiliza JavaScript
- Funciona apenas com classes CSS
- É focado em layout, responsividade e componentes prontos

---

## 🔹 Opção 1 — Usando CDN (forma mais simples)

Esta é a forma mais rápida de utilizar o Bulma, sem precisar baixar arquivos ou configurar ferramentas extras.

Ao usar **CDN**, o arquivo do Bulma é carregado diretamente da internet, a partir de um servidor externo.

### Quando usar esta opção?

- Projetos de estudo  
- Exercícios acadêmicos  
- Prototipagem rápida  
- Páginas HTML simples  

---

### Passo a passo

**1️⃣** Abra o seu arquivo `index.html` (ou outro HTML principal)

**2️⃣** Dentro da tag `<head>`, adicione o seguinte link:

```html
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/bulma@1.0.4/css/bulma.min.css"
>
```
Exemplo completo de HTML com Bulma via CDN

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8">
  <title>Meu Projeto com Bulma</title>

  <link
    rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/bulma@1.0.4/css/bulma.min.css"
  >
</head>
<body>

</body>
</html>

```
Após salvar o arquivo, o Bulma já estará ativo no projeto.

### Testando se o Bulma está funcionando
Adicione o seguinte código dentro do <body>:

```html
<button class="button is-primary">
  Botão Bulma
</button>
```

Se o botão aparecer estilizado em azul, a instalação foi realizada com sucesso.

### Observações importantes sobre o uso de CDN

- É necessário estar conectado à internet
- O arquivo do Bulma não fica salvo no projeto
- Ideal para aprendizado e testes
- Não recomendado para sistemas grandes ou ambientes de produção avançados

## 🔹 Opção 2 — NPM (recomendado para projetos maiores)

Indicada para projetos que utilizam **Node.js**, **bundlers** ou **pré-processadores**.

### 1️⃣ Instale o Bulma via NPM:

```bash
npm install bulma

```

### 2️⃣ Importe o Bulma no seu arquivo CSS:

```css

@import "https://cdn.jsdelivr.net/npm/bulma@1.0.4/css/bulma.min.css";

```

---

## 🔹 Opção 3 — Download direto

Você também pode baixar os arquivos manualmente:

1. Acesse: [https://bulma.io](https://bulma.io/)
2. Faça o download do Bulma
3. Inclua o arquivo CSS no seu projeto:

```html
<link rel="stylesheet" href="css/bulma.min.css">

```

---

## ✅ Verificação da instalação

Após a instalação, teste adicionando uma classe do Bulma:

```html
<button class="button is-primary">
  Botão Bulma
</button>

```

Se o botão aparecer estilizado, o Bulma foi instalado corretamente.

---


## 📎 Observação

- Bulma é **100% CSS**
- Não possui dependência de JavaScript
- Compatível com os principais navegadores modernos
