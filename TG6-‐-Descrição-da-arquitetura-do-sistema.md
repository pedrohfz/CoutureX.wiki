## Descrição da Arquitetura do Sistema

A arquitetura adotada no projeto é baseada na Arquitetura Limpa, que visa a separação de responsabilidades em diferentes camadas concêntricas. Essa abordagem facilita a manutenção, a escalabilidade e os testes da aplicação.

A estrutura está organizada da seguinte forma:

## 1. Apresentação

Responsável pela interação com o usuário. Contém a Interface de Usuário, que representa todos os elementos gráficos e pontos de entrada da aplicação.

## 2. Aplicação (Camada de Casos de Uso)

Contém os coordenadores de regras de negócio, que orquestram as ações do sistema. Aqui temos:

- Autenticador: executa a lógica de autenticação e controle de acesso.

- GerenciadorUsuarios: coordena ações relacionadas à gestão de contas.

- GerenciadorModelos3D: lida com operações de criação, modificação e visualização de modelos 3D.

## 3. Infraestrutura

Responsável pelas implementações técnicas e operacionais que dão suporte à aplicação. Inclui:

- ServidorAPI: provê os meios de comunicação externa (REST, HTTP).

- ServiçoArmazenamentoArquivos: gerencia o armazenamento físico de arquivos utilizados pelo sistema.

## 4. Banco de Dados

Contém o módulo SGBD, responsável por fornecer persistência dos dados. Ele é acessado indiretamente através de repositórios definidos nas camadas superiores, garantindo a separação de preocupações.

## Diagrama de Pacotes

![image](https://github.com/user-attachments/assets/1aa97f82-6997-43b8-b43f-e623f2ff8945)