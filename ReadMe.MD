# 1. Criar o projeto
-npm init -y

# 3. Ajustar package.json
- Adicionar: "type": "module"
- Adicionar: "main": "server.js"
- Adicionar dentro script: "dev": "cls && nodemon src/server.js"

# 3. Instalar dependências
- npm i express dotenv pg @prisma/client @prisma/adapter-pg
- npm i -D express nodemon prisma

# 4. Inicializar Prisma
- npx prisma init --datasource-provider postgresql

# 5. Configurar `.env`
- DATABASE_URL="postgresql://postgres:amods@localhost:7777/
spotify_db"

# 6. Configurar schema.prisma
- Criar nossas tabelas do banco

# 7. Gerar SQL
- npx prisma migrate dev --name init
- npx prisma generate

# 8. Semear dados no banco
- npx prisma  db seed

# 9. Abrir Prisma Studio
- npx prisma studio

## Casos de erros ou atualizações do banco

### Após alterar schema.prisma
- npx prisma migrate dev --name nome_da_alteracao (ex: adicionar_table_users)

### Banco inconsistente (Apaga tudo)
- npx prisma migrate reset

### Apenas popular dados
- npx prisma db seed

### Dicas
|   comando         | Apaga dados?     | Criar migrations?  | Uso
| -------------     |   ----------     | -----------------  | ---------------
|`migrate dev`      |❌ Não           | ✅SIM              | Alterar schema
|`db seed`          |❌ Não           |❌Não               | Popular dados
|`migrate resete`   |✅ SIM           |❌ Não              | Dev only

### Código para criar um sistema de exemplo pronto

- "curl -fsSL https://script-back.codeverse.dev.br/inicial.sh | bash"
