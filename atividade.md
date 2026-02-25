# Atividade Prática: Criando uma Página Web Responsiva

## Objetivo da Atividade
Você deverá criar uma página web responsiva que faça uso de Flexbox, Grid Layout, formulários e media queries. A página deve se adaptar perfeitamente a dispositivos desktop e mobile.

## Tempo Estimado
2 horas

## Descrição da Página
Você criará uma página de perfil pessoal/profissional com as seguintes seções:
1. Cabeçalho com menu de navegação
2. Seção de apresentação com foto e descrição
3. Seção de habilidades/competências
4. Formulário de contato
5. Rodapé com informações e redes sociais

## Requisitos Técnicos

### 1. Estrutura HTML
- Use HTML5 semântico (header, section, main, footer)
- Inclua metatags viewport para responsividade
- Adicione links para Google Fonts (fonte Roboto) e Font Awesome (ícones)
    - Use essa versão para o Font Awesome: https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css
- A largura máxima do conteúdo é 1200px
### 2. Layout e Design
- **Cabeçalho**: 
  - Deve usar Flexbox para alinhar logo e menu
  - Deve ter fundo escuro (#2c3e50) e texto claro
  - Menu deve ter links para as seções da página
  - Deve ser fixo no topo ao rolar

- **Seção de Apresentação**:
  - Deve usar Grid Layout com duas colunas (imagem e texto)
    - A primeira coluna (para a imagem) deve ocupar uma fração do espaço disponível
    - A segunda coluna (para o texto) deve ocupar o dobro do espaço da primeira coluna
    - Essa proporção deve ser mantida em dispositivos desktop, criando um visual equilibrado onde o texto tem mais destaque que a imagem
  - Imagem de perfil deve ser circular com sombra
  - Texto deve incluir um título e dois parágrafos

- **Seção de Habilidades**:
  - Deve usar Grid Layout com três colunas (em desktop)
  - Cada habilidade deve estar em um card com:
    - Ícone grande centralizado
    - Título da habilidade
    - Descrição breve
  - Cards devem ter efeito hover (levantar levemente e sombra)

- **Formulário de Contato**:
  - Deve usar Flexbox para organizar os campos
  - Campos obrigatórios: Nome, Email, Mensagem
  - Campo opcional: Assunto
  - Cada campo deve ter ícone correspondente
  - Botão de enviar com ícone

- **Rodapé**:
  - Deve usar Flexbox para centralizar conteúdo
  - Deve conter informação de copyright
  - Deve conter ícones de redes sociais

### 3. Responsividade com Media Queries
- **Tablet (até 768px)**:
  - Seção de apresentação deve mudar para uma coluna
  - Seção de habilidades deve ter duas colunas
  - Conteúdo deve centralizar

- **Mobile (até 480px)**:
  - Cabeçalho deve empilhar verticalmente (logo acima do menu)
  - Menu deve empilhar itens verticalmente
  - Seção de habilidades deve ter uma coluna
  - Tamanhos de fonte devem ajustar

### 4. Funcionalidades
- Links de navegação devem rolar suavemente até as seções
- Todos os links e elementos interativos devem ter estados hover
- Os campos do formulário devem ser obrigatórios

### 5. Estilização Geral
- Use cores harmoniosas (sugestão: #2c3e50, #3498db, #ecf0f1)
- Adicione sombras sutis para profundidade
- Mantenha consistência visual em toda a página
- Use espaçamento adequado entre elementos
- Garanta boa legibilidade do texto

### 6. Ícones necessários para a atividade:
- Usuário/perfil: fa-user
- Casa/início: fa-home
- Código: fa-code
- E-mail: fa-envelope
- JavaScript: fa-js-square
- Pincel/design: fa-paint-brush
- Etiqueta: fa-tag
- Mensagem: fa-comment
- Avião de papel/enviar: fa-paper-plane
- LinkedIn: fa-linkedin
- GitHub: fa-github
- Instagram: fa-instagram

## Passo a Passo Sugerido

1. **Estrutura Básica (15 min)**:
   - Configure o documento HTML com metatags
   - Adicione links para fontes e ícones
   - Crie a estrutura semântica básica

2. **Cabeçalho com Flexbox (15 min)**:
   - Estilize o cabeçalho com cores e posicionamento
   - Use Flexbox para alinhar logo e menu
   - Adicione os links de navegação

3. **Seção de Apresentação com Grid (20 min)**:
   - Crie o grid de duas colunas
   - Adicione a imagem de perfil (use um placeholder se necessário)
   - Escreva o conteúdo textual

4. **Seção de Habilidades com Grid (20 min)**:
   - Crie o grid de três colunas para os cards
   - Adicione ícones, títulos e descrições
   - Implemente o efeito hover

5. **Formulário com Flexbox (20 min)**:
   - Crie os campos do formulário com labels
   - Use Flexbox para organizar os campos
   - Estilize o botão de enviar

6. **Rodapé com Flexbox (10 min)**:
   - Adicione informações de copyright
   - Insira ícones de redes sociais

7. **Media Queries (15 min)**:
   - Implemente breakpoints para tablet
   - Implemente breakpoints para mobile
   - Teste em diferentes tamanhos de tela

## Dicas Importantes
- Teste constantemente em diferentes tamanhos de tela
- Use o inspector do navegador para debuggar
- Mantenha o código organizado e comentado
- Preste atenção aos detalhes de espaçamento e alinhamento

## Critérios de Avaliação
- Uso correto de Flexbox e Grid Layout
- Formulário funcional com campos obrigatórios
- Layout responsivo com media queries
- Código bem organizado e semântico
- Design consistente e agradável
- Cumprimento do prazo de 2 horas
