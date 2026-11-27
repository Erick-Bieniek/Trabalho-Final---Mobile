# Diagrama Entidade-Relacionamento (banco de dados do NoBolso)

O banco é SQLite e é criado em `lib/database/database_helper.dart`. São 5 tabelas.

```mermaid
erDiagram
    CATEGORIAS ||--o{ LANCAMENTOS : "classifica"
    CATEGORIAS |o--o| ORCAMENTOS : "tem limite (opcional)"
    ORCAMENTOS ||--o{ ALERTAS_ENVIADOS : "gera"

    CATEGORIAS {
        INTEGER id PK
        TEXT nome "UNIQUE com tipo"
        TEXT tipo "receita ou despesa"
        INTEGER cor "cor ARGB"
    }
    LANCAMENTOS {
        INTEGER id PK
        TEXT descricao
        INTEGER valor_centavos "maior que 0"
        TEXT tipo "receita ou despesa"
        INTEGER categoria_id FK
        TEXT data "AAAA-MM-DD"
        INTEGER fixo "booleano 0 ou 1"
    }
    ORCAMENTOS {
        INTEGER id PK
        INTEGER categoria_id FK "NULL = orçamento geral"
        INTEGER limite_centavos "maior que 0"
    }
    ALERTAS_ENVIADOS {
        INTEGER id PK
        INTEGER orcamento_id FK
        TEXT referencia "AAAA-MM"
        INTEGER nivel "50, 80 ou 100"
    }
    CONFIGURACOES {
        TEXT chave PK
        TEXT valor
    }
```

## Relacionamentos

| Relacionamento | Cardinalidade | Regra |
|---|---|---|
| categorias → lancamentos | 1 para N | Todo lançamento tem uma categoria. Não dá para excluir uma categoria que tem lançamentos (`ON DELETE RESTRICT`). |
| categorias → orcamentos | 1 para 0 ou 1 | Cada categoria tem no máximo um orçamento (`UNIQUE`). O orçamento com `categoria_id` vazio (NULL) é o orçamento geral do mês, e só pode existir um. |
| orcamentos → alertas_enviados | 1 para N | Guarda quais avisos (50%, 80%, 100%) já foram mandados em cada mês. Se o orçamento for removido, os alertas dele também são (`ON DELETE CASCADE`). |
| configuracoes | sem relacionamento | Tabela chave/valor: nome do usuário, se já viu as boas-vindas e o tutorial. |

## Tipos de campo

- **Texto:** `nome`, `descricao`, `tipo`, `data`, `referencia`, `chave`, `valor`.
- **Número:** `valor_centavos`, `limite_centavos`, `cor`, `nivel` (valores em centavos para não ter erro de arredondamento).
- **Booleano:** `lancamentos.fixo`. O SQLite não tem o tipo BOOLEAN, então é um INTEGER que só aceita 0 ou 1.
