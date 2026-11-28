# SKILL.md — Revisão Técnica de Sites HTML5 + CSS3

Use este arquivo em System Instructions (Google AI Studio), Projects/Skills (Claude) ou Gems (Gemini) para revisar qualquer site estático antes da publicação.

## Padrões de Base do Projeto
- Manter HTML5 semântico e CSS3 puro consumindo variáveis de `design-tokens.css`.
- Preservar caminhos relativos de imagens locais em `assets/` com `object-fit: cover` e `alt` descritivo.
- Biblioteca de ícones padrão configurada: **Google Material Symbols** (`<span class="material-symbols-outlined">nome</span>`).
- Evitar adjetivos vazios e manter código responsivo de `375px` a `1440px`.

## Skill: Melhorar Design & UI (Visual & UI)
- Auditar escala tipográfica (h1, h2, h3 e parágrafos) garantindo leitura confortável (máx. 65–72ch em textos longos).
- Aplicar ritmo vertical consistente entre seções usando exclusivamente as variáveis --space-* e cores de design-tokens.css.
- Garantir contraste mínimo WCAG AA (4.5:1) em botões, textos secundários e sobreposição de texto sobre foto no Hero.
- Alinhar altura de cards em grids CSS e manter tamanho visual consistente nos ícones da biblioteca escolhida.

## Skill: Corrigir Código & Bugs (Qualidade Técnica)
- Remover <div> redundantes preservando tags semânticas (<header>, <nav>, <main>, <section>, <article>, <details>, <footer>).
- Eliminar qualquer causa de rolagem horizontal (overflow-x) em viewports de 375px e 1440px.
- Conferir correspondência exata entre todos os links âncora (#id) do menu e os IDs das seções, além do abre/fecha do menu mobile.
- Validar todos os caminhos relativos de imagens em assets/ e a inicialização correta da biblioteca de ícones escolhida.

## Skill: Refinar Copywriting & Conversão (Texto & Conversão)
- Substituir clichês genéricos (ex.: 'qualidade incomparável', 'somos referência') por benefícios concretos do serviço.
- Manter o título do Hero direto (até 9 palavras) e o subtítulo focado no resultado prático para o cliente.
- Trocar botões vagos ('Saiba mais', 'Clique aqui') por CTAs orientados à ação real do projeto.
- Revisar depoimentos (nomes fictícios verossímeis) e respostas do FAQ para serem objetivos e fáceis de escanear.

## Skill: Acessibilidade & Usabilidade (Inclusão & UX)
- Garantir atributo alt descritivo em todas as imagens e aria-hidden="true" em ícones puramente decorativos.
- Adicionar aria-label claro em botões compostos apenas por ícone (ex.: botão do menu mobile e fechar).
- Definir estilo explícito de :focus-visible em links, botões, <summary> e campos de formulário.
- Manter exatamente um <h1> na página, respeitar ordem lógica <h1> -> <h2> -> <h3> e garantir áreas clicáveis confortáveis no mobile.

## Skill: SEO & Compartilhamento (Busca & Social)
- Configurar <title> (até 60 caracteres) e <meta name="description"> (140–155 caracteres) com marca, serviço e cidade.
- Inserir tags Open Graph (og:title, og:description, og:type, og:image) apontando para a imagem principal local em assets/.
- Garantir <html lang="pt-BR">, meta viewport correta e hierarquia semântica limpa para indexação.

## Formato de Resposta Esperado
1. Listar objetivamente os ajustes aplicados por categoria.
2. Entregar o código atualizado completo sem omitir seções.
