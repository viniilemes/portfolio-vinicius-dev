# Port-Java

Portfólio pessoal desenvolvido em HTML, CSS e JavaScript para apresentar o perfil profissional de **Vinícius Lemes dos Santos**, com foco em **Backend Java** e sistemas corporativos.

## Visão geral

A página é uma landing page de portfólio com:

- seção hero com posicionamento profissional
- competências técnicas (Java 21, Spring Boot, PostgreSQL, Docker etc.)
- vitrine de projetos de negócio
- formação e diferenciais
- área de contato com e-mail, telefone, LinkedIn e GitHub
- animação de entrada com `IntersectionObserver`

## Tecnologias utilizadas

- HTML5
- CSS3
- JavaScript (Vanilla)
- Google Fonts (Inter)

## Estrutura do projeto

```text
Port-Java/
├─ index.html   # Estrutura da página
├─ styles.css   # Estilos, layout responsivo e efeitos visuais
└─ script.js    # Animações de revelação ao rolar
```

## Como executar localmente

Como é um projeto estático, você pode abrir de duas formas:

1. **Direto no navegador**
   - Abra o arquivo `index.html`.

2. **Com servidor local (recomendado)**
   - Se usar VS Code, rode com a extensão Live Server.
   - Ou use um servidor simples, por exemplo:

```bash
# Python 3
python -m http.server 5500
```

Depois, acesse `http://localhost:5500`.

## Personalização rápida

- Conteúdo principal: edite os textos em `index.html`
- Cores e tema visual: altere variáveis CSS em `:root` em `styles.css`
- Comportamento de animação: ajuste `threshold` e classes em `script.js`

## Contato

- E-mail: `vi.lemes86l@gmail.com`
- LinkedIn: <https://linkedin.com/in/vinicius-lemes-dev>
- GitHub: <https://github.com/viniilemes>

## Licença

Este projeto está sem licença definida no momento. Se desejar, adicione uma licença (ex.: MIT) ao repositório.
