# JR. Silva - Portfólio

Portfólio pessoal (`Jr. Silva Dev`), desenvolvido com foco em identidade visual *dark*, tipografia de alto contraste, animações fluidas e apresentação interativa de projetos.

🌐 **Deploy / Produção:** [www.jrsilvadev.com.br](https://www.jrsilvadev.com.br)  
💻 **GitHub:** [github.com/jrsilva-dev](https://github.com/jrsilva-dev)

---

## Preview (Hero)

![Preview do Hero — JR. Silva Portfólio](./imagens/readme-hero-preview.png)

---

## Seções & Funcionalidades

- **Header fixo (`#siteNav`):** logo, navegação por âncoras (*Experiência*, *Tecnologias*, *Projetos*, *Contatos*), botão de contato e menu mobile responsivo com animação via GSAP.
- **Hero (`#top`):** tipografia de fundo em *blend mode*, chamada principal, CTA para projetos, retrato com máscara e efeito *glow*, selo circular em SVG com `textPath`, painel lateral de disponibilidade e **parallax** no mouse + scroll.
- **Sobre Mim (`#sobre`):** apresentação profissional (ADS em andamento, atuação full-stack e automação com Python) e indicadores numéricos (*1+ ano*, *6+ lançamentos*, *ADS*).
- **Stack Técnico (`#tecnologias`):** *marquee* infinito com pausa no hover e grade categorizada (*Frontend*, *Backend*, *Banco de Dados* e *Ferramentas*).
- **Projetos Selecionados (`#projetos`):** cards com **Three.js** (`WebGLRenderer`), textura *placeholder* gerada em `<canvas>` caso a imagem falhe, inclinação 3D no cursor, *grayscale* para colorido no *hover* e pausa automática via `IntersectionObserver`.
- **Conexão & Footer (`#conexao`):** atalhos para E-mail, LinkedIn, WhatsApp e Instagram com cores de marca no *hover*, além de link para GitHub e retorno ao topo.
- **Acessibilidade & Performance:** suporte a `prefers-reduced-motion`, foco visível (`:focus-visible`), `noopener noreferrer` em links externos e *pixel ratio* limitado a `2` no WebGL.

---

## Tecnologias Utilizadas

### Core & Estilos
- **HTML5** (semântica, Open Graph, Twitter Cards e ícones/favicon)
- **CSS3** (variáveis CSS, Grid/Flexbox, *backdrop-filter*, máscaras, *film grain* em SVG e animações)
- **JavaScript (ES6+)**

### Bibliotecas & Fontes
- **GSAP 3.12.5 + ScrollTrigger** — *scroll-reveal*, parallax no Hero, *marquee* e transições do menu mobile
- **Three.js (r128)** — renderização 3D interativa nos cards de projetos
- **Google Fonts** — `Anton`, `Inter` e `JetBrains Mono`

---

## Projetos em Destaque no Portfólio

| Projeto | Tipo | Status | Stack exibida no card |
| :--- | :--- | :--- | :--- |
| **SimplificaCash** | Sistema de Gestão Financeira | Em desenvolvimento | HTML, CSS, JS, Python, PostgreSQL, Docker |
| **Josi Decorações** | Landing Page | Live | HTML, Tailwind CSS, JS |
| **Biimax Contato Oficial** | Link-in-Bio | Live | HTML, CSS, JS |
| **Complexo XP** | Bridge Page | Live | HTML, CSS, JS |
| **Central de Links** | Link-in-Bio | Live | HTML, CSS, JS |

---

## Estrutura de Arquivos

```
.
├── index.html
├── style.css
├── script.js
└── imagens/
    ├── js-logo-portfolio.png
    ├── jrsilva-png.png
    ├── simplificacash-saas.png
    ├── josiDecoracoes.png
    ├── biimax-links.png
    ├── complexo-xp-server.png
    ├── meus-links.png
    ├── readme-hero-preview.png
    └── icons/```
````

---

## Licença & Direitos

© 2026 JR. Silva Dev - Todos os direitos reservados.
