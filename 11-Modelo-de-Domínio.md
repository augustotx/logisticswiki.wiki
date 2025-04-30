## modelo
```mermaid
erDiagram
    Cliente {
        string cpf
        string endereço
        string telefone
        string email 
    }
    Entregador {
        int id
        string senha
        string cpf
        string telefone
        string email
    }
    Pagamento {
        int forma
        string pedido
        int status
        float custo
    }
    Gerente {
        int id
        string senha
        string cpf
        string telefone
        string email
    }
    "Trabalhador do Armazém" {
        string cpf
        string telefone
        string email
    }
    Item {
        string Nome
        int quantidade
        date validade
    }
    Veiculo {
        string placa
        int estado
        string localizacao
    }
    "Relatório" {
        string conteudo
        int tipo
    }
    Entrega {
        string endereco
        string especificacoes
        int estado
        int tipo
    }
    Armazém {
        int id
    }
 
    Gerente }|--|{ Item : Gerencia
    Gerente |{--|| Armazém : Gerencia
    "Trabalhador do Armazém" }|--|| Armazém : Gerencia
    Armazém ||--o{ Item : Contém
    "Trabalhador do Armazém" ||--|{ Relatório : "Faz Relat. de inventário"
    Entregador ||--|{ Relatório : "Faz Relat. de entrega"
    Gerente ||--|{ Relatório : Visualiza
    Entregador ||--|{ Veiculo : Mantém
    Entregador ||--|{ Entrega : Faz
    Cliente ||--|{ Entrega : Pede
    Item }|--|| Entrega : Contém
    Pagamento }|--|| Entrega : Requer
    Pagamento ||--|| Relatório: "Cria Relat. de Pag."
    Entrega ||--|{ Pagamento : "Tem"
