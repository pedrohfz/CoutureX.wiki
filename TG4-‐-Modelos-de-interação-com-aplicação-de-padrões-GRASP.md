# Documentação de Padrões GRASP em Diagramas de Sequência

## Diagrama Inicial

![image](https://github.com/user-attachments/assets/91935cba-12bb-493d-8897-9b2ca9e29671)

### 1. Controlador (Controller)

**Aplicação:** A classe ctl (controlador) foi designada como intermediária entre a interface do usuário (telaAplicação) e a lógica de negócios (Projeto).

**Benefícios:**

- Isola a camada de apresentação das regras de negócio

- Facilita a manutenção e evolução independente das interfaces

- Centraliza o fluxo de controle do caso de uso

- Permite reutilização da lógica para diferentes interfaces (web, mobile, desktop)

### 2. Fabricação (Factory)

**Aplicação:** Os métodos criarNovoProjeto() (na classe ctl) e criarProjeto() (na classe Projeto) implementam o padrão Factory.

**Benefícios:**

- Encapsula a complexidade da criação de objetos

- Flexibilidade para criar diferentes tipos de projetos no futuro

- Localização única para lógica de inicialização

- Facilita testes unitários com objetos mock

### 3. Criador (Creator)

**Aplicação**: Manifesta-se nos métodos de criação (criarProjeto(), criarModelo3D()).

**Benefícios:**

- Atribuição natural de responsabilidade (quem usa cria)

- Coesão aumentada ao manter a criação próxima do uso

- Redução de dependências desnecessárias

### 4. Indireção

**Aplicação:** Implementada através da classe controladora ctl que media a comunicação.

**Benefícios:**

- Protege contra mudanças em classes concretas

- Permite adicionar comportamentos intermediários (ex: logging, validações)

- Facilita a distribuição do sistema em camadas lógicas

### 5. Baixo Acoplamento

**Aplicação:** Evidenciado pela estrutura geral onde:

- A interface conhece apenas o controlador

- O controlador conhece os objetos de negócio

- Os objetos de negócio não conhecem a interface

**Benefícios:**

- Modificações locais têm impacto limitado

- Maior facilidade para reutilização de componentes

- Sistema mais resiliente a mudanças

## Diagrama Refatorado

### As aplicações GRASP podem ser melhor ilustradas se observadas ao lado de um diagrama de sequência que não as possui.

![image](https://github.com/user-attachments/assets/1d71aa10-022b-43e8-b7a7-035c0c19629a)
