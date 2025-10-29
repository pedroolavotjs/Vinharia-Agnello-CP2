# Vinharia-Agnello-CP2#  Vinharia Agnello
  
O site apresenta informações sobre a vinícola, produtos, galeria de fotos e formulário de contato, com efeitos visuais simples aplicados em CSS para melhorar a experiência do usuário.

---

##  Estrutura do Projeto

vinharia-agnello/
├── index.html ← Página inicial
├── README.md ← Documentação do projeto
├── src/
│ ├── assets/
│ │ └── imgs/ ← Imagens do site
│ ├── css/
│ │ ├── style.css ← Estilos básicos
│ │ └── efeitos.css ← Efeitos visuais (Check-Point 02)
│ └── pages/
│ ├── historia.html ← Página sobre a história
│ ├── produtos.html ← Página de produtos
│ ├── galeria.html ← Página de galeria
│ └── contato.html ← Página de contato



---

## 👥 Integrantes

- Pedro Olavo Jung da Silva
RM 567182

---

## 🌐 Link do Site Publicado

[Visualizar site no GitHub Pages] https://github.com/pedroolavotjs/Vinharia-Agnello-CP2.git
---

##  Funcionalidades

- Navegação entre páginas (Início, História, Produtos, Galeria, Contato)  
- Formulário de contato com campos nome, e-mail e mensagem  
- Seção de produtos com cards e tabela de vinhos  
- Galeria de imagens com informações complementares  
- Efeitos visuais simples para melhorar a interatividade e estética do site  

---

##  Efeitos Visuais (Check-Point 02)

O projeto cumpre todos os requisitos do Check-Point 02, utilizando recursos CSS básicos, claros e didáticos:

### Pseudo-classes
- `:hover` → aplicado em botões e links do menu para indicar interatividade.  
- `:focus` → nos campos do formulário para destacar quando estão selecionados.  
- `:nth-child()` → nas linhas da tabela para alternar cores e facilitar leitura.

### Pseudo-elementos
- `::before` → adiciona um emoji 🍷 antes dos títulos (`h2`) das seções.  
- `::after` → adiciona um ponto decorativo “•” após os links do menu.

### Animações
- `@keyframes entradaSimples` → animação para o título principal (`.titulo h1` e `.logo h1`) aparecer suavemente de cima para baixo.

### Transições
- Cards (`.card`) → leve aumento no hover.  
- Imagens (`.img-galeria`, `.img-historia`) → deslocamento suave para cima no hover.  
- Botão enviar (`.btn`) → mudança de cor e leve aumento no hover.

### Transformações
- `scale()` → leve zoom em cards e botão enviar no hover.  
- `translateY()` → movimento suave das imagens da galeria e história no hover.

---

##  Tecnologias Utilizadas

- **HTML5** – Estrutura básica do site  
- **CSS3** – Estilos e efeitos visuais  
- **Git/GitHub** – Versionamento e hospedagem do site  
- **GitHub Pages** – Publicação online do site

---

##  Observações

- Todos os efeitos visuais estão no arquivo `efeitos.css` e importados após o `style.css`.  
- O projeto foi feito de forma **didática e simples**, mas com atenção à organização, clareza e navegação.  
- Atende **100% dos requisitos do Check-Point 02**, incluindo pseudo-classes, pseudo-elementos, animações, transições e transformações.

