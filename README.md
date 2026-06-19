# Navalha Dourada — Barbearia Premium

Landing page de alta conversão para barbearia fictícia, desenvolvida com foco em responsividade, acessibilidade e integração WhatsApp.

[![Live Demo](https://img.shields.io/badge/demo-online-brightgreen)](https://tofariasti.github.io/landing-barbearia/)

## Demo

**Moldura (preview):** [https://tofariasti.github.io/landing-barbearia/](https://tofariasti.github.io/landing-barbearia/)

**Tela cheia:** [https://tofariasti.github.io/landing-barbearia/site/](https://tofariasti.github.io/landing-barbearia/site/)

## Screenshots

### Desktop (1280px)
![Desktop view](screenshots/desktop.png)

### Tablet (768px)
![Tablet view](screenshots/tablet.png)

### Mobile (390px)
![Mobile view](screenshots/mobile.png)

## Funcionalidades

- Design responsivo (mobile-first) com identidade premium preto e dourado
- Integração WhatsApp com formulário estruturado para agendamento
- Animações ao scroll (AOS) + partículas, contadores e hover effects
- Acessibilidade WCAG 2.1 AA (skip link, ARIA, foco visível, reduced motion)
- SEO básico (meta description, HTML semântico)
- Botão flutuante WhatsApp com pulse
- FAQ accordion interativo
- Galeria de trabalhos com lazy loading
- Moldura iframe com preview desktop/tablet/mobile

## Seções

1. **Hero** — Headline, CTAs, estatísticas animadas e imagem impactante
2. **Serviços** — 6 serviços com preços e links para agendamento
3. **Como funciona** — 3 passos do agendamento à experiência
4. **Galeria** — 8 fotos de cortes, barbas e ambiente
5. **Preços** — 3 pacotes com destaque no combo
6. **Equipe** — 3 barbeiros com especialidades
7. **Depoimentos** — 3 avaliações com estrelas
8. **CTA** — Seção de conversão intermediária
9. **FAQ** — Horários, pagamento, cancelamento e primeira visita
10. **Contato** — Formulário WhatsApp para agendamento
11. **Footer** — Endereço, horários, redes e créditos

## Tecnologias

- HTML5 semântico
- CSS3 (Flexbox/Grid, custom properties)
- JavaScript vanilla (ES6+)
- AOS (Animate On Scroll) v2.3.4
- Font Awesome 6.4
- Google Fonts (Bebas Neue + Inter)

## Testes de Responsividade

| Dispositivo | Resolução | Status |
|-------------|-----------|--------|
| iPhone SE | 375×667 | ✅ |
| iPhone 12 Pro | 390×844 | ✅ |
| iPhone 14 Pro Max | 428×926 | ✅ |
| iPad | 768×1024 | ✅ |
| iPad Pro | 1024×1366 | ✅ |
| Desktop HD | 1280×720 | ✅ |
| Desktop FHD | 1920×1080 | ✅ |

## Acessibilidade

- Semântica HTML5 adequada (`header`, `nav`, `main`, `section`, `footer`)
- Atributos ARIA quando necessário (`aria-expanded`, `aria-label`)
- Contraste WCAG AA (texto dourado sobre fundo escuro validado)
- Navegação por teclado (Escape fecha menu)
- Focus states visíveis em todos os interativos
- Alt text em imagens
- Labels associados a inputs
- Font-size mínimo 16px no mobile
- Skip link para conteúdo principal
- Respeita `prefers-reduced-motion`

## Como usar

```bash
git clone https://github.com/tofariasti/landing-barbearia.git
cd landing-barbearia
# Abrir index.html no navegador (preview com moldura iframe)
# Ou abrir site/index.html para tela cheia
python3 -m http.server 8080
```

## Personalização

1. **WhatsApp:** altere `WHATSAPP_NUMBER` em `site/assets/js/main.js`
2. **Cores:** edite as variáveis CSS em `:root` no `site/assets/css/style.css`
3. **Textos e serviços:** edite `site/index.html`

## Estrutura

```
barbearia/
├── index.html              # Preview shell (moldura iframe)
├── assets/css/preview.css
├── assets/js/preview.js
├── site/
│   ├── index.html          # Landing page
│   └── assets/
│       ├── css/style.css
│       └── js/main.js
├── screenshots/
├── scripts/capture-screenshots.mjs
├── .github/workflows/deploy.yml
└── README.md
```

## Autor

**Tiago O. de Farias** — [Farias Digital](https://fariasdigital.com.br/)

- GitHub: [@tofariasti](https://github.com/tofariasti)
- WhatsApp: [(51) 99121-3724](https://wa.me/5551991213724)

---

<p align="center">
  <a href="https://tofariasti.github.io/landing-barbearia/">🌐 Demo Online</a> ·
  <a href="https://fariasdigital.com.br/">🏢 Site Comercial</a>
</p>
