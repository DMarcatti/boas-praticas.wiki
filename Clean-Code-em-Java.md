# 🧼 Boas Práticas de Clean Code em Java

## 📌 Objetivo

Este guia tem como objetivo reunir boas práticas para escrever código limpo, claro e sustentável em Java. Baseado no livro _Clean Code_ de Robert C. Martin (Uncle Bob), ele visa melhorar a legibilidade, manutenibilidade e qualidade dos sistemas desenvolvidos.

---

## ✍️ 1. Nomes Significativos

### ✅ Dê nomes que revelem a intenção:
- Seja descritivo e evite abreviações.
- Use nomes de métodos que expressem ações (verbos).
- Nome de classes devem expressar responsabilidades (substantivos).

**Ruim:**
```java
int d; // tempo decorrido

Bom:

int elapsedTimeInDays;

📦 2. Funções Pequenas
✅ Funções devem:

    Ser pequenas (idealmente 5–15 linhas).

    Fazer apenas uma coisa.

    Ter nomes descritivos.

    Ter poucos parâmetros (máximo 3).

Ruim:

public void process() {
    validate();
    log();
    save();
}

Bom:

public void process() {
    if (!isValid()) return;
    save();
}

🔁 3. Evite Comentários Desnecessários
✅ Prefira código autoexplicativo a comentários.

Ruim:

// Verifica se o usuário tem permissão
if (user.getRole() == 1) { ... }

Bom:

if (user.isAdmin()) { ... }

📜 4. Use Objetos em vez de Primitivos Soltos

Evite primitivos sem contexto. Use objetos para representar conceitos do domínio.

Ruim:

public void pay(double amount) { ... }

Bom:

public void pay(Amount amount) { ... }

👨‍👩‍👧‍👦 5. Coesão e Responsabilidade Única

    Uma classe deve ter uma única razão para mudar.

    Cada classe deve ser especialista em um assunto.

Ruim:

public class UserManager {
    public void createUser() { ... }
    public void sendWelcomeEmail() { ... }
}

Bom:

public class UserCreator { ... }
public class WelcomeEmailSender { ... }

🔄 6. Tratamento de Erros

    Use exceções em vez de códigos de erro.

    Crie exceções específicas.

    Não sufoque exceções.

Ruim:

try {
    something();
} catch (Exception e) {
    e.printStackTrace();
}

Bom:

try {
    something();
} catch (InvalidOrderException e) {
    logger.warn("Pedido inválido: {}", e.getMessage());
    throw e;
}

🚫 7. Evite Código Morto

    Remova código comentado e partes não utilizadas.

    Use o versionamento para manter histórico.

🧪 8. Escreva Testes Limpos

    Testes devem ser legíveis, rápidos e independentes.

    Siga a estrutura: Arrange → Act → Assert.

@Test
void shouldCalculateTotalWithDiscount() {
    Order order = new Order(new Product("TV", 1000), 2);
    
    double total = order.totalWithDiscount(0.1);
    
    assertEquals(1800.0, total);
}

💡 9. Prefira Composição a Herança

    Use interfaces e composição para flexibilizar e desacoplar.

    Evite heranças profundas e classes genéricas demais.

🧩 10. Organize o Código por Domínio

    Agrupe por contexto e não por tipo técnico.

    Ex: pedido/Order, pedido/OrderRepository, pedido/OrderService

🚨 Checklist Clean Code

Os nomes são descritivos?

As funções são pequenas e com uma única responsabilidade?

Não há código morto ou comentado?

O tratamento de erros é claro e útil?

O código tem baixa complexidade ciclomática?

    Há testes legíveis e confiáveis?

📚 Referências

    Clean Code – Robert C. Martin

    Refactoring – Martin Fowler

    Effective Java – Joshua Bloch