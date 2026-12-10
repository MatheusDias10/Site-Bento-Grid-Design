<div align="center">

<img src="Images/Logo@2x%20(1).png" alt="Logo do News All" width="220">

# News All

**Portal de notícias com layout Bento Grid, feito em HTML e CSS puro.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-C1121A?style=for-the-badge)
![Projeto](https://img.shields.io/badge/projeto-acad%C3%AAmico-1A1A2E?style=for-the-badge)

[Sobre](#-sobre-o-projeto) •
[Funcionalidades](#-funcionalidades) •
[Matérias](#-matérias-publicadas) •
[Design](#-design) •
[Estrutura](#-estrutura-do-projeto) •
[Como executar](#-como-executar) •
[Equipe](#-equipe)

</div>

---

## 📖 Sobre o projeto

O **News All** é um portal de notícias estático, com o lema *"curiosidades, história e manchetes para você descobrir algo novo todo dia"*.

A página inicial organiza as principais manchetes em uma grade de cards no estilo **Bento Grid**: um card de destaque, com a manchete principal, ao lado de uma coluna de manchetes secundárias. Cada card leva a uma matéria completa, dividida em quatro editorias.

O projeto foi desenvolvido em grupo, com o objetivo de praticar:

- estruturação semântica de páginas HTML
- layouts com **CSS Grid** e **Flexbox**
- organização de um site com várias páginas e pastas
- reaproveitamento de componentes visuais (navbar e footer)
- trabalho em equipe, com divisão de tarefas entre os integrantes

## ✨ Funcionalidades

- **Home em Bento Grid**, com card de destaque (`2fr`) e coluna lateral (`1fr`)
- **12 matérias** distribuídas em **4 categorias**
- **Navbar** de três colunas (menu, logo centralizada e links), padronizada em todas as páginas
- **Footer** de três colunas (marca, outras notícias e informações do site)
- Página **"Conheça a Equipe"**, com foto e responsabilidades de cada integrante
- **Efeitos de hover** nos cards e nos links de navegação
- **Um CSS por matéria**, mantendo o estilo de cada página independente
- Matérias com estrutura jornalística: manchete, título auxiliar, autoria, local e data, lide, imagens com legenda e crédito, e uma **"Ficha rápida"** com o resumo

## 🗞️ Matérias publicadas

| Categoria | Matérias |
|---|---|
| 🎬 **Entretenimento** | A Odisseia · GTA VI · Marvel (*Vingadores: Doutor Destino*) |
| 🩺 **Saúde** | Alimentação · Alzheimer · Onda de calor |
| 💰 **Financeiro** | Tecnologia e finanças · Guerra e economia · Temporal e agro |
| 🍽️ **Gastronomia** | Kjolle · Panetone · Restaurante |

## 🎨 Design

O visual combina tons escuros no cabeçalho e no rodapé com fundo claro no conteúdo, e o vermelho da marca como cor de destaque nas etiquetas de categoria.

| Uso | Cor |
|---|---|
| Navbar, footer e cards | `#1A1A2E` |
| Card em hover | `#2D3050` |
| Etiqueta de categoria e destaque da marca | `#C1121A` |
| Fundo da página | `#F3F4F7` |
| Texto dos títulos nos cards | `#EFE6DA` |

**Tipografia:** títulos dos cards em serifa (*Playfair Display*, com *Georgia* como alternativa) e textos de apoio em fontes sem serifa.

## 🛠️ Tecnologias

- **HTML5**: marcação semântica (`nav`, `main`, `article`, `figure`, `figcaption`, `time`, `footer`)
- **CSS3**: CSS Grid, Flexbox, `aspect-ratio`, `object-fit` e transições de hover

Não há frameworks, bibliotecas, dependências nem etapa de build.

## 📁 Estrutura do projeto

```
Site-Bento-Grid-Design/
│
├── main.html                      # Página inicial (home com os cards)
│
├── Images/                        # Imagens das matérias, logos e fotos da equipe
│
├── css/
│   ├── main.css                   # Estilos da home, navbar e footer
│   ├── conheca-equipe.css         # Estilos da página da equipe
│   ├── entretenimento/            # noticiagta, noticiamarvel, noticiaodisseia
│   ├── saude/                     # noticiaalimentacao, noticiaalzheimer, noticiacalor
│   ├── financeiro/                # noticiaagro, noticiatecnologia, noticiaguerra
│   └── gastronomia/               # kjolle, panetone, restaurante, comidas
│
└── pages/
    ├── conheca-equipe.html
    ├── entretenimento/            # gta, marvel, odisseia
    ├── saude/                     # alimentacao, alzheimer, ondaCalor
    ├── financeiro/                # tecnologiaFinancas, guerraEconomia, temporalAgro
    └── gastronomia/               # kjolle, panetone, restaurante
```

## 🚀 Como executar

### Pré-requisitos

Apenas um navegador moderno. Para rodar localmente, use um servidor estático simples (veja abaixo o motivo).

### Passo a passo

1. **Clone o repositório**

   ```bash
   git clone https://github.com/DevKaua1/NOME-DO-REPOSITORIO.git
   cd NOME-DO-REPOSITORIO
   ```


2. **Acesse no navegador**

   ```
   http://localhost:8000/main.html
   ```


## 👥 Equipe

O **News All** foi construído por quatro estudantes, cada um responsável por uma parte do site. A divisão permitiu que todos trabalhassem ao mesmo tempo sem mexer nos arquivos uns dos outros: cada pessoa ficou com suas páginas e seus arquivos CSS.

## 👨‍💻 Autores

| Integrante | Responsabilidade |
|---|---|
| <a href="https://github.com/OliveiraGustavo06"><b>Gustavo<br>Oliveira</b></a> | Criação das matérias de notícias: pesquisa, redação e montagem das páginas, com manchete, título auxiliar, autoria, lide, imagens com legenda e crédito e "Ficha rápida"; desenvolvimento das matérias de saúde (`alimentacao.html`, `alzheimer.html` e `ondaCalor.html`) e colaboração nas de entretenimento, com o CSS de cada página |
| <a href="https://github.com/pedroj-dev"><b>João Pedro<br>Bashyo</b></a> | Página "Conheça a Equipe" (`conheca-equipe.html` e `conheca-equipe.css`): organização das informações do grupo, textos de apresentação e cards dos integrantes com foto, nome, função e descrição das atividades |
| <a href="https://github.com/DevKaua1"><b>Kauã<br>Ribeiro</b></a> | Tela principal (`main.html` e `main.css`): layout Bento Grid com card de destaque e coluna de manchetes secundárias, cards com imagem, etiqueta de categoria e efeito de hover, links para as matérias; desenvolvimento das matérias de gastronomia (Kjolle, panetone e restaurante) |
| <a href="https://github.com/MatheusDias10"><b>Matheus<br>Dias</b></a> | Estilização da navbar e do footer: navbar em grid de três colunas e footer em três colunas, com cores, espaçamentos e efeitos de hover, reaproveitados em todas as páginas; colaboração nas matérias de entretenimento (GTA VI, Marvel e A Odisseia) |
<br>

Responsável pela primeira impressão do site: a home, onde o leitor escolhe o que ler.

- Criação da página inicial (`main.html`) e do layout **Bento Grid**
- Card de **destaque** com a manchete principal, ao lado de uma coluna lateral com as manchetes secundárias
- Cards com imagem, etiqueta de categoria e título em fonte serifada, com efeito de hover
- Criação das matérias de **gastronomia**: Kjolle, panetone e restaurante
- Estilização da home e das páginas de gastronomia

**Arquivos:** `main.html` · `css/main.css` (cards) · `pages/gastronomia/*` · `css/gastronomia/*`

</details>

<br>

Responsável pelos componentes que aparecem em todas as páginas e dão identidade visual ao portal.

- **Navbar** em grid de três colunas: menu à esquerda, logo ao centro e links à direita
- **Footer** em três colunas: marca com descrição, atalhos para as categorias e informações do site
- Estados de hover, paleta de cores e espaçamentos dos dois componentes
- Orientação aos colegas sobre como reaproveitar a navbar e o footer nas suas páginas
- Participação nas páginas de **entretenimento**, em parceria com o Gustavo

**Arquivos:** trechos de `css/main.css` (navbar e footer) · `pages/entretenimento/*`




### 🔄 Como trabalhamos

- **Divisão por páginas:** cada integrante ficou com um conjunto de arquivos HTML e CSS, o que evitou conflitos
- **Componentes compartilhados:** a navbar e o footer foram criados uma vez pelo Matheus e reaproveitados por todos
- **Padrão visual comum:** mesma paleta, mesma tipografia e mesma estrutura de matéria em todo o site
- **Revisão em grupo:** as páginas foram conferidas juntas antes de entrar no projeto final

### 🙌 Agradecimentos

Obrigado a todos que contribuíram com ideias, revisões e testes durante o desenvolvimento do projeto.
