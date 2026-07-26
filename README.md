# Projeto SQL - Simulação de Aplicativo de Pontuações

Este projeto foi desenvolvido como parte das atividades de programação (Khan Academy) para praticar comandos básicos de SQL.  
A ideia é simular um **aplicativo de jogo** que armazena pontuações dos jogadores em um banco de dados.

## 🎯 Objetivo
- Criar uma tabela para armazenar dados de jogadores e suas pontuações.
- Inserir registros de exemplo.
- Atualizar dados para simular edição.
- Excluir dados para simular remoção.

## 🛠️ Tecnologias
- SQL (compatível com SQLite, usado no Khan Academy).
- Estrutura simples de banco de dados relacional.

## 📂 Estrutura do Projeto
Arquivo principal: `pontuacoes.sql`

```sql
-- CREATE: criar tabela para armazenar pontuações
CREATE TABLE Pontuacoes (
    id INTEGER PRIMARY KEY,
    jogador TEXT,
    pontos INTEGER,
    data_registro TEXT
);

-- INSERT: inserir alguns dados de exemplo
INSERT INTO Pontuacoes (jogador, pontos, data_registro)
VALUES ('Joseli', 1200, '2026-07-26');

INSERT INTO Pontuacoes (jogador, pontos, data_registro)
VALUES ('Carlos', 950, '2026-07-25');

INSERT INTO Pontuacoes (jogador, pontos, data_registro)
VALUES ('Ana', 1500, '2026-07-24');

-- UPDATE: atualizar pontuação de um jogador
UPDATE Pontuacoes
SET pontos = 1350
WHERE jogador = 'Joseli';

-- DELETE: excluir registro de um jogador
DELETE FROM Pontuacoes
WHERE jogador = 'Carlos';
