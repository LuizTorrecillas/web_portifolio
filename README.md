# Portfólio — Luiz Torrecillas

Site de portfólio pessoal feito do zero com **HTML, CSS e JavaScript puro**, sem frameworks nem bibliotecas. Reúne meus projetos, habilidades, formação e formas de contato, voltado a recrutadores e gestores técnicos que buscam estagiários de TI em Brasília-DF.

O site também é o trabalho da disciplina **Desenvolvimento de Interfaces** do curso de Ciência da Computação do UniCEUB, por isso tem foco em usabilidade e acessibilidade (WCAG).

---

## Seções do site

| Seção | Conteúdo |
|---|---|
| **Hero** | Selo "Disponível para estágio · Brasília-DF", apresentação, foto de perfil e botões para Projetos, Currículo (PDF), GitHub e LinkedIn |
| **Meus projetos** | Cards com status (Em andamento / Concluído), imagem, tags de tecnologia, descrição e link, com filtros por tecnologia e campo de busca |
| **Como eu aprendo** | Texto sobre minha forma de estudar e o que me interessa em computação |
| **Formação** | Carrossel com as instituições de formação: Alura, Oracle e UniCEUB |
| **Minhas habilidades** | Cards de Front-end, Back-end, Banco de Dados e Ferramentas, com as tecnologias em chips |
| **Entre em contato** | Informações de contato (e-mail, LinkedIn, GitHub, localização) e formulário de mensagem |
| **Login** (`login.html`) | Página separada de acesso a uma área restrita, com validação do formulário no navegador |

### Projetos em destaque

- **Sistema de Agendamento para Clínicas** — agenda odontológica em Python orientado a objetos, com camada de repositório e SQLite. *Em andamento.* [Código no GitHub](https://github.com/LuizTorrecillas/projeto_dentista)
- **Sistema de Indicadores e KPIs** — tratamento de dados com Power Query (ETL) e dashboard interativo em Excel. *Concluído.*
- **Modelagem de Dados e Arquitetura** — MER conceitual e lógico, comparação entre relacional e NoSQL e estudo de arquitetura em camadas. *Concluído.*

---

## Funcionalidades (JavaScript)

Todo o comportamento está em `script.js`:

- **Modo claro / escuro** — botão circular no menu alterna a classe `tema-claro` no `<body>` e atualiza o `aria-pressed`.
- **Controle de tamanho da fonte** — botões A+, A- e Tamanho normal ajustam a fonte da raiz entre 12 px e 24 px, para escalar todo o texto sem quebrar o layout.
- **Carrossel de formação** — botões Anterior e Próximo com navegação circular e contador "Imagem X de Y".
- **Filtro e busca de projetos** — os botões de filtro e o campo de pesquisa atuam juntos: um card só aparece se combinar com os dois. O total de projetos encontrados é atualizado na tela.
- **Formulário de contato** — evita o recarregamento da página e exibe uma mensagem de confirmação (o envio real ainda não foi implementado).
- **Formulário de login** — valida campos vazios e senha com no mínimo 6 caracteres, no próprio navegador.

---

## Acessibilidade

- Link **"Pular para o conteúdo principal"**, visível ao receber foco pelo teclado (WCAG 2.4.1)
- **Barra de acessibilidade** para aumentar e diminuir a fonte
- Todos os campos de formulário com `<label>` ligado ao campo por `for`/`id` (WCAG 1.3.1 e 3.3.2)
- `aria-live="polite"` no contador do carrossel, no resultado da busca e nos avisos dos formulários, para que leitores de tela anunciem as mudanças
- `aria-pressed` nos botões de tema e de filtro, informando o estado atual
- `aria-label` no menu de navegação, no grupo de filtros e nos botões que não têm texto visível
- Textos alternativos (`alt`) descritivos em todas as imagens
- Indicador de foco visível em links, botões e campos
- Layout responsivo, com ajustes para telas de até 600 px

---

## Identidade visual: paleta "Caramelo e café"

A paleta usa tons quentes nos dois temas. As cores ficam em variáveis CSS no `:root`, e o tema claro só redefine essas mesmas variáveis em `body.tema-claro`. Assim, nenhum componente precisa de regras separadas para cada tema.

| Variável | Tema escuro | Tema claro |
|---|---|---|
| `--fundo` | `#17120E` | `#FEFAE0` |
| `--fundo-card` | `#261D16` | `#F3EBCB` |
| `--texto` | `#F2E8DA` | `#2E2116` |
| `--texto-secundario` | `#B5A592` | `#6A5A48` |
| `--destaque` | `#D4A373` (caramelo) | `#8B5E34` (café) |
| `--texto-no-destaque` | `#17120E` | `#FFFFFF` |
| `--borda` | `#45382C` | `#DCCFAE` |

Os cantos arredondados também usam variáveis: `--raio` (12 px) nos cards e botões e `--raio-pilula` (999 px) nos filtros e chips.

---

## Estrutura de pastas

```
web_portifolio/
├── index.html        # Página principal
├── login.html        # Página de login
├── style.css         # Estilos, variáveis de tema e responsividade
├── script.js         # Tema, fonte, carrossel, filtros e formulários
└── assets/
    ├── perfil.jpeg                               # Foto de perfil
    ├── Curriculo_LuizTorrecillas_Atualizado.pdf  # Currículo
    ├── sistema_agendamentos.png                  # Imagem do projeto de agendamento
    ├── excel_imagem.png                          # Imagem do projeto de KPIs
    ├── projeto_vendas.xlsx                       # Arquivo do projeto de KPIs
    ├── logo_alura.jpg                            # Logos do carrossel de formação
    ├── logo_oracle.jpg
    └── logo_ceub.jpg
```

---

## Como executar

O site não precisa de instalação nem de build.

```bash
git clone https://github.com/LuizTorrecillas/web_portifolio.git
cd web_portifolio
```

Depois, basta abrir o `index.html` no navegador. Também é possível usar a extensão **Live Server** do VS Code para recarregar a página automaticamente durante o desenvolvimento.

---

## Tecnologias

- **HTML5** semântico
- **CSS3** com variáveis (custom properties), Flexbox e media queries
- **JavaScript** puro (sem frameworks)
- **Git e GitHub** para versionamento

---

## Próximos passos

- [ ] Implementar o envio real do formulário de contato
- [ ] Ligar a página de login a um back-end
- [ ] Salvar a preferência de tema do visitante entre as visitas

---

## Contato

- **E-mail:** [luizhtrm@gmail.com](mailto:luizhtrm@gmail.com)
- **LinkedIn:** [linkedin.com/in/luiz-torrecillas](https://www.linkedin.com/in/luiz-torrecillas/)
- **GitHub:** [github.com/LuizTorrecillas](https://github.com/LuizTorrecillas)
