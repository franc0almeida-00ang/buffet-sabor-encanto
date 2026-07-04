# Buffet Sabor & Encanto

Site institucional de uma página para o Buffet Sabor & Encanto, buffet completo para casamentos, aniversários, eventos corporativos e formaturas, comandado pela chef e fundadora Ana Lúcia Ferreira. Construído em HTML, CSS e JavaScript puros — sem frameworks, sem build tools, sem npm.

## Estrutura

```
buffet-sabor-encanto/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── README.md
```

## Como visualizar

Abra `index.html` diretamente no navegador, ou sirva a pasta com um servidor HTTP simples:

```bash
python3 -m http.server 8420
```

Depois acesse `http://localhost:8420`.

## Seções

- Header fixo com menu mobile (hambúrguer)
- Hero com imagem de fundo e chamadas para ação
- Sobre a chef Ana Lúcia Ferreira, fundadora, com diferenciais da casa
- Serviços (casamentos, aniversários/festas infantis, eventos corporativos, coquetéis/coffee breaks, formaturas)
- Cardápio com abas (Entradas, Pratos Principais, Finger Foods) e destaque para Sobremesas Artesanais (8 sobremesas)
- Depoimentos de clientes
- Avaliações (nota média, eventos realizados, clientes satisfeitos, selo de avaliações)
- Perguntas frequentes em formato accordion
- Contato com formulário de orçamento (nome, telefone, tipo de evento, data, nº de convidados) e botão flutuante de WhatsApp
- Footer com redes sociais

## Tecnologias

- HTML5 semântico, com meta tags de SEO e Open Graph
- CSS3 com variáveis customizadas (paleta dourado/vinho/creme) e layout responsivo (grid/flexbox)
- JavaScript vanilla (IntersectionObserver para scroll reveal e contadores, abas do cardápio, accordion do FAQ — sem dependências)
- Fontes: Google Fonts — Playfair Display (títulos) e Lato (corpo)

## Paleta

| Variável | Cor |
|---|---|
| `--bg` | `#fdf8ef` |
| `--bg-alt` | `#f7ecd8` |
| `--card` | `#ffffff` |
| `--border` | `#ecdfc4` |
| `--text` | `#2e1015` |
| `--text-muted` | `#7a6152` |
| `--accent` (dourado) | `#c8992b` |
| `--wine` (vinho) | `#6d1a2f` |
