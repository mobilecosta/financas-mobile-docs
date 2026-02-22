# 💰 Financas - SaaS Multi-tenant Financial Control System

> Uma plataforma moderna para gestão financeira pessoal e empresarial com arquitetura de software de classe corporativa.

## 📚 Documentação

Veja os arquivos de documentação para mais detalhes:

- **[RESUMO_COMPONENTES_PO_UI.md](./RESUMO_COMPONENTES_PO_UI.md)** - Visão geral dos componentes criados
- **[COMPONENTES_PO_UI.md](./COMPONENTES_PO_UI.md)** - Detalhes técnicos dos componentes
- **[TESTES_COMPONENTES_PO_UI.md](./TESTES_COMPONENTES_PO_UI.md)** - Guia completo de testes
- **[QUICKSTART.md](./QUICKSTART.md)** - Setup inicial e configuração

## 🎯 Características

### Backend (NestJS)
- ✅ API RESTful com Clean Architecture
- ✅ Autenticação JWT com Passport
- ✅ Multi-tenant com isolamento de dados
- ✅ Validação de DTOs com class-validator
- ✅ Paginação corporativa (PO UI pattern)
- ✅ CRUD completo para:
  - Contas (checking, savings, wallet)
  - Categorias (receita, despesa)
  - Transações (receita, despesa, transferência)
  - Dashboard (agregação de dados)

### Frontend (Angular 19)
- ✅ Arquitetura com Standalone Components + Signals
- ✅ Componentes PO UI corporativos
- ✅ Validação de formulários com ReactiveForms
- ✅ JWT Interceptor para autenticação
- ✅ Auth Guard para rotas protegidas
- ✅ Lazy Loading de módulos
- ✅ State Management com Signals
- ✅ Full CRUD com busca, filtros, paginação

### Database (Supabase)
- ✅ PostgreSQL com RLS (Row Level Security)
- ✅ Tabelas:
  - tenant (identificador único do SaaS)
  - tenant_usuarios (usuários por tenant)
  - contas (contas financeiras)
  - categorias (categorias de transações)
  - transacoes (transações financeiras)

### Segurança
- ✅ JWT Bearer Token
- ✅ Tenant isolation automática
- ✅ Row Level Security (RLS) no banco
- ✅ CORS configurado
- ✅ Helmet para headers seguro
- ✅ Validação de entrada (DTOs)

## 🚀 Tech Stack

### Backend
```
NestJS 10.x
├── TypeScript 5.x
├── Passport (JWT)
├── Supabase (PostgreSQL)
├── class-validator
└── helmet, cors
```

### Frontend
```
Angular 19.x
├── TypeScript 5.x (Strict mode)
├── PO UI (Componentes corporativos)
├── RxJS 7.x
├── Reactive Forms
└── Angular Router (Lazy loading)
```

### DevOps
```
Vercel (Deployment)
├── Frontend: Next.js/Vercel
└── Backend: NestJS (Buildpack)
```

## 📦 Estrutura do Projeto

```
financas/
├── backend/                          # API NestJS
│   ├── src/
│   │   ├── features/
│   │   │   ├── auth/               # Autenticação (login, register, jwt)
│   │   │   ├── contas/             # CRUD de contas
│   │   │   ├── categorias/         # CRUD de categorias
│   │   │   ├── transacoes/         # CRUD de transações (com validação cruzada)
│   │   │   └── dashboard/          # Agregação de dados
│   │   ├── shared/
│   │   │   ├── guards/             # JWT Guard
│   │   │   ├── decorators/         # @CurrentUser decorator
│   │   │   ├── infrastructure/     # Supabase Provider
│   │   │   └── filters/            # Global exception filters
│   │   ├── main.ts                 # Entrada (Helmet, CORS)
│   │   └── app.module.ts           # Módulos
│   ├── .env.local                  # Credenciais
│   ├── vercel.json                 # Config Vercel
│   └── package.json
│
├── frontend/                         # Frontend Angular
│   ├── src/
│   │   ├── app/
│   │   │   ├── features/           # Componentes por feature
│   │   │   │   ├── auth/           # Login, Register
│   │   │   │   ├── dashboard/      # Dashboard com KPIs
│   │   │   │   ├── contas/         # List, Create, Edit
│   │   │   │   ├── categorias/     # List, Create, Edit
│   │   │   │   └── transacoes/     # List, Create, Edit
│   │   │   ├── shared/
│   │   │   │   └── layouts/        # Shell (Menu, Toolbar)
│   │   │   ├── core/
│   │   │   │   ├── services/       # Auth, Conta, Categoria, Transacao, Dashboard
│   │   │   │   ├── guards/         # Auth Guard
│   │   │   │   ├── interceptors/   # JWT Interceptor
│   │   │   │   └── models.ts       # Interfaces
│   │   │   └── app.routes.ts       # Rotas com lazy loading
│   │   ├── environments/           # Configuração por ambiente
│   │   └── main.ts
│   ├── angular.json
│   ├── tsconfig.json
│   └── package.json
│
├── vercel.json                      # Configuração monorepo Vercel
├── package.json                     # Root package.json
├── README.md                        # Este arquivo
├── QUICKSTART.md                    # Setup inicial
├── COMPONENTES_PO_UI.md             # Tecnico dos componentes
├── RESUMO_COMPONENTES_PO_UI.md      # Visão geral
└── TESTES_COMPONENTES_PO_UI.md      # Guia de testes
```

## 🔧 Setup & Instalação

### Pré-requisitos
- Node.js 18+ e npm 9+
- Conta Supabase com banco PostgreSQL
- Conta Vercel (opcional, para deployment)

### 1. Clone o repositório
```bash
git clone <repo-url>
cd financas
```

### 2. Instale dependências
```bash
npm install
```

### 3. Configure variáveis de ambiente

#### Backend (.env.local)
```env
# Supabase
SUPABASE_URL=https://project.supabase.co
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
SUPABASE_ANON_KEY=your_anon_key

# JWT
JWT_SECRET=your_jwt_secret

# Server
PORT=3000
FRONTEND_URL=http://localhost:4200
```

#### Frontend (src/environments/environment.ts)
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000'
};
```

### 4. Execute o banco de dados SQL
Veja [QUICKSTART.md](./QUICKSTART.md) para o script SQL completo.

### 5. Inicie os servidores

**Terminal 1 - Backend:**
```bash
cd financas-mobile-api
npm run start:dev
# Rodando em http://localhost:3000
```

**Terminal 2 - Frontend:**
```bash
cd financas-mobile-web
npm start
# Rodando em http://localhost:4200
```

## 📋 API Endpoints

### Autenticação
```
POST /api/auth/login           # Login
POST /api/auth/register        # Registrar
POST /api/auth/refresh         # Refresh token
POST /api/auth/logout          # Logout
```

### Contas
```
GET    /api/contas             # Listar (paginado)
GET    /api/contas/:id         # Detalhe
POST   /api/contas             # Criar
PUT    /api/contas/:id         # Atualizar
DELETE /api/contas/:id         # Deletar
```

### Categorias
```
GET    /api/categorias         # Listar
GET    /api/categorias/:id     # Detalhe
POST   /api/categorias         # Criar
PUT    /api/categorias/:id     # Atualizar
DELETE /api/categorias/:id     # Deletar
```

### Transações
```
GET    /api/transacoes         # Listar com filtros
GET    /api/transacoes/:id     # Detalhe
POST   /api/transacoes         # Criar
PUT    /api/transacoes/:id     # Atualizar
DELETE /api/transacoes/:id     # Deletar
```

### Dashboard
```
GET    /api/dashboard          # KPIs e agregações
```

## 🔐 Autenticação

A autenticação funciona via JWT Bearer Token:

1. **Register**: Cria novo tenant + usuário
2. **Login**: Retorna JWT access token (1h) + refresh token
3. **Interceptor**: Injeta `Authorization: Bearer <token>` em todas as requisições
4. **Refresh**: Cuando token expirar, usa refresh token para novo access token
5. **Guard**: Protege rotas autenticadas

## 🗄️ Schema de Banco de Dados

```sql
-- Tenants (SaaS)
CREATE TABLE tenant (
  tenant_id UUID PRIMARY KEY,
  descricao VARCHAR(255),
  criado_em TIMESTAMP DEFAULT now()
);

-- Usuários por Tenant
CREATE TABLE tenant_usuarios (
  tenant_id UUID,
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE,
  criado_em TIMESTAMP,
  FOREIGN KEY (tenant_id) REFERENCES tenant(tenant_id)
);

-- Contas Financeiras
CREATE TABLE contas (
  tenant_id UUID,
  id UUID,
  usuario_id UUID,
  nome VARCHAR(255),
  tipo VARCHAR(50),        -- 'checking', 'savings', 'wallet'
  saldo DECIMAL(12,2),
  criado_em TIMESTAMP,
  PRIMARY KEY (tenant_id, id),
  FOREIGN KEY (usuario_id) REFERENCES tenant_usuarios(id)
);

-- Categorias
CREATE TABLE categorias (
  tenant_id UUID,
  id UUID,
  usuario_id UUID,
  nome VARCHAR(255),
  tipo VARCHAR(50),        -- 'receita', 'despesa'
  cor VARCHAR(7),          -- Hex: #XXXXXX
  criado_em TIMESTAMP,
  PRIMARY KEY (tenant_id, id)
);

-- Transações
CREATE TABLE transacoes (
  tenant_id UUID,
  id UUID,
  usuario_id UUID,
  conta_id UUID,
  categoria_id UUID,
  tipo VARCHAR(50),        -- 'receita', 'despesa', 'transferencia'
  valor DECIMAL(12,2),
  descricao TEXT,
  data_transacao DATE,
  criado_em TIMESTAMP,
  PRIMARY KEY (tenant_id, id),
  FOREIGN KEY (conta_id) REFERENCES contas(id),
  FOREIGN KEY (categoria_id) REFERENCES categorias(id)
);

-- RLS Policies (Segurança)
ALTER TABLE contas ENABLE ROW LEVEL SECURITY;
ALTER TABLE categorias ENABLE ROW LEVEL SECURITY;
ALTER TABLE transacoes ENABLE ROW LEVEL SECURITY;

-- Políticas (usuário vê só seus dados)
CREATE POLICY "users_can_see_own_contas" ON contas
  FOR SELECT USING (
    auth.uid()::uuid = usuario_id AND
    tenant_id = (SELECT tenant_id FROM tenant_usuarios WHERE id = auth.uid()::uuid)
  );
-- ... similar para categorias e transacoes
```

## 🧪 Testes

Consulte [TESTES_COMPONENTES_PO_UI.md](./TESTES_COMPONENTES_PO_UI.md) para:
- Guia completo de testes manuais
- Fluxos de usuário
- Validações a testar
- Troubleshooting

## 🚀 Deployment

### Vercel (Recomendado)

1. Conecte o repositório no Vercel
2. Configure variáveis de ambiente em Settings
3. Deploy automático em push para `main`

**Frontend**: Vercel automatically detects Angular 19
**Backend**: Use Buildpack NestJS

Arquivo de config: [vercel.json](./vercel.json)

## 📊 Padrões de Código

### Backend
```typescript
// DTO com validação
export class CreateContaDto {
  @IsString() @IsNotEmpty() nome: string;
  @IsEnum(['checking', 'savings', 'wallet']) tipo: string;
  @IsNumber() @Min(0) saldoInicial: number;
}

// Service com lógica de negócio
export class ContasService {
  async list(tenantId: string, page: number...): Promise<PaginatedContasDto> {
    // Filtra por tenant + usuario
    // Implementa paginação
    // Retorna DTO estruturado
  }
}

// Controller com guards
export class ContasController {
  @UseGuards(JwtGuard)
  @Get()
  list(@CurrentUser() user, @Query() params) {
    // JWT Guard valida token
    // @CurrentUser extrai tenant_id e usuario_id
  }
}
```

### Frontend
```typescript
// Service com HttpClient
export class ContaService {
  list(params?: ListParams) {
    return this.http.get<PaginatedResponse<Conta>>(
      `${this.apiUrl}/api/contas`,
      { params }
    );
  }
}

// Component com Signals
export class ContasListComponent {
  contas = signal<Conta[]>([]);
  loading = signal(false);

  ngOnInit() {
    this.load();
  }

  load() {
    this.loading.set(true);
    this.contaService.list().subscribe(data => {
      this.contas.set(data.items);
      this.loading.set(false);
    });
  }
}

// Forma reativa sem subscribe
<div *ngFor="let conta of contas()">
  {{ conta.nome }}
</div>
```

## 🔄 Fluxo de Desenvolvimento

1. **Feature Branch**: `git checkout -b feature/nova-funcionalidade`
2. **Develop Localmente**: `npm run start:dev`
3. **Test Manually**: Veja guia de testes
4. **Commit**: `git commit -m "feat: descrição"`
5. **Push**: `git push origin feature/...`
6. **PR**: Abra pull request para `main`
7. **Deploy**: Merge automático deploya em Vercel

## 📞 Troubleshooting

### API Connection Error
```
❌ Error: Cannot GET http://localhost:3000/api/contas
✅ Solução: Certifique-se que backend está rodando em :3000
```

### CORS Error
```
❌ Access to XMLHttpRequest... blocked by CORS policy
✅ Solução: Backend tem Helmet + CORS configurados
```

### Token Expired
```
❌ 401 Unauthorized
✅ Solução: Refresh token automático implementado no interceptor
```

Veja [TESTES_COMPONENTES_PO_UI.md](./TESTES_COMPONENTES_PO_UI.md) para mais troubleshooting.

## 📈 Roadmap

- [ ] Gráficos e visualizações (Chart.js)
- [ ] Exportar dados (CSV, PDF)
- [ ] Notificações em tempo real (WebSocket)
- [ ] Mobile app (React Native)
- [ ] API GraphQL
- [ ] Testes automatizados (Jest, Cypress)
- [ ] CI/CD (GitHub Actions)
- [ ] Multi-idioma (i18n)
- [ ] Dark mode
- [ ] Relatórios avançados

## 📝 Conven ções de Código

- **Commits**: Convencional (`feat:`, `fix:`, `docs:`)
- **Branches**: `feature/`, `bugfix/`, `hotfix/`
- **Nomes**: camelCase para variáveis, PascalCase para classes
- **Imports**: Absolutos com aliases (`@app/`, `@features/`)

## 📄 Licença

MIT License - veja LICENSE file

## 👤 Autor

Desenvolvido com ❤️ para demonstrar Clean Architecture + Angular 19 + NestJS.

---

**Status**: ✅ Pronto para produção

Para começar: veja [QUICKSTART.md](./QUICKSTART.md)

