# 🧠 Boas Práticas com Object Calisthenics em Java

## 📌 Objetivo

Este guia apresenta as boas práticas de desenvolvimento orientadas ao conceito de **Object Calisthenics**, que visa aprimorar a qualidade do código com foco em legibilidade, manutenibilidade e orientação a objetos. Ideal para ser aplicado em projetos Java com alta cobertura de testes e foco em design limpo.

---

## 🔟 As 9 Regras do Object Calisthenics

### 1. **One Level of Indentation per Method**
> Um único nível de indentação por método.

- Evita métodos complexos e profundos.
- Use *early return* ou extração de métodos para reduzir profundidade.

**Exemplo Ruim:**
```java
public void process(List<Item> items) {
    for (Item item : items) {
        if (item.isValid()) {
            item.process();
        }
    }
}

Exemplo Bom:

public void process(List<Item> items) {
    for (Item item : items) {
        processIfValid(item);
    }
}

private void processIfValid(Item item) {
    if (!item.isValid()) return;
    item.process();
}

2. Don't Use the ELSE Keyword

    Evite o uso de else.

    Prefira return antecipado para reduzir ramificações.

Ruim:

if (user.isAuthenticated()) {
    showDashboard();
} else {
    showLogin();
}

Bom:

if (!user.isAuthenticated()) {
    showLogin();
    return;
}
showDashboard();

3. Wrap All Primitives and Strings

    Envolva primitivos e String em classes de valor.

    Evita "primitive obsession".

    Dá significado semântico e encapsula regras de negócio.

Ruim:

public class Product {
    private String name;
    private double price;
}

Bom:

public class Product {
    private Name name;
    private Price price;
}

4. First Class Collections

    Coleções devem ser encapsuladas em objetos.

    Proíbe coleções “cruas” como List<String> espalhadas pelo sistema.

Ruim:

public class Order {
    private List<Item> items;
}

Bom:

public class Order {
    private Items items;
}

5. One Dot per Line

    Use apenas um ponto (.) por linha.

    Reduz o acoplamento e melhora a legibilidade.

Ruim:

invoice.getCustomer().getAddress().getZipCode();

Bom:

Address address = invoice.customerAddress();
ZipCode zip = address.zipCode();

6. Don't Abbreviate

    Evite abreviações em nomes.

    Nomes claros e explícitos aumentam a compreensão.

Ruim:

Cust cust = new Cust();

Bom:

Customer customer = new Customer();

7. Keep All Entities Small

    Classes devem ser pequenas e focadas.

    No máximo ~50 linhas por classe.

    Uma responsabilidade por classe (SRP – Single Responsibility Principle).

8. No Classes with More than Two Instance Variables

    Use composição para dividir responsabilidades.

Ruim:

public class Invoice {
    private Customer customer;
    private List<Item> items;
    private Date dueDate;
}

Bom:

public class Invoice {
    private Customer customer;
    private InvoiceItems items;
}

9. No Getters/Setters/Properties

    Evite acesso direto a dados.

    Use métodos com intenção clara ao invés de getters/setters.

Ruim:

if (account.getBalance() > amount) { ... }

Bom:

if (account.canWithdraw(amount)) { ... }

🚨 Recomendações Finais

    Combine essas regras com princípios como SOLID, TDD e Clean Architecture.

    Refatore frequentemente para aplicar as práticas aos poucos.

    Use essas regras como guia, não como dogma.

📚 Referências

    Original: Object Calisthenics - Jeff Bay (ThoughtWorks Anthology)

    Clean Code – Robert C. Martin

    Domain-Driven Design – Eric Evans