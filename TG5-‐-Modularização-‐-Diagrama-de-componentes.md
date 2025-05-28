# Diagrama de Componentes - Visão Arquitetural do Sistema

## Visão Geral

Este diagrama de componentes apresenta uma visão de alto nível da arquitetura do sistema. Ele evidencia como os principais módulos se comunicam entre si e como as responsabilidades estão distribuídas entre os componentes.

A separação por componentes favorece modularidade, manutenção facilitada, escalabilidade e teste isolado das partes do sistema.

![image](https://github.com/user-attachments/assets/48dc7ec8-6ba0-49de-b3c0-7b1c7f3a610f)

## Descrição dos Componentes

### Interface Gráfica (UI)

Responsável por toda a interação com o usuário final (designers, clientes, administradores). Permite:

- Criar e visualizar modelos 3D.

- Realizar login.

- Editar perfil e preferências.

- Se comunica diretamente com o Servidor de API para realizar operações.

### Servidor de API

Componente central da lógica de negócio. Atua como intermediador entre a interface e os demais módulos. Suas funções incluem:

- Receber e processar requisições da UI.

- Encaminhar chamadas para componentes como GerenciadorModelos3D, GerenciadorUsuarios e Autenticador.

- Realizar validações, transformações e orquestração de dados.

### Autenticador

Componente dedicado à autenticação e controle de acesso. Suas responsabilidades incluem:

- Verificar credenciais de login.

- Emitir e validar tokens de sessão.

- Proteger endpoints com base em permissões.

- Conecta-se ao SGBD para validação segura de credenciais.

### Gerenciador de Modelos 3D

Gerencia toda a lógica relacionada aos modelos tridimensionais, incluindo:

- Criação, edição e exclusão de modelos.

- Processamento de metadados.

- Armazenamento e recuperação de arquivos por meio do componente ServicoArmazenamentoArquivos.

### Serviço de Armazenamento de Arquivos

Componente responsável por armazenar arquivos grandes ou binários, como:

- Malhas 3D.

- Texturas e materiais.

- Recursos auxiliares dos projetos.

- Oferece uma interface de acesso a arquivos, utilizada pelo GerenciadorModelos3D.

### Gerenciador de Usuários

Centraliza o controle de informações dos usuários, incluindo:

- Perfis, permissões e preferências.

- Atualização de dados pessoais.

- Gerenciamento de papéis de usuário.

- Comunica-se diretamente com o Servidor de API.

### SGBD (Sistema Gerenciador de Banco de Dados)

Base de dados relacional (ou não relacional), onde são armazenadas informações persistentes como:

- Usuários e credenciais.

- Dados dos modelos 3D (metadados).

- Informações de sessões e tokens.

## Justificativa das Conexões

<!--StartFragment--><html><head></head><body>
De | Para | Justificativa
-- | -- | --
InterfaceGráfica | ServidorAPI | UI envia requisições à API REST.
ServidorAPI | GerenciadorModelos3D | Delegação de operações sobre modelos.
GerenciadorModelos3D | ServicoArmazenamentoArquivos | Para salvar e carregar arquivos 3D.
ServidorAPI | GerenciadorUsuarios | Para cadastro, edição e consulta de perfis.
ServidorAPI | Autenticador | Para validação de login e segurança.
Autenticador | SGBD | Para verificar credenciais e tokens.
ServidorAPI | SGBD | Para operações de leitura/gravação de dados.

</body></html><!--EndFragment-->
