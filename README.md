# Projeto SQL - Tabela Hotdog 🌭

Este projeto demonstra a criação de um banco de dados SQLite para gerenciar ingredientes de um cachorro-quente, incluindo comandos de inserção, deleção e consulta.

## 📸 Capturas de Tela

### 1. Estado Atual da Tabela
Aqui podemos ver os ingredientes Ketchup, Batata Palha e Purê inseridos com seus respectivos IDs:

![Resultado do SELECT]("C:\Users\LUCASPASTROZAMBELLI\OneDrive - Academico - Secretaria do Estado da Educação de São Paulo\Imagens\Capturas de tela\Captura de tela 2026-05-22 210018.png")

### 2. Filtro de Dados
Demonstração da tabela filtrada apenas com o item Batata Palha:

![Filtro Batata Palha]("C:\Users\LUCASPASTROZAMBELLI\OneDrive - Academico - Secretaria do Estado da Educação de São Paulo\Imagens\Capturas de tela\Captura de tela 2026-05-22 210244.png")

---

## 🛠️ Comandos SQL Utilizados

### Selecionar tudo:
\`\`\`sql
SELECT * FROM HOTDOG;
\`\`\`

### Deletar um item:
\`\`\`sql
DELETE FROM HOTDOG WHERE HT_INGREDIENTE = 'SALSICHA';
\`\`\`
