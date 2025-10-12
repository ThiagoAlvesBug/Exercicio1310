- Uma pagina HTML para cada tela do PDF (13 no total).

- Um único arquivo styles.css, com variáveis para cores e espaçamento.

- Usar CSS moderno, com Grid e Flexbox para compor o Layout.

- Imagens e placeholders em uma pasta Assets/.

- Arquivo README.md com:
{ Listagem de telas implementadas }
{ Decisões de Layout }
{ Breakpoints utilizados }
{ Observações de acessibilidade }

- Entrega deverá ser feita via GitHub, com repositório público.

Obrigatório:

- Usar Header, Nav, Main, Section, Article, Aside, Footer.

- Fazer uso de hierarquia nos títulos, com h1, h2, h3...

- Usar Grid ou Flexbox. (NÃO USAR TABELAS PARA LAYOUT)

- Estados de interação visíveis: :hover, :focus, :disabled, :active.

- Uso no CSS:
:root {
 --space-xs: 0.25rem;
 --space-sm: 0.5rem;
 --space-md: 1rem;
 --space-lg: 1.5rem;
 --space-xl: 2rem;
}
.section {
 padding: var(--space-lg);
 margin-bottom: var(--space-xl);
}