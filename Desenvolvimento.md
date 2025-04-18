# PÁGINA INICIAL
Essa página apenas demonstra uma tela com um botão ao centro, que ao clicar vai direto aos filmes, possui uma temática voltada para o terror/ horror, com sua coloração avermelhada

![2622e7a3-f4d7-45d6-9102-4fe3f67039ab](https://github.com/user-attachments/assets/cecfb4a4-fb08-4054-a4dc-99439fbc2ab8)
al

# FILMES
Essa página é apresentada após a página de início, possui diversos tipos de filmes, mas sempre voltados ao tema "Terror", ou seja, clássicos do cinema, filmes "lançamento", dentre outros. Possui um carrossel para passar os filmes, para maior interação, possui um botão que muda entre filmes nacionais e internacionais, para maior quantidade de opções.

![ffaf9017-bdcd-47da-a2ca-6f431cc64fa3](https://github.com/user-attachments/assets/3ad91607-0400-4560-a66a-fb23ea2f089d)

para saber sobre os widgets utilizados acesse esse link:(https://github.com/Jlucas-4/umbra-streaming/wiki/Lista-de-widgets)

# VISUALIZAR FILMES
Sendo apresentada após a seleção de um dos filmes do catálogo. Possui um carrosel no topo da tela com imagens da obra, logo em seguida é possível ver suas categorias e subgeneros. O foco principal da tela é a sinopse estática do filme, que é seguida pela sessão de elenco e produção. Ao fim da página, é possível acessar os sites do Rotten Tomatoes e do IMDB para o usuário visualizar as avaliações sobre a obra.

![0d570e16-8719-414a-aca0-f56567afd4af](https://github.com/user-attachments/assets/19cc8975-470a-4d98-9710-09fe3364421a)

# A HISTÓRIA DO TERROR NACIONAL
Sendo acessada pelo banner na tela de filmes, esta tela possui uma explicação detalhada sobre a história do cenário brasileiro de terror. Ao fim da tela, o usuário pode ver 3 filmes nacionais em destaque.

![68c862bb-ec1c-4ad3-b208-37f5817aa27c](https://github.com/user-attachments/assets/7c719b0d-12d0-449a-8a59-a7ca34ca4356)

# NAVEGAÇÃO EXTERNA
Para a parte de consultas fora do aplicativo, ao fim de cada tela de filme, é possível clicar no simbolo do IMDB ou Rotten Tomatoes para ser direcionado às respectivas páginas do filme que está sendo visualizado no momento.

A funcionalidade de navegação externa no Flutter, que possibilita a abertura de recursos fora do aplicativo, como páginas da web, links do WhatsApp, endereços de e-mail ou números telefônicos, é implementada através do pacote url_launcher. Este pacote capacita o aplicativo a interagir com outros aplicativos instalados no dispositivo, como o navegador de internet, o discador telefônico ou o cliente de e-mail.

Para integrar essa funcionalidade, o primeiro passo é declarar o pacote url_launcher no arquivo de configuração pubspec.yaml do projeto Flutter. Posteriormente, é necessário importar o pacote no código Dart utilizando a declaração import 'package:url_launcher/url_launcher.dart';.

A ação de navegar para o recurso externo é realizada através da função launchUrl(), que requer um objeto Uri como parâmetro. Este objeto Uri é criado utilizando o método Uri.parse() e a string da URL desejada, por exemplo, Uri.parse("https://exemplo.com").