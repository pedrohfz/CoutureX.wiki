# Diagrama de Sequência - Caso de Uso Principal

## Descrição Geral

Este diagrama de sequência representa o fluxo do caso de uso principal do sistema: Criação e edição de um Projeto 3D, com o usuário interagindo com a interface, a aplicação intermediando e o controlador lidando com as regras de negócio.

### Participantes

- Usuário – Inicia as ações do sistema.

- telaAplicação – Interface gráfica (camada de apresentação).

- ctlProjeto – Controlador que gerencia a lógica do caso de uso.

- Projeto – Entidade de domínio responsável pelos dados e operações do projeto.

![image](https://github.com/user-attachments/assets/91935cba-12bb-493d-8897-9b2ca9e29671)

## Aplicação dos Padrões GRASP

### 1. Controller

**Aplicação:** A classe ctlProjeto foi designada como intermediária entre a interface do usuário e a lógica de negócios.

**Motivo:** Isola a camada de apresentação das regras de negócio.

**Benefícios:**

- Isola a camada de apresentação das regras de negócio.

- Facilita a manutenção e evolução independente das interfaces.

- Centraliza o fluxo de controle do caso de uso.

- Permite reutilização da lógica para diferentes interfaces (web, mobile, desktop)

### 2. Factory

**Aplicação:** Os métodos criarNovoProjeto() e criarProjeto() encapsulam a lógica de criação de objetos.

**Motivo:** Centraliza e abstrai a complexidade de instanciar objetos.

**Benefícios:**

- Encapsula a complexidade da criação de objetos.

- Flexibilidade para criar diferentes tipos de projetos no futuro.

- Localização única para lógica de inicialização.

- Facilita testes unitários com objetos Mock.

### 3. Creator

**Aplicação**: O objeto Projeto cria internamente seus componentes (Modelo3D).

## Motivo: Atribuição lógica de responsabilidade a quem “possui” o objeto.

**Benefícios:**

- Atribuição natural de responsabilidade.

- Coesão aumentada ao manter a criação próxima do uso.

- Redução de dependências desnecessárias.

### 4. Indirection

**Aplicação:** A telaAplicação não acessa diretamente Projeto; tudo passa pelo ctlProjeto.

**Motivo:** Media a comunicação para reduzir dependências diretas.

**Benefícios:**

- Protege contra mudanças em classes concretas.

- Permite adicionar comportamentos intermediários. 

- Facilita a distribuição do sistema em camadas lógicas.

### 5. Low Coupling

**Aplicação:** Evidenciado pela estrutura geral onde:

- A interface conhece apenas o controlador.

- O controlador conhece os objetos de negócio.

- Os objetos de negócio não conhecem a interface.

**Motivo:** Minimiza dependência entre componentes.

**Benefícios:**

- Modificações locais têm impacto limitado.

- Maior facilidade para reutilização de componentes.

- Sistema mais resiliente a mudanças.

## Diagrama Refatorado