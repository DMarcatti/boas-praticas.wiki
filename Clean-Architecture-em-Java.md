🏛️ Boas Práticas com Clean Architecture em Java

Objetivo:

Este documento apresenta as diretrizes para aplicação da Clean Architecture em projetos Java. A arquitetura limpa foi proposta por Robert C. Martin (Uncle Bob) e promove uma separação clara de responsabilidades, foco em regras de negócio e independência de frameworks.

Camadas da Clean Architecture:

    Entidades (Entities):

        Contêm regras de negócio de alto nível.

        Independem de qualquer tecnologia, banco ou framework.

        Exemplo: classes como Cliente, Pedido, CPF, Valor.

    Casos de Uso (Use Cases):

        Orquestram a aplicação das regras de negócio.

        Realizam fluxos específicos como "Cadastrar Cliente" ou "Fechar Pedido".

        Dependem das entidades, mas não das camadas externas.

    Interface de Entrada (Interface Adapters):

        Camada intermediária entre casos de uso e os frameworks.

        Pode incluir Controllers, Presenters, DTOs, Mappers.

    Frameworks & Drivers (Infraestrutura):

        Onde vivem tecnologias externas como frameworks (Spring, Quarkus), bancos de dados (JPA), APIs, filas.

        Essa camada pode ser alterada sem afetar as regras de negócio.

Dependências:

A regra principal da Clean Architecture é a Regra da Dependência:

    As dependências sempre apontam para dentro, ou seja, as camadas de fora conhecem as de dentro, mas nunca o contrário.

Boas Práticas:

    Nunca coloque lógica de negócio em controllers ou serviços REST.

    Use interfaces (ports) para comunicação entre camadas, inverta dependências.

    Mantenha as entidades livres de anotações de framework.

    Aplique o princípio do DIP (Dependency Inversion Principle).

    Mantenha os casos de uso puros e com testes unitários fáceis.

    Evite acoplamento direto com bibliotecas de terceiros nas camadas de domínio.

Exemplo de Organização de Pacotes:

br.com.seuprojeto
├── application        → casos de uso
├── domain             → entidades e regras de negócio
├── infrastructure     → integração com frameworks, banco, APIs
├── interfaces         → controladores, presenters, DTOs

Vantagens da Clean Architecture:

    Alta manutenibilidade

    Independência de frameworks

    Facilidade para testes unitários

    Clareza na separação de responsabilidades

    Escalabilidade técnica e funcional

Recomendações Finais:

    Combine Clean Architecture com TDD, DDD e SOLID para melhores resultados.

    Prefira simplicidade a abstrações desnecessárias.

    Comece aplicando a separação de casos de uso e domínio mesmo em projetos pequenos.