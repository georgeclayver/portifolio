# Portfólio Front-end

Portfólio pessoal desenvolvido como desafio do **Programa Trilhas**, seguindo um protótipo criado no Figma. O site apresenta meu perfil, uma página sobre mim, meus projetos e o acesso aos meus certificados.

🔗 **Site publicado:** [georgeclayver.github.io/portifolio](https://georgeclayver.github.io/portifolio/)


---

## 📄 Páginas

| Página | Arquivo | O que tem |
|---|---|---|
| Início | `index.html` | Foto, nome, descrição e os botões "Sobre mim", "Veja meus projetos" e "Veja meus certificados" |
| Sobre mim | `sobre.html` | Perfil no topo e um texto sobre minha trajetória, interesses e objetivos |
| Projetos | `projetos.html` | Perfil no topo e cards com os projetos, cada um com imagem e links para o site e o código |

Os certificados ficam em uma pasta do Google Drive, acessada pelo botão da página inicial. Os ícones de GitHub e LinkedIn aparecem em todas as páginas.

## 🛠️ Tecnologias e ferramentas

- **HTML5** com tags semânticas (`header`, `main`, `nav`, `section`, `article`)
- **CSS3** com Grid, Flexbox e degradês com `radial-gradient`
- **Figma** como referência visual
- **VS Code** e **Live Server** no desenvolvimento
- **Git e GitHub** para versionamento
- **GitHub Pages** para publicação

## 🧱 Estrutura do projeto

```
portifolio/
├── index.html
├── sobre.html
├── projetos.html
├── style.css
└── img/
    ├── foto.jpeg
    ├── projeto1.jpeg
    └── projeto2.jpeg
```

## 💡 Decisões de projeto

- **Um único `style.css`** compartilhado pelas três páginas, para manter o visual padronizado e facilitar mudanças em um só lugar.
- **Layout responsivo:** os cards ficam em duas colunas no computador e em uma coluna no celular.
- **Ícones em SVG** dentro do próprio HTML, sem depender de arquivos externos ou de internet.
- **Acessibilidade:** texto alternativo (`alt`) nas imagens e `aria-label` nos links de redes sociais.
- **Projetos em andamento** aparecem com uma imagem de manutenção e o texto "Em breve".

## ▶️ Como rodar localmente

1. Clone o repositório:
   ```bash
   git clone https://github.com/georgeclayver/portifolio.git
   ```
2. Abra a pasta no VS Code.
3. Abra o `index.html` no navegador ou use a extensão **Live Server** (botão direito no arquivo > *Open with Live Server*).

Não é preciso instalar nada: o projeto usa apenas HTML e CSS.

## 👤 Autor

**George Clayver Araújo Medeiros**
Desenvolvedor Front-end no Programa Trilhas

- [GitHub](https://github.com/georgeclayver)
- [LinkedIn](https://www.linkedin.com/in/george-clayver-ara%C3%BAjo-medeiros-975b81364)
