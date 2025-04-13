🧠 Boas Práticas de Utilização do Git
📌 Objetivo

Este documento tem como objetivo padronizar o uso do Git nos projetos da equipe, promovendo organização, rastreabilidade e eficiência no controle de versões.
🌳 Modelo de Branches

Adotamos o modelo de Git Flow simplificado:

    main: versão estável do sistema (produção).

    develop: versão em desenvolvimento (homologação).

    feature/<nome-da-feature>: novas funcionalidades.

    bugfix/<descricao-curta>: correções de bugs.

    hotfix/<descricao-curta>: correções críticas em produção.

    release/<versao>: preparação de uma nova versão para produção.

Exemplo de nomes de branches:

feature/adicionar-login-google
bugfix/corrige-validacao-email
hotfix/ajuste-pagina-erro-500
release/v1.2.0

✅ Boas Práticas de Uso
1. Clonar o repositório

git clone git@github.com:empresa/repositorio.git

2. Criar uma branch a partir da develop

git checkout develop
git pull
git checkout -b feature/nome-da-feature

3. Commitar com mensagens padronizadas

Use o padrão de mensagens para facilitar leitura e histórico.
4. Manter o repositório atualizado

git pull origin develop

5. Resolver conflitos localmente

Evite subir merges quebrados. Resolva e teste antes de qualquer push.
6. Antes de subir alterações, faça rebase da develop

git fetch
git rebase origin/develop

📝 Padrão de Mensagens de Commit
📌 Estrutura

<tipo>: <mensagem breve e significativa>

✅ Tipos mais comuns:
Tipo	Descrição
feat	Nova funcionalidade
fix	Correção de bug
docs	Documentação
style	Alterações de formatação, semântica, identação
refactor	Refatoração de código (sem mudança funcional)
test	Adição ou alteração de testes
chore	Alterações de build, dependências ou configs
🧾 Exemplos:

feat: adiciona login via Google
fix: corrige erro ao validar e-mail
docs: atualiza README com instruções de deploy
style: ajusta identação de arquivos CSS
refactor: extrai método de validação de usuário
test: adiciona testes para o serviço de autenticação
chore: atualiza dependências do projeto

🔄 Exemplo de Fluxo Completo

# Clonar o projeto
git clone git@github.com:empresa/repositorio.git
cd repositorio

# Criar nova feature
git checkout develop
git pull
git checkout -b feature/nova-api-pagamento

# Fazer alterações e comitar
git add .
git commit -m "feat: cria endpoint para pagamento via boleto"

# Atualizar com develop e resolver conflitos, se houver
git fetch
git rebase origin/develop

# Subir branch
git push origin feature/nova-api-pagamento

# Abrir Pull Request para a develop

🚨 Dicas Importantes

    Commits pequenos e frequentes são melhores que um commit grande com tudo.

    Evite mensagens genéricas como "ajustes", "teste", "alterações".

    Descreva o “o quê” e não o “como” – o código mostra o como, a mensagem deve explicar o propósito.

    Use o pull request para revisão de código e discussões técnicas.