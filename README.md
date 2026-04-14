# AngelsHostels

## Preview
![Preview do Site](images/img.png)

## Descrição
AngelsHostels é um site responsivo para uma empresa de hospedagens, apresentando diferentes tipos de acomodações como hostels, chalés, opções familiares e românticas. O site inclui um banner hero, seções de serviços, tipos de hospedagem e um footer com informações de copyright.

## Tecnologias Utilizadas
- **HTML5**: Estrutura do site.
- **CSS3**: Estilização responsiva, incluindo media queries para diferentes tamanhos de tela.
- **Icomoon**: Ícones personalizados para os serviços.
- **Google Fonts**: Fontes Oxygen e Roboto para tipografia.

## Estrutura do Projeto
```
/
├── index.html                 # Arquivo principal do site
├── assets/
│   ├── icomoon-icon/          # Ícones Icomoon (versão icon font)
│   │   ├── style.css          # CSS dos ícones
│   │   ├── fonts/             # Arquivos de fonte dos ícones
│   │   └── demo-files/        # Arquivos de demonstração
│   └── icomoon-svg/           # Ícones Icomoon (versão SVG)
│       ├── style.css          # CSS dos ícones SVG
│       ├── PNG/               # Ícones em PNG
│       ├── SVG/               # Ícones em SVG
│       └── demo-files/        # Arquivos de demonstração
├── css/
│   ├── main.css               # Estilos principais do site
│   └── normalize.css          # CSS de reset/normalização
└── images/                    # Imagens do site (logo, banners, etc.)
```

## Como Executar
1. Clone ou baixe o repositório.
2. Abra o arquivo `index.html` em um navegador web moderno (Chrome, Firefox, Safari, etc.).
3. O site é totalmente estático e não requer servidor ou dependências adicionais.

## Funcionalidades
- **Navegação Responsiva**: Menu de navegação que se adapta a dispositivos móveis e desktop.
- **Banner Hero**: Seção principal com título, subtítulo e botão de chamada para ação, com fundo responsivo.
- **Seções de Serviços**: Apresenta hospedagem, localização, restaurantes e contato com ícones.
- **Tipos de Hospedagem**: Mostra diferentes categorias (Hostel, Chalé, Familiar, Romântico) com imagens e descrições.
- **Footer**: Informações de copyright e texto adicional.

## Responsividade
O site utiliza CSS Grid e Flexbox para layout responsivo, com breakpoints em:
- Mobile: até 48.75em (aprox. 780px)
- Tablet: 48.75em a 74em (aprox. 780px a 1184px)
- Desktop: acima de 74em

## Personalização
- As cores são definidas via variáveis CSS (ex.: `--primary-color: #612674`).
- Ícones podem ser personalizados através do Icomoon.
- Imagens estão na pasta `images/` e podem ser substituídas.

## Autor
Este projeto foi desenvolvido por Leandro Esser Falcão, Desenvolvedor Front-end.

- **GitHub**: https://github.com/Fxlcao
- **LinkedIn**: https://www.linkedin.com/in/leandro-esser-falcao-890590168

## Licença
Este projeto é para fins educacionais. Verifique as licenças dos recursos externos (Google Fonts, Icomoon, imagens).