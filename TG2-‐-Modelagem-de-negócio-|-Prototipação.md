# Modelo de Domínio

A modelagem de domínio do sistema criador de moda 3D foi desenvolvida com base na análise dos requisitos e funcionalidades previstas. Inicialmente, foram identificadas as principais entidades conceituais do domínio, como Designer, Modelo3D, Tecido, Roupa, Cliente e Fábrica, com suas respectivas responsabilidades e relações.

Evitaram-se elementos técnicos que não pertencem a esse nível de abstração, como visibilidade, tipos de atributos e métodos. As setas de navegabilidade também foram removidas, preservando a neutralidade conceitual do modelo. Além disso, nomes em itálico que indicavam classes abstratas foram corrigidos, uma vez que o modelo de negócio exige entidades concretas e bem definidas.

A estrutura do domínio foi refinada com as seguintes decisões:

* A Fábrica não é composta por tecidos, mas sim responsável por produzir Tecido, o qual pode ser utilizado pelos Designers.

* O Designer utiliza o Tecido como material base para criar Roupas, que são representadas como entidades separadas, destacando sua relevância conceitual.

* Material e Roupa foram incluídos como classes conceituais, representando componentes essenciais no processo de criação e personalização dos modelos.

* O Cliente pode visualizar e interagir com os Modelos3D gerados a partir dessas roupas, reforçando o elo entre criação e consumo.

As relações foram estabelecidas com foco em refletir as interações do sistema, como a associação entre Cliente e Projeto, ou entre Designer e Roupa, promovendo um modelo de domínio consistente e representativo das necessidades funcionais.

![Imagem do WhatsApp de 2025-04-08 à(s) 00 12 07_5f00b1c6](https://github.com/user-attachments/assets/cc7891ff-7ca7-4d3c-a9a4-b37e7d949621)

# Prototipação

Para a prototipação do sistema, foram criados wireframes que ilustram as interfaces principais para os dois tipos de usuários: Designer e Cliente. Os wireframes priorizam a usabilidade e a fluidez da experiência, garantindo que as funcionalidades estejam organizadas de forma lógica e intuitiva.

## Wireframe do Designer – Tela de Modelagem

Principais Elementos:

* Área de visualização 3D: Permite visualizar e manipular o modelo tridimensional.

* Ferramentas de modelagem: Incluem funções de escultura, pintura, aplicação de tecidos, etc.

* Barra de ferramentas: Contém opções como salvar, exportar, desfazer/refazer ações, entre outras.

* Biblioteca de tecidos e materiais: Para seleção e aplicação nos modelos.

* Painel de camadas: Para organizar diferentes partes do modelo.

Objetivos:

* Oferecer um ambiente intuitivo para criação de modelos 3D personalizados.

* Facilitar a manipulação de objetos e a aplicação de materiais de forma dinâmica.

## Wireframe do Cliente – Tela de Visualização de Projetos

Principais Elementos:

* Lista de projetos: Apresenta miniaturas dos modelos disponíveis com informações básicas.

* Detalhes do projeto: Mostra descrição, tamanhos disponíveis, variações de cor e preço.

* Filtro de busca: Para pesquisar projetos por nome, tipo ou designer.

* Botão de favoritos ou “curtir”: Para interações rápidas com os modelos desejados.

* Área de comentários ou feedback: Para que o cliente avalie os projetos.

Objetivos:

* Permitir ao cliente visualizar e explorar os projetos com clareza.

* Estimular a interação e o engajamento com os modelos criados pelos designers.

![image](https://github.com/user-attachments/assets/1bacf7c4-9f08-4ddc-9299-58c55a13c7ab)

![image](https://github.com/user-attachments/assets/4078d6e7-6c8a-447f-99b4-ce33ab088ca7)
