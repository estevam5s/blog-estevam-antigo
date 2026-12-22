---
title: "Como começar com o Geeky Hugo"
description: "Parabéns por escolher o tema perfeito para o seu blog! Siga estas instruções claras para configurá-lo rapidamente com o tema Geeky."
image: "images/post/how-to-use-geeky.jpeg"
date: 2023-01-24T18:19:25+06:00
categories: ["tutorial"]
tags: ["docs"]
type: "featured" # available types: [featured/regular]
draft: false
sitemapExclude: false
---

Parabéns por encontrar o tema perfeito para o seu blog. Você tem ótimo gosto, com certeza! Este guia vai te ajudar a colocar seu blog no ar com o tema Geeky em pouco tempo.

#### Vamos Começar

Primeiro, se ainda não o fez, você precisará instalar a linguagem de programação [Go](https://go.dev/doc/install). O Hugo é construído com Go, portanto é essencial tê-lo instalado antes de usar o Hugo.

Em seguida, instale o [hugo](https://gohugo.io/installation/)

- **Mac**
```Bash
brew install hugo
```
ou

```Bash
sudo port install hugo
```


- **Windows**
```Bash
choco install hugo-extended
```

- **Linux**
```Bash
sudo apt install hugo
```

Se encontrar problemas, consulte a [documentação oficial de instalação do Hugo](https://gohugo.io/installation/) para mais detalhes.

Em seguida, você precisará de um editor de texto. Pessoalmente uso o VSCode, mas qualquer editor serve — neovim, nano, notepad, etc. Tenha também um terminal disponível.

<br>

Clone o repositório geeky.
Abra o terminal e execute o seguinte comando:
```Bash
 $ git clone git@github.com:statichunt/geeky-hugo.git
```

Após clonar, navegue para o repositório recém-clonado com:
```Bash
 $ cd geeky-hugo
```
<br>

Se ainda não tem o [vscode](https://code.visualstudio.com/download), recomendo baixá-lo. Ele vai simplificar o gerenciamento deste diretório. Porém, se já usa outro editor, as instruções fornecidas se aplicam a qualquer editor.

Abra a pasta no vscode ou no editor de sua preferência:
```Bash
 $ code .
```
Você verá várias pastas. Não se preocupe, vamos ajustar apenas algumas delas.

{{< image src="images/post/post-1/pic1.png" caption="captura de tela 1" alt="alter-text" height="" width="" position="center" command="fill" option="q100" class="img-fluid" title="image title" webp="false" >}}

Procure a pasta chamada `exampleSite`. É aqui que você personalizará seu blog. Mas antes, vamos dar uma olhada no arquivo `config.toml` no diretório raiz.

Neste arquivo, você pode fazer algumas alterações para personalizar a aparência do seu blog. Por exemplo, pode alterar a cor principal do tema substituindo o valor em `color_primary`. Também pode atualizar outras opções, como tamanho da fonte.

```toml
    ######################### variáveis do site ##############################
    # personalize sua cor e fonte aqui.
    [params.variables]
    color_primary = "#2ba283"
    body_color = "#FFF"
    text_color = "#555"
    text_dark = "#222"
    text_light = "#999"
    border_color = "#E1E1E1"
    black = "#000"
    white = "#FFF"
    light = "#f2f2f2"

    # variáveis de fonte
    # tamanho base da fonte para todo o site
    font_size = "15px" # padrão é 16px


```

Agora navegue para a pasta `exampleSite`:
```Bash
 $ cd exampleSite
```

Se tudo estiver configurado corretamente, este comando deve funcionar:
```Bash
$ hugo server --themesDir ../..
```
<br>

Ótimo! Agora você pode acessar o site em: `http://localhost:1313/geeky-hugo/`

<br>

{{< image src="images/post/post-1/pic2.png" caption="captura de tela 2" alt="alter-text" height="" width="" position="center" command="fill" option="q100" class="img-fluid" title="image title" webp="false" >}}


<br>

O site ainda não está pronto para produção. Ainda há algumas configurações a fazer.

As pastas `assets`, `config` e `content` são as que mais vamos trabalhar. Aqui está um breve resumo de cada uma:

{{< image src="images/post/post-1/pic3.png" caption="captura de tela 3" alt="alter-text" height="" width="" position="center" command="fill" option="q100" class="img-fluid" title="image title" webp="false" >}}

#### Assets
Esta pasta contém todos os arquivos estáticos do seu blog. O que mais importa aqui são as imagens — é onde você armazena todas elas, incluindo o banner do blog:

{{< image src="images/post/post-1/pic4.png" caption="captura de tela 4" alt="alter-text" height="" width="" position="center" command="fill" option="q100" class="img-fluid" title="image title" webp="false" >}}

#### Config

Como o nome sugere, aqui faremos algumas configurações para deixar seu blog pronto para produção. É bem simples!

{{< image src="images/post/post-1/pic5.png" caption="captura de tela 5" alt="alter-text" height="" width="" position="center" command="fill" option="q100" class="img-fluid" title="image title" webp="false" >}}

Vamos começar com o arquivo `config.toml`:

```toml
########################### configuração padrão ####################
baseURL = "https://demo.statichunt.com/geeky-hugo/"
title = "Geeky | Hugo Personal Blog Template"
theme = "geeky-hugo"
languageName = "Pt"
languageCode = "pt-br"
# paginação de posts
paginate = "6"
# resumo do post
summaryLength = "20"
# google analytics
googleAnalytics = "" # exemplo: UA-123-45
# disqus short name
disqusShortname = "themefisher-template"
# desabilitar idioma
disableLanguages = ["fr"]
```

**Visão Geral da Configuração:**

- **Defina o `baseURL`** com o domínio do seu site:

```toml
baseURL = "https://blog.exemplo.com"
```

Certifique-se de que começa com "https://" ou "http://".

- **Defina o `title`**, que serve como meta title tag. Escolha um título que reflita o conteúdo do seu blog:

```toml
title = "Geeky | Hugo Personal Blog Template"
```

- **Mantenha o tema como especificado**:

```toml
theme = "geeky-hugo"
```

- **Ajuste a paginação** definindo o valor de `paginate`:

```toml
# Paginação de posts
paginate = 6
```

- **Integre Google Analytics e Disqus** para análise e comentários:

  1. **Google Analytics:**
     - Obtenha seu ID de rastreamento do Google Analytics.
     - Atualize a configuração `googleAnalytics`:

```toml
googleAnalytics = "UA-12345678-9" # Substitua pelo seu ID real
```

  2. **Disqus:**
     - Crie uma conta no Disqus e obtenha seu shortname.
     - Atualize a configuração `disqusShortname`:

```toml
# Disqus short name
disqusShortname = "seu-disqus-shortname" # Substitua pelo seu shortname real
```

- **Especifique o idioma principal do site**:

```toml
languageName = "Português"
languageCode = "pt-BR"
disableLanguages = ["fr"]
```

**Próximos Passos:**

- **menus.toml**: Contém todos os menus do blog. Geralmente não precisa ser alterado, a menos que queira remover ou adicionar um menu.
- **module.toml**: Lista todas as dependências do blog. Geralmente não precisa ser modificado.

##### params.toml
Este arquivo é onde faremos a maior parte das configurações.

Para ajustá-lo conforme suas necessidades, siga estas diretrizes:

- **Favicon e Logo**: Especifique os caminhos para o favicon e logo. Para o logo, você também pode definir sua largura. Se o logo estiver ausente, o texto do logo será exibido.

```toml
favicon = "images/favicon.png"
logo = "images/logo.png"
logo_width = "150x"
logo_text = "Geeky"
```

- **Navbar**: Decida se a navbar deve ficar fixada no topo da página.

```toml
navbar_fixed = false
```

- **Metadados OpenGraph / Twitter Card**: Defina a descrição, autor e imagem para SEO.

```toml
description = "Esta é a meta descrição"
author = "Estevam Souza"
image = "images/logo.png"
```

- **Informações de Contato**: Forneça seus dados de contato.

```toml
address = "Brasil"
mobile = "+55 (11) 99999-9999"
email = "contato@estevam.dev"
```

- **Pesquisa**: Ative ou desative o recurso de pesquisa.

```toml
search = true
```

- **Títulos e Conteúdos Relacionados a Posts**: Personalize os títulos e botões das seções relacionadas a posts.

```toml
categories_title = "Categorias do Blog"
posts_title = "Destaques"
featured_post_title = "Post em Destaque"
recent_post_title = "Post Recente"
read_more_button = "Leia mais"
previous_button = "Anterior"
next_button = "Próximo"
related_posts = "Posts Relacionados"
```

#### Conteúdo

Dentro da pasta `content`, você encontrará a pasta `blog`, onde todos os artigos são armazenados em arquivos Markdown (ex: `post-2.md`, `post-3.md`, etc.). Antes de criar novos artigos, delete os posts anteriores ou atualize-os, pois são apenas demonstrações. Simplesmente crie um novo arquivo `.md`.

O Markdown é uma linguagem de marcação leve para formatação de texto simples. Para saber mais, consulte a [documentação oficial do Hugo](https://gohugo.io/documentation/).

A primeira coisa a adicionar no arquivo `.md` é o front matter. Inicie seu artigo com o seguinte front matter e modifique conforme necessário:

```markdown
---
title: "título do seu post"
description: "meta descrição"
image: "images/post/post-1.png"
date: 2021-01-24T18:19:25+06:00
categories: ["categoria"]
tags: ["tag1", "tag2"]
type: "regular" # tipos disponíveis: [featured/regular]
draft: false
---
```

Após o front matter, você pode começar a escrever seu artigo.

Para arquivos de conteúdo fora da pasta `blog`, como `about.md`, `contact.md`, `privacy-policy.md` e `search.md`, ajuste-os conforme necessário.

Exemplo:
- **Página Sobre** (`about.md`)

Este arquivo cria a seção "Sobre" do seu site, incluindo detalhes sobre você.

```markdown
---
title: "Sobre o Autor"
description: "meta descrição"
image: "images/author.png"
layout: "about"
draft: false

# educação
education:
 enable: true
 title: "Formação Acadêmica"
 ...

# experiência
experience:
 enable: true
 ...
```
Após configurar tudo, seu blog estará pronto para ir ao ar.

Há muito mais que não conseguimos cobrir aqui, mas você encontra mais informações na [documentação do Hugo](https://gohugo.io/documentation/). Boa sorte e bom desenvolvimento!
