# Especificação de Requisitos do Sistema

## 1. Introdução
Este documento apresenta os requisitos para o desenvolvimento da aplicação de design de moda em modelos 3D. A aplicação visa permitir que usuários — especialmente designers e fashionistas — criem e visualizem coleções de moda em ambiente tridimensional, promovendo a criatividade e a colaboração remota.

## 2. Requisitos Funcionais

 Os requisitos funcionais descrevem as funcionalidades que o sistema deverá oferecer.

* RF01. Modelagem 3D: 

   * Permitir ao usuário criar modelos tridimensionais de roupas, com diferentes formas, cortes e estilos.

* RF02. Texturização: 

   * Oferecer uma biblioteca de texturas para aplicação nos modelos 3D, representando diferentes tecidos e padrões.

* RF03. Simulação de Tecidos: 

   * Simular o comportamento realista dos tecidos aplicados aos modelos 3D, incluindo movimento e caimento.

* RF04. Visualização Realista: 

   * Exibir os modelos 3D com renderização avançada, incluindo iluminação e sombras realistas.

* RF05. Galeria de Usuários: 

   * Permitir que os usuários compartilhem seus modelos com a comunidade e visualizem criações de outros usuários.

* RF06. Colaboração em Tempo Real: 

   * Permitir que usuários colaborem na criação ou edição de modelos em tempo real, com comentários e feedback.

* RF07. Customização Avançada: 

   * Oferecer uma ampla gama de opções de customização, incluindo variações de cor, tecido e modelagem.

* RF08. Compatibilidade com Dispositivos: 

   * Tornar o sistema acessível em desktops, tablets e smartphones.

* RF09. Autenticação de Usuário: 

   * Permitir que usuários se registrem, façam login e tenham acesso seguro às funcionalidades do sistema.

* RF10. Gerenciamento de Projetos: 

   * Permitir ao usuário visualizar, editar, duplicar e excluir seus projetos salvos.

## 3. Casos de Uso

### Caso de Uso I – Modelagem 3D

Ator Primário: Usuário

Pré-condição: O usuário deve estar autenticado

Fluxo Principal:

* O usuário acessa a opção "Criar Novo Modelo".

* Personaliza o modelo com cortes, formas e estilos.

* Salva o modelo no sistema.

### Caso de Uso II – Texturização

Ator Primário: Usuário

Pré-condição: O usuário está logado

Fluxo Principal:

* O usuário seleciona um modelo existente.

* Escolhe uma textura da biblioteca.

* Aplica a textura ao modelo.

### Caso de Uso III – Simulação de Tecidos

Ator Primário: Usuário

Descrição: Permitir ao usuário visualizar como o tecido se comporta no modelo 3D com simulações realistas de movimento e caimento.

Pré-condições:

* O usuário está logado.

* O modelo 3D possui uma textura aplicada.

Fluxo Principal:

* O usuário acessa o modelo desejado.

* Seleciona a opção "Simular Tecido".

* O sistema executa a simulação visual do tecido aplicado ao modelo.

* O usuário visualiza o caimento e comportamento do tecido em tempo real.

Fluxo Alternativo:

* 3a. Caso o modelo não possua textura aplicada, o sistema exibe uma mensagem de erro: "Aplique uma textura antes de simular."

### Caso de Uso IV – Compartilhamento na Galeria

Ator Primário: Usuário (Designer)

Descrição: O usuário compartilha seus projetos com a comunidade de usuários.

Pré-condições:

* O usuário está logado.

* O modelo está finalizado (modelagem + texturização + simulação).

Fluxo Principal:

* O usuário acessa a lista de projetos.

* Seleciona um projeto completo.

* Clica na opção "Compartilhar na Galeria".

* O sistema solicita uma descrição e tags para o projeto.

* O usuário preenche as informações e confirma.

* O sistema publica o modelo na galeria pública.

### Caso de Uso V – Interação com Galeria (Visualização e Comentário)

Ator Primário: Usuário (Cliente ou Designer)

Descrição: Permite ao usuário visualizar modelos compartilhados e deixar comentários.

Pré-condições: O usuário está logado.

Fluxo Principal:

* O usuário acessa a Galeria.

* Navega pelos modelos disponíveis.

* Seleciona um modelo para visualizar detalhes.

* Escreve e envia um comentário sobre o modelo.

* O sistema salva e exibe o comentário.

### Caso de Uso VI – Colaboração em Tempo Real

Ator Primário: Designer

Descrição: Permitir que dois ou mais usuários editem ou visualizem um projeto simultaneamente.

Pré-condições:

* Todos os usuários envolvidos devem estar logados.

* O projeto deve estar salvo e compartilhado entre os colaboradores.

Fluxo Principal:

* O usuário acessa um projeto compartilhado.

* O sistema notifica os outros usuários colaboradores.

* Todos os colaboradores entram em modo de edição colaborativa.

* As alterações feitas por um usuário são atualizadas em tempo real para os demais.

* Os usuários podem enviar comentários ou sugestões por chat interno.

* O projeto é salvo com as alterações finais.

## 4. Requisitos Não Funcionais

Esses requisitos definem critérios de qualidade que o sistema deve atender.

* RNF01. Realismo Visual

   * O sistema deve apresentar modelos 3D com fidelidade visual aos tecidos e materiais reais.

* RNF02. Usabilidade

   * A interface deve ser intuitiva, acessível a usuários sem experiência prévia com modelagem 3D.

* RNF03. Compatibilidade Técnica

   * O sistema deve funcionar nos principais navegadores e sistemas operacionais modernos.

* RNF04. Segurança

   * As informações pessoais dos usuários devem ser criptografadas e protegidas conforme LGPD/GDPR.

* RNF05. Desempenho

   * O carregamento de modelos 3D deve ocorrer em até 5 segundos em redes estáveis.

* RNF06. Escalabilidade

   * O sistema deve suportar múltiplos usuários simultâneos sem degradação de performance.

* RNF07. Disponibilidade

   * O sistema deve estar disponível 99% do tempo, com exceção de janelas de manutenção planejadas.

## 5. Regras de Negócio

As regras de negócio definem comportamentos que orientam as operações do sistema, com base em políticas e normas da aplicação.

* RB01. Apenas Usuários Autenticados Podem Criar ou Editar Projetos

   * Os recursos de modelagem, texturização e simulação só estarão disponíveis após login.

* RB02. Usuários Podem Publicar Projetos Apenas Após Completar Perfil

   * Para compartilhar criações na galeria pública, o usuário precisa preencher informações como nome, biografia e foto de perfil.

* RB03. Um Modelo Só Pode Ser Compartilhado se Estiver Finalizado

   * Projetos devem conter todas as etapas completas (modelagem, textura e simulação) antes de serem compartilhados.

* RB04. Designers Devem Indicar o Tipo de Tecido Aplicado

   * Todo modelo salvo deve estar vinculado a um tipo de tecido (real ou simulado) para garantir a consistência visual.

* RB05. Feedback de Clientes Não Pode Ser Editado Após Envio

   * Comentários e aprovações feitas por clientes serão definitivos para preservar a integridade da avaliação.