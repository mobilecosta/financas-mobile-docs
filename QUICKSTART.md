# 🚀 Guia de Início Rápido — financas-mobile

## 1️⃣ Setup Inicial

### Pré-requisitos
- Node 20+
- npm ou yarn
- Conta Supabase (https://app.supabase.com)
- Conta Vercel (https://vercel.com)

### Clone e Instale Dependências

```bash
# Backend
cd financas-mobile-api
npm install

# Frontend
cd ../financas-mobile-web
npm install
```

## 2️⃣ Configurar Supabase

### Criar Projeto

1. Acesse https://app.supabase.com
2. Crie um novo projeto
3. Anote:
   - `SUPABASE_URL`
   - `SUPABASE_ANON_KEY`
   - Vá em **Settings → API** para obter `SUPABASE_SERVICE_ROLE_KEY`

### Criar Tabelas

Execute este SQL no **SQL Editor** do Supabase:

```sql
-- Tabela: tenant
CREATE TABLE IF NOT EXISTS tenant (
  tenant_id VARCHAR(32) PRIMARY KEY,
  descricao VARCHAR(100) NOT NULL,
  mail_owner VARCHAR(250) NOT NULL,
  token_confirmation VARCHAR(32),
  criado_em TIMESTAMP DEFAULT now()
);

-- Tabela: tenant_usuarios
CREATE TABLE IF NOT EXISTS tenant_usuarios (
  tenant_id VARCHAR(32),
  usuario_id UUID,
  perfil VARCHAR(20) CHECK (perfil IN ('ADMIN', 'USER')),
  criado_em TIMESTAMP DEFAULT now(),
  PRIMARY KEY (tenant_id, usuario_id),
  FOREIGN KEY (tenant_id) REFERENCES tenant(tenant_id)
);

-- Tabela: contas
CREATE TABLE IF NOT EXISTS contas (
  tenant_id VARCHAR(32),
  id UUID DEFAULT gen_random_uuid(),
  usuario_id UUID NOT NULL,
  nome VARCHAR(100) NOT NULL,
  tipo VARCHAR(20) CHECK (tipo IN ('checking', 'savings', 'wallet')),
  saldo NUMERIC(15,2) DEFAULT 0,
  criado_em TIMESTAMP DEFAULT now(),
  PRIMARY KEY (tenant_id, id),
  FOREIGN KEY (tenant_id) REFERENCES tenant(tenant_id)
);

-- Tabela: categorias
CREATE TABLE IF NOT EXISTS categorias (
  tenant_id VARCHAR(32),
  id UUID DEFAULT gen_random_uuid(),
  usuario_id UUID NOT NULL,
  nome VARCHAR(100) NOT NULL,
  tipo VARCHAR(20) CHECK (tipo IN ('receita', 'despesa')),
  cor VARCHAR(7),
  criado_em TIMESTAMP DEFAULT now(),
  PRIMARY KEY (tenant_id, id),
  FOREIGN KEY (tenant_id) REFERENCES tenant(tenant_id)
);

-- Tabela: transacoes
CREATE TABLE IF NOT EXISTS transacoes (
  tenant_id VARCHAR(32),
  id UUID DEFAULT gen_random_uuid(),
  usuario_id UUID NOT NULL,
  conta_id UUID NOT NULL,
  categoria_id UUID NOT NULL,
  tipo VARCHAR(20) CHECK (tipo IN ('receita', 'despesa', 'transferencia')),
  valor NUMERIC(15,2) NOT NULL,
  descricao TEXT,
  data_transacao DATE,
  criado_em TIMESTAMP DEFAULT now(),
  PRIMARY KEY (tenant_id, id),
  FOREIGN KEY (tenant_id) REFERENCES tenant(tenant_id)
);

-- ✅ Habilitar RLS em todas as tabelas
ALTER TABLE tenant ENABLE ROW LEVEL SECURITY;
ALTER TABLE tenant_usuarios ENABLE ROW LEVEL SECURITY;
ALTER TABLE contas ENABLE ROW LEVEL SECURITY;
ALTER TABLE categorias ENABLE ROW LEVEL SECURITY;
ALTER TABLE transacoes ENABLE ROW LEVEL SECURITY;
```

## 3️⃣ Configurar Variáveis de Ambiente

### Backend — `.env.local`

```bash
cd financas-mobile-api
cp .env.example .env.local
```

Edite `.env.local`:

```
SUPABASE_URL=https://seu-projeto.supabase.co
SUPABASE_SERVICE_ROLE_KEY=sua-service-role-key
SUPABASE_ANON_KEY=sua-anon-key
JWT_SECRET=seu-secret-super-seguro-aqui
PORT=3000
FRONTEND_URL=http://localhost:4200
NODE_ENV=development
```

### Frontend — `.env`

```bash
cd financas-mobile-web
cat > .env << EOF
NG_APP_API_URL=http://localhost:3000
EOF
```

## 4️⃣ Rodar Projeto

### Terminal 1 — Backend

```bash
cd financas-mobile-api
npm run dev
# 🚀 API rodando em http://localhost:3000
```

### Terminal 2 — Frontend

```bash
cd financas-mobile-web
npm start
# 🎨 App rodando em http://localhost:4200
```

## 5️⃣ Testar Endpoints

### Login/Register

```bash
# Register
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "senha123",
    "tenantId": "empresa001",
    "tenantDescription": "Minha Empresa",
    "ownerEmail": "owner@example.com"
  }'

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "senha123"
  }'
```

## 📋 Próximas Tarefas

- [ ] Implementar CRUD de contas (backend + frontend)
- [ ] Implementar CRUD de categorias
- [ ] Implementar CRUD de transações
- [ ] Implementar paginação corporativa
- [ ] Criar componentes PO UI
- [ ] Implementar Dashboard
- [ ] Testes unitários
- [ ] Deploy em Vercel

## 🔗 Links Úteis

- **Supabase Docs:** https://supabase.com/docs
- **NestJS Docs:** https://docs.nestjs.com
- **Angular Docs:** https://angular.io/docs
- **PO UI Docs:** https://po-ui.io

---

**Made with 🚀 by Dev Team**
