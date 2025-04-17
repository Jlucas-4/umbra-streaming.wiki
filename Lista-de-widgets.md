# WIDGETS

# **MaterialApp – Estrutura base do aplicativo.**

Parâmetros:

home – Define o widget principal do app. 

title – Define o título do app. 

theme – Define o tema visual (cores, fontes, etc.).

# **Scaffold – Estrutura da tela que organiza AppBar e Body.**

Parâmetros:

appBar – Define a barra superior da tela. 

body – Conteúdo principal da tela. 

floatingActionButton – Botão flutuante de ação rápida.

# **AppBar – Barra superior que contém o ícone e a cor principal.**

Parâmetros:

title – Define o título exibido na barra. 

backgroundColor – Cor de fundo da barra. 

actions – Ícones/botões à direita do título.

# **Center – Centraliza o conteúdo (usado na tela de entrada).**

Parâmetros:

child – O widget filho que será centralizado.

# **Column – Organiza os elementos verticalmente.**

Parâmetros:

children – Lista de widgets dispostos verticalmente.

mainAxisAlignment – Alinhamento vertical dos filhos.

crossAxisAlignment – Alinhamento horizontal dos filhos.

# **Text – Exibe títulos e descrições como "Movies", "Diretores da Semana", "SLASHER".**

Parâmetros:

data – O texto que será exibido.

style – Define a aparência do texto (fonte, cor, tamanho etc.).

textAlign – Alinhamento do texto (esquerda, centro, direita).

# **ElevatedButton – Botão "ENTRAR" na tela de entrada.**

Parâmetros:

onPressed – Função executada ao pressionar o botão.

child – Conteúdo dentro do botão (normalmente um Text).

style – Personalização visual (cores, bordas, etc.).

# **TextField – Campo de busca com ícone de lupa.**

Parâmetros:

controller – Controla o texto digitado (útil para ler ou limpar).

decoration – Personaliza aparência (label, hint, ícones, etc.).

onChanged – Função chamada quando o texto muda.

# **Image (AssetImage) – Exibe os pôsteres dos filmes e fotos dos diretores.**

Parâmetros:

image – Define a imagem a ser exibida (ex: AssetImage('caminho.png')).

width – Largura da imagem.

height – Altura da imagem.

# **ListTile – Exibe informações de um filme ou pessoa, com título, subtítulo e imagem.**

Parâmetros:

title – Texto principal.

subtitle – Texto complementar.

leading – Ícone ou imagem à esquerda.

# **SingleChildScrollView – Usado para rolagem de conteúdo, inclusive horizontal.**

Parâmetros:

child – Widget único com rolagem.

scrollDirection – Direção da rolagem (vertical ou horizontal).

padding – Espaçamento interno.

# **ListView.builder – Gera listas roláveis dinamicamente, usado também para carrosséis.**

Parâmetros:

itemCount – Quantidade de itens a serem exibidos.

itemBuilder – Função que constrói cada item da lista.

scrollDirection – Direção da rolagem (vertical ou horizontal).