## CADASTRO DE PET 
Cadastrar animais

## Estrutura de Pastas do Projeto

## 📁 Estrutura do Projeto

```text
pet-database/
├── docs/
│   ├── mer_diagrama.md          # Modelo Entidade-Relacionamento (diagrama e cardinalidades)
│   └── dicionario_dados.md      # Detalhamento de tabelas, colunas, tipos e restrições
├── sql/
│   ├── 01_schema.sql            # Criação das tabelas, PKs, FKs e constraints (DDL)
│   ├── 02_indexes.sql           # Índices para otimização de consultas
│   └── 03_seeds.sql             # Dados iniciais (espécies e raças padrão)
└── README.md                    # Documentação principal do projeto

## 🧩 1. Modelo Entidade-Relacionamento (MER)

As entidades principais e suas cardinalidades:

[ESPECIES] 1 ──── N [RACAS] 1 ──── N [PETS] N ──── 1 [TUTORES]
                                       │
                                       1
                                       │
                                       N
                              [VACINAS_APLICADAS]
