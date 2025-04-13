# Conteúdo do documento de boas práticas com Design Patterns em Java (texto simples)
design_patterns_text = """
🧩 Boas Práticas com Design Patterns em Java

📌 Objetivo:
Este documento tem como finalidade orientar sobre o uso consciente e eficaz dos principais Design Patterns (Padrões de Projeto) em Java, com foco na manutenção, extensibilidade e reutilização de código.

---

🎯 O que são Design Patterns?

São soluções reutilizáveis para problemas recorrentes no desenvolvimento de software orientado a objetos. Ajudam a criar código mais organizado, testável e flexível.

---

🏗️ Categorias de Design Patterns:

1. **Padrões Criacionais**
   - Focam na criação de objetos, controlando o processo de instanciação.

   - **Singleton**
     Uso: Garantir que apenas uma instância da classe exista.
     Boas práticas: Usar enum em Java ou double-checked locking com volatile.

   - **Factory Method**
     Uso: Permitir subclasses decidirem qual classe instanciar.
     Boas práticas: Separar lógica de criação da lógica de uso.

   - **Abstract Factory**
     Uso: Criar famílias de objetos relacionados.
     Boas práticas: Usado para suporte a múltiplos contextos (ex: UI para Windows/Linux).

   - **Builder**
     Uso: Construção de objetos complexos passo a passo.
     Boas práticas: Imutabilidade e legibilidade com method chaining.

   - **Prototype**
     Uso: Clonagem de objetos.
     Boas práticas: Implementar `Cloneable` com cuidado ou usar copy constructors.

2. **Padrões Estruturais**
   - Lidam com composição de classes e objetos.

   - **Adapter**
     Uso: Adaptar interface de uma classe esperada pelo cliente.
     Boas práticas: Usar quando não há controle sobre código legado ou externo.

   - **Bridge**
     Uso: Separar abstração da implementação.
     Boas práticas: Reduzir explosão de subclasses.

   - **Composite**
     Uso: Tratar objetos compostos e simples de forma uniforme.
     Boas práticas: Evitar lógica acoplada ao cliente.

   - **Decorator**
     Uso: Adicionar responsabilidades a objetos em tempo de execução.
     Boas práticas: Preferível a herança múltipla.

   - **Facade**
     Uso: Fornecer interface simplificada para subsistema complexo.
     Boas práticas: Usar em APIs públicas ou integração com sistemas externos.

   - **Proxy**
     Uso: Controlar acesso a objetos (lazy loading, cache, segurança).
     Boas práticas: Transparência no comportamento.

   - **Flyweight**
     Uso: Reutilização de objetos semelhantes para economia de memória.
     Boas práticas: Separar estado compartilhado do estado específico.

3. **Padrões Comportamentais**
   - Focados na comunicação entre objetos.

   - **Observer**
     Uso: Um objeto notifica outros sobre mudanças de estado.
     Boas práticas: Usar interfaces e evitar dependências fortes.

   - **Strategy**
     Uso: Permitir que algoritmos sejam intercambiáveis.
     Boas práticas: Usar para encapsular regras de negócio.

   - **Template Method**
     Uso: Definir esqueleto de algoritmo com etapas customizáveis.
     Boas práticas: Evitar acoplamento com herança inadequada.

   - **Command**
     Uso: Encapsular requisições como objetos.
     Boas práticas: Útil para filas de tarefas e operações reversíveis.

   - **State**
     Uso: Permitir que objeto mude de comportamento conforme estado.
     Boas práticas: Reduzir uso de condicionais complexas.

   - **Chain of Responsibility**
     Uso: Encadear objetos para tratar requisições.
     Boas práticas: Usar para pipelines de validação, autorização, etc.

   - **Mediator**
     Uso: Reduz acoplamento entre objetos que se comunicam.
     Boas práticas: Centraliza e simplifica interações.

   - **Iterator**
     Uso: Percorrer coleções sem expor estrutura interna.
     Boas práticas: Utilizar `Iterable` e `Iterator` do Java.

   - **Visitor**
     Uso: Adicionar operações a objetos sem alterar suas classes.
     Boas práticas: Útil em estruturas complexas como ASTs.

---

✅ Boas Práticas Gerais:

- Utilize padrões com parcimônia: evite overengineering.
- Priorize legibilidade e clareza do código.
- Escolha padrões conforme o problema, não pela moda.
- Combine padrões quando necessário, mas sem acoplamento excessivo.
- Documente o uso de padrões para facilitar entendimento da equipe.
- Prefira composição sobre herança quando possível.

---

📚 Referências:

- Design Patterns: Elements of Reusable Object-Oriented Software – GoF
- Effective Java – Joshua Bloch
- Refactoring to Patterns – Joshua Kerievsky
"""
