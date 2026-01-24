# 🥗 Diário de Refeições Profissional (Java & MySQL)

Um sistema de gerenciamento nutricional robusto desenvolvido em **Java**, utilizando o conceito de **CRUD** para persistência de dados em um banco de dados relacional **MySQL**.

## 🚀 Funcionalidades Principais
- **Autenticação de Usuário:** Sistema de login seguro com criação de conta individual.
- **Gestão de Refeições (CRUD):** Interface completa para Criar, Visualizar, Atualizar e Excluir registros.
- **Detalhamento Nutricional:** Registro específico de alimentos, contagem de calorias, data e horário das refeições.
- **Persistência de Dados:** Integração direta com banco de dados MySQL para armazenamento duradouro.

## 🛠️ Tecnologias Utilizadas
- **Linguagem:** Java (JDK 17+)
- **Banco de Dados:** MySQL
- **Gerenciamento de Dependências:** Maven (pom.xml configurado)
- **Drivers:** MySQL Connector J para comunicação via JDBC.

## 📊 Estrutura do Projeto
O sistema está organizado de forma modular para facilitar a manutenção:
- **`Conexao.java`**: Gerencia o acesso ao banco de dados MySQL.
- **`LoginFrame.java` / `CadastroFrame.java`**: Telas de autenticação e registro de novos usuários.
- **`MainFrame.java`**: Painel principal onde ocorre a gestão das refeições.

## 📥 Como Rodar o Projeto
1. Clone este repositório.
2. Certifique-se de ter o MySQL Server instalado e rodando.
3. Importe as dependências via Maven através do arquivo `pom.xml`.
4. Ajuste as credenciais de acesso ao banco no arquivo `Conexao.java`.
5. Execute a classe `Main.java`.
