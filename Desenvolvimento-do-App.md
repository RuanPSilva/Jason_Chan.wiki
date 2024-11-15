* ##  Aqui está todos os códigos que utilizamos, todos os códigos estão comentados para que ao lermos estendemos a sua funcionalidade


# Tela carregamento
``` javascript
import 'package:flutter/material.dart';

// Importação da página da tela principal (home_screen.dart)
import 'home_screen.dart';

// Função principal que inicializa o aplicativo
void main() {
  runApp(GameApp());
}

// Widget principal do aplicativo
class GameApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false, // Remove o banner de debug no canto superior direito
      home: GameHomeScreen(), // Define a tela inicial como GameHomeScreen
    );
  }
}

// Tela inicial do jogo, mostrada ao abrir o aplicativo
class GameHomeScreen extends StatefulWidget {
  @override
  _GameHomeScreenState createState() => _GameHomeScreenState();
}

// Estado da tela inicial do jogo
class _GameHomeScreenState extends State<GameHomeScreen> {
  @override
  void initState() {
    super.initState();
    // Navega para a tela de personagens (HomeScreen) após 5 segundos
    Future.delayed(Duration(seconds: 5), () {
      Navigator.pushReplacement(
        context,
        MaterialPageRoute(
          builder: (context) => HomeScreen(), // Substitui pela tela de personagens (HomeScreen)
        ),
      );
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Stack(
        children: [
          // Container que exibe a imagem de fundo
          Container(
            decoration: BoxDecoration(
              image: DecorationImage(
                image: NetworkImage(
                  'https://github.com/user-attachments/assets/90943f39-5a5e-46bd-ad0f-5ddb831b0e26',
                ), // URL da imagem de fundo
                fit: BoxFit.cover, // Ajusta a imagem para cobrir toda a tela
              ),
            ),
          ),
          // Conteúdo centralizado sobreposto à imagem de fundo
          Center(
            child: SingleChildScrollView(
              child: Padding(
                padding: const EdgeInsets.all(20.0), // Espaçamento em torno do conteúdo
                child: Column(
                  mainAxisAlignment: MainAxisAlignment.center, // Centraliza verticalmente o conteúdo
                  children: [
                    // Adicione qualquer widget adicional aqui, como texto ou logo
                  ],
                ),
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```
# Tela Aplicativo
``` javascript
import 'package:flutter/material.dart';
import 'package:carousel_slider/carousel_slider.dart';
import 'package:google_nav_bar/google_nav_bar.dart';

// Importações das páginas de biografia e trabalho
import 'bio_screen.dart';
import 'work_screen.dart';

// Widget principal da HomeScreen
class HomeScreen extends StatefulWidget {
  @override
  _HomeScreenState createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  int _selectedIndex = 1; // Índice da aba selecionada na barra de navegação

  // Lista de URLs das imagens a serem exibidas no carrossel
  final List<String> imageUrls = [
    'https://github.com/user-attachments/assets/e16b92e2-84c9-4590-8aec-7c43045fea0b',
    'https://github.com/user-attachments/assets/cc812ece-f6cc-45a6-bffe-3677be9c2cb7',
    'https://github.com/user-attachments/assets/5e7a57f9-df81-4012-9292-433e8da4b440',
    'https://github.com/user-attachments/assets/e3ddb262-1e1c-4327-b7f3-d39b60c743e8',
    'https://github.com/user-attachments/assets/26cd5bb1-05a9-4499-a2a7-36384be7e673',
    'https://github.com/user-attachments/assets/9be32a5b-b1a2-4493-8d7c-168018363000',
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Color(0xff2b2b2b), // Define a cor de fundo da tela
      body: SingleChildScrollView(
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.center, // Centraliza o conteúdo
          children: [
            //
            // Slider de Fotos usando CarouselSlider
            //
            CarouselSlider(
              options: CarouselOptions(
                height: 150, // Altura do slider
                autoPlay: true, // Ativa o autoplay do slider
                viewportFraction: 1.0, // Ocupa toda a largura da tela
                enlargeCenterPage: false, // Não aumenta a imagem central
              ),
              items: imageUrls.map((url) {
                return Builder(
                  builder: (BuildContext context) {
                    return Container(
                      width: MediaQuery.of(context).size.width, // Define a largura do container
                      decoration: BoxDecoration(
                        image: DecorationImage(
                          image: NetworkImage(url), // Carrega a imagem do URL
                          fit: BoxFit.cover, // Ajusta a imagem para cobrir o container
                        ),
                      ),
                    );
                  },
                );
              }).toList(),
            ),

            // Foto de Perfil Circular
            Padding(
              padding: const EdgeInsets.symmetric(vertical: 10.0), // Espaçamento vertical
              child: CircleAvatar(
                radius: 60, // Define o tamanho do avatar
                backgroundImage: NetworkImage(
                  'https://github.com/user-attachments/assets/83e5c377-ddf7-43cb-abbc-a9583b8036ba',
                ), // URL da imagem de perfil
              ),
            ),

            // Nome e Texto de Introdução
            Column(
              children: [
                Text(
                  'Jason Chan', // Nome do artista
                  style: TextStyle(
                    color: Color(0xffffffff), // Cor do texto branco
                    fontSize: 30, // Tamanho da fonte
                    fontWeight: FontWeight.bold, // Texto em negrito
                  ),
                ),
                SizedBox(height: 8), // Espaçamento vertical entre os textos
                Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 16.0), // Espaçamento horizontal
                  child: Text(
                    'Este trabalho tem como objetivo o desenvolvimento de um aplicativo móvel sobre o artista Jason Chan, com foco em sua carreira e nas empresas de jogos pelas quais passou. O projeto foi realizado no contexto de uma disciplina de desenvolvimento de aplicativos móveis, com a finalidade de aprender e aplicar os conceitos do Flutter, explorando os diversos elementos e widgets oferecidos pelo framework.',
                    style: TextStyle(
                      color: Colors.white70, // Cor do texto em branco com opacidade
                      fontSize: 16, // Tamanho da fonte
                    ),
                    textAlign: TextAlign.justify, // Alinha o texto justificadamente
                  ),
                ),
              ],
            ),
          ],
        ),
      ),
      
      // Barra de Navegação Inferior
      bottomNavigationBar: Container(
        color: Color(0xff343334), // Cor do fundo da barra de navegação
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 8.0, vertical: 15), // Define espaçamento
          child: GNav(
            selectedIndex: _selectedIndex, // Define o índice selecionado
            color: Color(0x85000000), // Cor dos ícones inativos
            activeColor: Color(0xffabd904), // Cor dos ícones ativos
            tabBackgroundColor: Color(0x4d5fa90c), // Cor do fundo do ícone ativo
            gap: 8, // Espaçamento entre o ícone e o texto
            onTabChange: (index) {
              setState(() {
                _selectedIndex = index; // Atualiza o índice selecionado
              });
              // Navegação entre as telas com base no índice selecionado
              if (index == 0) {
                Navigator.push(context,
                    MaterialPageRoute(builder: (context) => WorkScreen()));
              } else if (index == 1) {
                Navigator.push(context,
                    MaterialPageRoute(builder: (context) => HomeScreen()));
              } else if (index == 2) {
                Navigator.push(context,
                    MaterialPageRoute(builder: (context) => BioScreen()));
              }
            },
            padding: EdgeInsets.all(8), // Define padding interno para os botões
            tabs: [
              GButton(
                icon: Icons.shield_rounded, // Ícone para a primeira aba (trabalho)
              ),
              GButton(
                icon: Icons.house, // Ícone para a segunda aba (home)
              ),
              GButton(
                icon: Icons.account_circle_rounded, // Ícone para a terceira aba (biografia)
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
# Tela Biografia
``` javascript
import 'package:flutter/material.dart';
import 'package:google_nav_bar/google_nav_bar.dart';

// Importações das páginas
import 'home_screen.dart';
import 'work_screen.dart';

// Classe principal para a tela de biografia
class BioScreen extends StatefulWidget {
  @override
  _BioScreenState createState() => _BioScreenState();
}

// Tela de detalhes de post específico
class MaisInfo extends StatelessWidget {
  final String imageUrl;
  final String description;

  // Construtor que recebe a URL da imagem e a descrição como parâmetros
  MaisInfo({required this.imageUrl, required this.description});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black.withOpacity(0.1), // Cor de fundo
      body: Center(
        child: Card(
          color: Color(0xff2b2b2b), // Cor de fundo do card
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(15), // Bordas arredondadas
          ),
          margin: EdgeInsets.symmetric(horizontal: 20),
          child: Padding(
            padding: const EdgeInsets.all(16.0),
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: [
                // Cabeçalho com foto de perfil e botão de fechar
                Row(
                  mainAxisAlignment: MainAxisAlignment.spaceBetween,
                  children: [
                    Row(
                      children: [
                        SizedBox(width: 20),
                        CircleAvatar(
                          backgroundImage: NetworkImage(
                            'https://github.com/user-attachments/assets/c1417d0f-ca63-418c-9c5f-269d3ceecd8e',
                          ), // Foto de perfil
                          radius: 20,
                        ),
                        SizedBox(width: 10),
                        Text(
                          'Jason Chan',
                          style: TextStyle(
                            color: Colors.white,
                            fontSize: 16,
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                      ],
                    ),
                    IconButton(
                      icon: Icon(Icons.close, color: Color(0xffffffff)),
                      onPressed: () {
                        Navigator.of(context).pop(); // Fecha a tela atual
                      },
                    ),
                  ],
                ),
                SizedBox(height: 10),
                // Imagem principal do post
                ClipRRect(
                  borderRadius: BorderRadius.circular(10), // Bordas arredondadas
                  child: Image.network(
                    imageUrl,
                    height: 200,
                    width: 200,
                    fit: BoxFit.cover,
                  ),
                ),
                SizedBox(height: 20),
                // Descrição com barra de rolagem
                Container(
                  height: 105, // Limita a altura do container
                  child: SingleChildScrollView(
                    child: Text(
                      description,
                      style: TextStyle(
                        color: Colors.white70,
                        fontSize: 16,
                      ),
                      textAlign: TextAlign.center,
                    ),
                  ),
                ),
                SizedBox(height: 20),
              ],
            ),
          ),
        ),
      ),
    );
  }
}

// Estado para a tela de biografia
class _BioScreenState extends State<BioScreen> {
  int _selectedIndex = 2; // Índice da aba selecionada

  // Lista de posts com URL de imagens e descrições
  final List<Map<String, String>> items = [
    {
      'imageUrl':
          'https://github.com/user-attachments/assets/ac34464e-a350-4f97-958c-aec115e0ed25',
      'description':
          'Introdução: Conheça Jason Chan, um dos ilustradores digitais mais celebrados da atualidade!',
    },
    // Adicione outros posts aqui...
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Color(0xff2b2b2b), // Cor de fundo
      body: SingleChildScrollView(
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.center,
          children: [
            // Banner superior com imagem de fundo
            Stack(
              clipBehavior: Clip.hardEdge,
              fit: StackFit.loose,
              children: [
                Positioned.fill(
                  child: Container(
                    height: 250,
                    decoration: BoxDecoration(
                      image: DecorationImage(
                        image: NetworkImage(
                          'https://github.com/user-attachments/assets/837ee8c8-e66b-4f9b-a248-ef6fbae29a13',
                        ),
                        fit: BoxFit.cover,
                      ),
                    ),
                  ),
                ),
                Container(
                  width: double.infinity,
                  height: 150,
                  decoration: BoxDecoration(
                    color: Colors.black.withOpacity(0.0),
                    boxShadow: [
                      BoxShadow(
                        color: Colors.black.withOpacity(0.1),
                        spreadRadius: 5,
                        blurRadius: 15,
                        offset: Offset(0, 4),
                      ),
                    ],
                  ),
                ),
              ],
            ),
            // Área de informações do perfil
            Container(
              decoration: BoxDecoration(
                color: Color(0xff2b2b2b),
              ),
              padding: const EdgeInsets.symmetric(vertical: 15, horizontal: 65),
              child: Column(
                children: [
                  Stack(
                    clipBehavior: Clip.none,
                    alignment: Alignment.topLeft,
                    children: [
                      Positioned(
                        top: -60,
                        left: -15,
                        child: CircleAvatar(
                          radius: 50,
                          backgroundImage: NetworkImage(
                            'https://github.com/user-attachments/assets/c1417d0f-ca63-418c-9c5f-269d3ceecd8e',
                          ),
                        ),
                      ),
                      Padding(
                        padding: const EdgeInsets.only(left: 100),
                        child: Column(
                          crossAxisAlignment: CrossAxisAlignment.start,
                          children: [
                            Text(
                              'Jason Chan',
                              style: TextStyle(
                                color: Color(0xffffffff),
                                fontSize: 24,
                                fontWeight: FontWeight.bold,
                              ),
                            ),
                          ],
                        ),
                      ),
                    ],
                  ),
                ],
              ),
            ),
            SizedBox(height: 10),
            // Biografia curta
            Column(
              children: [
                Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 16.0),
                  child: Text(
                    'Eu desenho coisas para livros e jogos de vídeo👾',
                    style: TextStyle(
                      color: Colors.white70,
                      fontSize: 16,
                    ),
                    textAlign: TextAlign.center,
                  ),
                ),
              ],
            ),
            SizedBox(height: 20),
            // Seção de posts e seguidores
            Padding(
              padding: const EdgeInsets.symmetric(horizontal: 40.0),
              child: Row(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  // Informações sobre posts
                  Expanded(
                    child: Column(
                      children: [
                        Text(
                          'Posts',
                          style: TextStyle(
                            color: Colors.white,
                            fontSize: 16,
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                        SizedBox(height: 4),
                        Text(
                          '201',
                          style: TextStyle(
                            color: Colors.white70,
                            fontSize: 16,
                          ),
                        ),
                      ],
                    ),
                  ),
                  // Divisor
                  Container(
                    height: 40,
                    width: 1,
                    color: Colors.grey,
                  ),
                  // Informações sobre seguidores
                  Expanded(
                    child: Column(
                      children: [
                        Text(
                          'Seguidores',
                          style: TextStyle(
                            color: Colors.white,
                            fontSize: 16,
                            fontWeight: FontWeight.bold,
                          ),
                        ),
                        SizedBox(height: 4),
                        Text(
                          '75,3 Mil',
                          style: TextStyle(
                            color: Colors.white70,
                            fontSize: 16,
                          ),
                        ),
                      ],
                    ),
                  ),
                ],
              ),
            ),
            SizedBox(height: 5),
            // Área de posts
            GridView.builder(
              shrinkWrap: true,
              physics: NeverScrollableScrollPhysics(),
              padding: EdgeInsets.all(16.0),
              gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
                crossAxisCount: 3,
                crossAxisSpacing: 8,
                mainAxisSpacing: 8,
              ),
              itemCount: items.length,
              itemBuilder: (context, index) {
                final item = items[index];
                return GestureDetector(
                  onTap: () {
                    // Ao clicar na imagem, abre a nova tela com detalhes
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => MaisInfo(
                          imageUrl: item['imageUrl']!,
                          description: item['description']!,
                        ),
                      ),
                    );
                  },
                  child: Container(
                    decoration: BoxDecoration(
                      color: Colors.grey[800],
                      borderRadius: BorderRadius.circular(20),
                    ),
                    child: ClipRRect(
                      borderRadius: BorderRadius.circular(20),
                      child: Image.network(
                        item['imageUrl']!,
                        fit: BoxFit.cover,
                        width: double.infinity,
                        height: double.infinity,
                      ),
                    ),
                  ),
                );
              },
            )
          ],
        ),
      ),
      // Barra de navegação inferior
      bottomNavigationBar: Container(
        color: Color(0xff343334),
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 8.0, vertical: 15),
```       
# Tela cartas
``` javascript
import 'package:flutter/material.dart';
import 'package:google_nav_bar/google_nav_bar.dart';

// Importação de outras telas
import 'bio_screen.dart';
import 'home_screen.dart';

// Tela WorkScreen, exibindo uma galeria de imagens com navegação e funcionalidade de carrossel
class WorkScreen extends StatefulWidget {
  @override
  _WorkScreenState createState() => _WorkScreenState();
}

class _WorkScreenState extends State<WorkScreen> {
  int _selectedIndex = 0; // Índice da aba de navegação inferior
  bool showCard = false; // Estado que controla a exibição do carrossel
  int _currentPage = 0; // Índice da página atual no carrossel

  // Lista de URLs para imagens do carrossel
  final List<String> carouselImages = [
    'https://github.com/user-attachments/assets/085f4668-9f99-424e-910c-7c5d03635962',
    'https://github.com/user-attachments/assets/ec97358e-2404-49c6-b5d8-7d9a73874c0d',
    'https://github.com/user-attachments/assets/e4df2134-d22d-4f43-b86b-fd83e6fdbdd1',
    'https://github.com/user-attachments/assets/6a16d363-6b24-46d7-9a68-4a1cbd88f77c',
    'https://github.com/user-attachments/assets/98960b04-d6c6-465e-99b6-6cddf7bd9102',
  ];

  final PageController _pageController = PageController(); // Controlador para o carrossel

  @override
  void dispose() {
    _pageController.dispose(); // Dispose para liberar recursos do controlador
    super.dispose();
  }

  // Função para revelar o card (ativando o carrossel)
  void _revealCard() {
    setState(() {
      showCard = true;
    });
  }

  // Função para avançar para a próxima imagem do carrossel
  void _nextPage() {
    setState(() {
      _currentPage = (_currentPage + 1) % carouselImages.length;
      _pageController.animateToPage(
        _currentPage,
        duration: Duration(milliseconds: 300),
        curve: Curves.easeInOut,
      );
    });
  }

  // Função para voltar para a imagem anterior do carrossel
  void _previousPage() {
    setState(() {
      _currentPage = (_currentPage - 1 + carouselImages.length) % carouselImages.length;
      _pageController.animateToPage(
        _currentPage,
        duration: Duration(milliseconds: 300),
        curve: Curves.easeInOut,
      );
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Stack(
        children: [
          // Imagem de fundo
          Container(
            decoration: BoxDecoration(
              image: DecorationImage(
                image: NetworkImage(
                    'https://github.com/user-attachments/assets/cc0320e4-ad7a-4ae0-a191-7b9ecd6fc907'),
                fit: BoxFit.cover,
              ),
            ),
          ),
          // Exibição da mensagem "Clique na tela" para revelar o carrossel
          if (!showCard)
            Positioned.fill(
              child: GestureDetector(
                onTap: _revealCard,
                child: Center(
                  child: Column(
                    mainAxisSize: MainAxisSize.min,
                    children: [
                      Container(
                        width: MediaQuery.of(context).size.width * 0.8,
                        height: MediaQuery.of(context).size.height * 0.7,
                        child: Image.network(
                          'https://github.com/user-attachments/assets/f460eab1-039d-42bd-aed7-31b9ba1cdf4e',
                          fit: BoxFit.contain, // Ajuste para evitar corte na imagem
                        ),
                      ),
                      Text(
                        'Clique na tela',
                        style: TextStyle(
                          fontSize: 22,
                          color: Colors.white,
                          fontWeight: FontWeight.bold,
                        ),
                        textAlign: TextAlign.center,
                      ),
                    ],
                  ),
                ),
              ),
            ),
          // Exibição do carrossel de imagens após o card ser revelado
          if (showCard)
            Positioned.fill(
              child: PageView.builder(
                controller: _pageController,
                itemCount: carouselImages.length,
                itemBuilder: (context, index) {
                  return Padding(
                    padding: EdgeInsets.symmetric(horizontal: 20.0),
                    child: Image.network(
                      carouselImages[index],
                      fit: BoxFit.fitWidth,
                    ),
                  );
                },
                physics: BouncingScrollPhysics(),
                onPageChanged: (int pageIndex) {
                  setState(() {
                    _currentPage = pageIndex;
                  });
                },
              ),
            ),
          // Botão para voltar à imagem anterior
          if (showCard)
            Positioned(
              bottom: 10,
              left: 30,
              child: Container(
                decoration: BoxDecoration(
                  shape: BoxShape.circle,
                  color: Color(0xff343334).withOpacity(0.5),
                ),
                child: IconButton(
                  icon: Icon(Icons.arrow_back, color: Color(0xffabd904)),
                  onPressed: _previousPage,
                  iconSize: 40,
                  padding: EdgeInsets.all(0),
                  constraints: BoxConstraints(),
                ),
              ),
            ),
          // Botão para avançar à próxima imagem
          if (showCard)
            Positioned(
              bottom: 10,
              right: 30,
              child: Container(
                decoration: BoxDecoration(
                    shape: BoxShape.circle, color: Color(0xff343334)),
                child: IconButton(
                  icon: Icon(Icons.arrow_forward, color: Color(0xffabd904)),
                  onPressed: _nextPage,
                  iconSize: 40,
                  padding: EdgeInsets.all(0),
                  constraints: BoxConstraints(),
                ),
              ),
            ),
        ],
      ),
      // Barra de navegação inferior com botões
      bottomNavigationBar: Container(
        color: Color(0xff343334),
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 8.0, vertical: 15),
          child: GNav(
            selectedIndex: _selectedIndex, // Aba selecionada
            color: Color(0x85000000), // Cor de ícone não selecionado
            activeColor: Color(0xffabd904), // Cor de ícone selecionado
            tabBackgroundColor: Color(0x4d5fa90c), // Cor de fundo da aba ativa
            gap: 8, // Espaço entre ícone e texto
            onTabChange: (index) {
              setState(() {
                _selectedIndex = index;
              });
              // Navegação entre telas conforme o índice
              if (index == 0) {
                Navigator.push(context,
                    MaterialPageRoute(builder: (context) => WorkScreen()));
              } else if (index == 1) {
                Navigator.push(context,
                    MaterialPageRoute(builder: (context) => HomeScreen()));
              } else if (index == 2) {
                Navigator.push(context,
                    MaterialPageRoute(builder: (context) => BioScreen()));
              }
            },
            padding: EdgeInsets.all(8), // Espaçamento interno nos botões
            tabs: [
              GButton(
                icon: Icons.shield_rounded, // Ícone do botão WorkScreen
              ),
              GButton(
                icon: Icons.house, // Ícone do botão HomeScreen
              ),
              GButton(
                icon: Icons.account_circle_rounded, // Ícone do botão BioScreen
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```
