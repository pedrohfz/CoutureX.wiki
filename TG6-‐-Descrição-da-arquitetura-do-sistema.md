## Descrição da Arquitetura do Sistema

A arquitetura adotada no projeto é baseada na Arquitetura Limpa, que visa a separação de responsabilidades em diferentes camadas concêntricas. Essa abordagem facilita a manutenção, a escalabilidade e os testes da aplicação.

A estrutura está organizada da seguinte forma:

## 1. Apresentação

Responsável pela interação com o usuário. Contém a Interface de Usuário, que representa todos os elementos gráficos e pontos de entrada da aplicação (como uma interface web ou API REST).

## 2. Aplicação (Camada de Casos de Uso)

Contém os coordenadores de regras de negócio, que orquestram as ações do sistema. Aqui temos:

- Autenticador: executa a lógica de autenticação e controle de acesso.

- GerenciadorUsuarios: coordena ações relacionadas à gestão de contas.

- GerenciadorModelos3D: lida com operações de criação, modificação e visualização de modelos 3D.

## 3. Domínio

Agrupa as entidades do sistema e suas regras de negócio mais centrais. Essas entidades não conhecem nenhuma outra camada da arquitetura, garantindo independência total.

## 4. Infraestrutura

Responsável pelas implementações técnicas e operacionais que dão suporte à aplicação. Inclui:

- ServidorAPI: provê os meios de comunicação externa (REST, HTTP).

- ServiçoArmazenamentoArquivos: gerencia o armazenamento físico de arquivos utilizados pelo sistema.

## 5. Banco de Dados

Contém o módulo SGBD, responsável por fornecer persistência dos dados. Ele é acessado indiretamente através de repositórios definidos nas camadas superiores, garantindo a separação de preocupações.

## Diagrama de Pacotes

image.png