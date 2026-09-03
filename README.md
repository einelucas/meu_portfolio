<div align="center">

# Portfólio — Lucas Pinheiro

**Portfólio pessoal responsivo de Lucas F N Pinheiro, Desenvolvedor Full Stack e UI/UX, para apresentar trajetória, tecnologias, projetos e formas de contato.**

<img src="https://skillicons.dev/icons?i=html,css,js,vercel&theme=dark" alt="HTML, CSS, JavaScript e Vercel" />

[Acessar o portfólio](https://lucasportfolio-gamma.vercel.app/) · [GitHub](https://github.com/einelucas) · [LinkedIn](https://www.linkedin.com/in/lucas-f-n-pinheiro)

</div>

## Sobre o projeto

Este repositório contém uma aplicação estática de página única criada para reunir informações profissionais e projetos de desenvolvimento web.

A navegação troca o conteúdo sem recarregar a página, e a interface se adapta a celulares e computadores. O projeto não exige framework, processo de build ou backend.

## Seções

- **Sobre:** apresentação, serviços e depoimentos
- **Experiência:** formação, trajetória e grade de tecnologias
- **Portfólio:** galeria de projetos com filtros por categoria (múltiplas categorias por projeto)
- **Estudos:** publicações e conteúdos de aprendizado
- **Contato:** formulário e informações profissionais

## Projetos em destaque

| Projeto | Categorias | Tecnologias | Link |
| --- | --- | --- | --- |
| **SmartPlate AI** | IA e Dados · Produtos SaaS | Next.js, TypeScript, React, Tailwind CSS, PostgreSQL, Prisma | [Demo](https://smartplateaibeta.vercel.app/) |
| **Central de Indicadores** | Sistemas Corporativos | Nuxt, Vue, TypeScript, Python, FastAPI, PostgreSQL | [GitHub](https://github.com/einelucas/centraldeindicadores-inp) |
| **Central de Solicitações** | Sistemas Corporativos | Nuxt, Vue, TypeScript, Python, FastAPI, PostgreSQL, Docker | [GitHub](https://github.com/einelucas/sistema-de-chamados) |
| **ChainLinks** | Produtos SaaS | Next.js, TypeScript, React, PostgreSQL, Prisma, Supabase | [GitHub](https://github.com/einelucas/chainlinks) |
| **Mini ERP** | Sistemas Corporativos | Node.js, Express, PostgreSQL, Prisma | [Demo](https://mini-erp-henna.vercel.app/) |

> O projeto **Industrial Maintenance Intelligence** (Next.js, TypeScript, Python, FastAPI, PostgreSQL, Prisma, scikit-learn) tem repositório privado e foi mantido fora da galeria até que exista uma imagem sanitizada e autorizada para divulgação.

## Funcionalidades

- Layout responsivo
- Sidebar expansível em dispositivos móveis
- Navegação entre seções com JavaScript
- Filtro de projetos por categoria, com suporte a projetos pertencentes a mais de uma categoria (`data-categories`) e valores de filtro dedicados (`data-filter-value`)
- Modal para visualizar depoimentos
- Galeria com imagens e links externos
- Validação básica do formulário de contato
- Componentes visuais com Ionicons e Google Fonts

## Tecnologias

- HTML5 semântico
- CSS3 com variáveis, media queries, animações e layout responsivo
- JavaScript puro para interações e filtros
- Ionicons para os ícones gerais da interface
- [Iconify](https://iconify.design/) (API de SVG, sem build) para os logos das tecnologias na aba Experiência
- Google Fonts
- Deploy estático no Vercel

## Estrutura

```text
portfolio/
├── index.html
└── assets/
    ├── css/
    │   └── style.css
    ├── images/                          # Perfil, projetos e artigos
    │   └── project-preview-pending.svg  # Placeholder para projetos sem captura real ainda
    └── js/
        └── script.js        # Navegação, filtros e modais
```

## Como executar

```bash
git clone https://github.com/einelucas/portfolio.git
cd portfolio
```

Como o projeto é estático, abra `index.html` diretamente no navegador ou utilize um servidor local:

```bash
npx serve .
```

Também é possível usar a extensão **Live Server** no VS Code.

## Como personalizar

- Conteúdo e links: `index.html`
- Cores, espaçamentos e responsividade: `assets/css/style.css`
- Navegação, filtros e depoimentos: `assets/js/script.js`
- Imagens: `assets/images/`

## Créditos

A estrutura visual teve como base o template de portfólio/vCard de **codewithsadee** e foi adaptada com conteúdo, seções, projetos e identidade próprios.
