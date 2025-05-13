# Análise dos Padrões GRASP Aplicados

## 1. Controlador (Controller)

Aplicação: A classe ctl (controlador) foi designada como intermediária entre a interface do usuário (telaAplicação) e a lógica de negócios (Projeto).

Benefícios:

- Isola a camada de apresentação das regras de negócio

- Facilita a manutenção e evolução independente das interfaces

- Centraliza o fluxo de controle do caso de uso

- Permite reutilização da lógica para diferentes interfaces (web, mobile, desktop)

## 2. Fabricação (Factory)~

Aplicação: Os métodos criarNovoProjeto() (na classe ctl) e criarProjeto() (na classe Projeto) implementam o padrão Factory.

Benefícios:

- Encapsula a complexidade da criação de objetos

- Flexibilidade para criar diferentes tipos de projetos no futuro

- Localização única para lógica de inicialização

_ Facilita testes unitários com objetos mock

## 3. Criador (Creator)

Aplicação: Manifesta-se nos métodos de criação (criarProjeto(), criarModelo3D()).

Benefícios:

- Atribuição natural de responsabilidade (quem usa cria)

- Coesão aumentada ao manter a criação próxima do uso

- Redução de dependências desnecessárias

## 4. Indireção

Aplicação: Implementada através da classe controladora ctl que media a comunicação.

Benefícios:

- Protege contra mudanças em classes concretas

- Permite adicionar comportamentos intermediários (ex: logging, validações)

- Facilita a distribuição do sistema em camadas lógicas

## 5. Baixo Acoplamento

Aplicação: Evidenciado pela estrutura geral onde:

- A interface conhece apenas o controlador

- O controlador conhece os objetos de negócio

- Os objetos de negócio não conhecem a interface

Benefícios:

- Modificações locais têm impacto limitado

- Maior facilidade para reutilização de componentes

- Sistema mais resiliente a mudanças

## Diagrama de Sequência e Fluxo Principal

O diagrama captura adequadamente o fluxo principal:

- Interação inicial do usuário via realizarLogin()

- Criação do projeto através do controlador

- Geração do modelo 3D

- Apresentação dos resultados (modelo e tecidos)

- Opções de salvamento e retorno