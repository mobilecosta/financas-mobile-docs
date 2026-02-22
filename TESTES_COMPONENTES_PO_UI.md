# Financas - Guia de Testes - Componentes PO UI

## ✅ Componentes Implementados

Este guia descreve como testar todos os componentes PO UI criados para a aplicação Financas.

## 1. Testando Autenticação

### 1.1 Login
```
URL: http://localhost:4200/auth/login
- Email: seu-email@example.com
- Senha: senha123

Esperado: Redireciona para /dashboard após sucesso
```

### 1.2 Registro
```
URL: http://localhost:4200/auth/register
- Email: novo-usuario@example.com
- Senha: senha123
- Confirmar Senha: senha123

Esperado: Cria novo tenant e redireciona para /auth/login
```

## 2. Testando Dashboard

```
URL: http://localhost:4200/dashboard
Esperado:
- ✅ Exibe saldo atual (soma de todas as contas)
- ✅ Total de receitas do mês
- ✅ Total de despesas do mês
- ✅ Tabela de despesas por categoria (com cores)
- ✅ Tabela de fluxo mensal (últimos 12 meses)
- ✅ Loading state enquanto carrega dados

Testando:
1. Acesse o dashboard
2. Verifique se os números correspondem aos dados cadastrados
3. Teste o reload da página (deve manter dados)
```

## 3. Testando Contas (CRUD)

### 3.1 Listar Contas
```
URL: http://localhost:4200/contas
Esperado:
- ✅ Tabla com colunas: Nome, Tipo, Saldo, Data criação
- ✅ Botão "Nova Conta"
- ✅ Busca por nome
- ✅ Paginação anterior/próxima
- ✅ Ações: Editar, Deletar

Testando:
1. Clique em "Nova Conta"
2. Volte para verificar a busca
3. Navegue entre páginas
4. Clique em Editar de uma conta
5. Clique em Deletar (confirme)
```

### 3.2 Criar Conta
```
URL: http://localhost:4200/contas/new
Preencher:
- Nome: "Minha Conta Corrente"
- Tipo: "Conta Corrente" ✓
- Saldo Inicial: R$ 1000,00

Esperado:
- ✅ Campos obrigatórios validados
- ✅ Botões: Cancelar, Criar
- ✅ Após criar: redireciona para /contas
- ✅ Nova conta aparece na lista
```

### 3.3 Editar Conta
```
URL: http://localhost:4200/contas/{id}/edit
Esperado:
- ✅ Carrega dados da conta
- ✅ Campo "Saldo Inicial" desabilitado
- ✅ Pode editar: Nome, Tipo
- ✅ Botões: Cancelar, Atualizar
- ✅ Após atualizar: redireciona para /contas
```

## 4. Testando Categorias (CRUD)

### 4.1 Listar Categorias
```
URL: http://localhost:4200/categorias
Esperado:
- ✅ Layout em cards (3 colunas)
- ✅ Cada card mostra: Nome, Tipo (emoji), Cor
- ✅ Botão "Nova Categoria"
- ✅ Filtros: Busca por nome, Tipo (Receita/Despesa)
- ✅ Paginação anterior/próxima

Testando:
1. Filtre por "Receita"
2. Filtre por "Despesa"
3. Busque por nome
4. Clique em Editar
5. Clique em Deletar
```

### 4.2 Criar Categoria
```
URL: http://localhost:4200/categorias/new
Preencher:
- Nome: "Alimentação"
- Tipo: "Despesa" ✓
- Cor: Clique no seletor de cores

Esperado:
- ✅ Color picker funciona
- ✅ Display da cor selecionada
- ✅ Validação: Hex format (#XXXXXX)
- ✅ Após criar: redireciona para /categorias
```

### 4.3 Editar Categoria
```
URL: http://localhost:4200/categorias/{id}/edit
Esperado:
- ✅ Carrega dados da categoria
- ✅ Color picker mostra cor atual
- ✅ Pode editar todos os campos
- ✅ Após atualizar: redireciona para /categorias
```

## 5. Testando Transações (CRUD)

### 5.1 Listar Transações
```
URL: http://localhost:4200/transacoes
Esperado:
- ✅ Tabla com colunas: Data, Descrição, Tipo (badge), Valor
- ✅ Cores por tipo: 
     - Receita: ✅ Verde
     - Despesa: ✅ Vermelho
     - Transferência: ✅ Azul
- ✅ Botão "Nova Transação"
- ✅ Filtros avançados: Tipo, Data Início/Fim, Busca
- ✅ Paginação com total de registros

Testando:
1. Filtre por tipo "Receita"
2. Filtre por data range
3. Busque por descrição
4. Clique em Editar
5. Clique em Deletar
```

### 5.2 Criar Transação
```
URL: http://localhost:4200/transacoes/new
Preencher:
- Tipo: "Receita" (ou Despesa/Transferência)
- Conta: Selecione uma conta
- Categoria: Selecione categoria (não obrigatório para transferências)
- Valor: R$ 100,00
- Descrição: "Venda de produto"
- Data: Hoje

Esperado:
- ✅ Select de contas carrega dinamicamente
- ✅ Select de categorias carrega dinamicamente
- ✅ Campo "Categoria" desaparece se tipo = "transferencia"
- ✅ Validação: Valor > 0
- ✅ Datepicker funciona
- ✅ Após registrar: redireciona para /transacoes
- ✅ Saldo da conta é atualizado
```

### 5.3 Editar Transação
```
URL: http://localhost:4200/transacoes/{id}/edit
Esperado:
- ✅ Carrega dados da transação
- ✅ Pode editar todos os campos
- ✅ Após atualizar: redireciona para /transacoes
2- ✅ Saldo recalculado
```

## 6. Testando Navegação (Shell)

```
Esperado:
- ✅ Menu lateral com itens: Dashboard, Contas, Categorias, Transações
- ✅ Toolbar com "Bem-vindo, {email}"
- ✅ Botão Logout funciona
- ✅ Após logout: redireciona para /auth/login
- ✅ Gaurds: Rotas protegidas nécessitam login
```

## 7. Testando Guard de Autenticação

```
1. Faça logout
2. Tente acessar http://localhost:4200/dashboard
   Esperado: ✅ Redireciona para /auth/login
   
3. Acesse /auth/login
4. Tente acessar http://localhost:4200/contas
   Esperado: ✅ Funciona (mantém na rota pública)
```

## 8. Validações a Testar

### 8.1 Campos Obrigatórios
- [ ] Deixar campo vazio e tentar enviar (deve bloquear botão ou mostrar erro)
- [ ] Email deve ter formato válido
- [ ] Senhas devem conferir em registro

### 8.2 Format Validations
- [ ] Hex color em categorias: Aceita #XXXXXX, rejeita formatos inválidos
- [ ] Números: Rejeita letras, aceita decimais

### 8.3 Business Logic
- [ ] Criar transação deve chamar GET de contas e categorias
- [ ] Dashboard deve somar todos os saldos
- [ ] Filtros cumulativos: data range + tipo + busca funcionam juntos

## 9. Checklist de Bugs Comuns

- [ ] Botões desabilitados enquanto loading
- [ ] Alertas de erro mostram mensagens úteis
- [ ] Cancelar volta para a lista correta
- [ ] Router outlets funcionam (componentes carregam)
- [ ] Estilos po-ui aplicados corretamente
- [ ] Responsividade: po-row, po-md-* funcionam em mobile

## 10. Performance

- [ ] Lazy loading: Componentes carregam on-demand
- [ ] Paginação: Lista com muitos itens funciona sem travamentos
- [ ] Recarregar página: Estado mantido (localStorage)

## Backend Requerido

Para testar completamente, certifique-se de que:

1. **Servidor NestJS rodando** em http://localhost:3000
2. **Banco Supabase configurado** com tabelas:
   - tenant
   - tenant_usuarios
   - contas
   - categorias
   - transacoes

3. **Endpoints disponíveis**:
   - POST /api/auth/login
   - POST /api/auth/register
   - GET /api/contas
   - POST/PUT/DELETE /api/contas/:id
   - GET /api/categorias
   - POST/PUT/DELETE /api/categorias/:id
   - GET /api/transacoes
   - POST/PUT/DELETE /api/transacoes/:id
   - GET /api/dashboard

## Troubleshooting

### Erro: "API not found" ou CORS
- [ ] Verificar se backend está rodando em http://localhost:3000
- [ ] Verificar environment.ts tem apiUrl correto
- [ ] CORS habilitado no NestJS

### Erro: "Token expirado"
- [ ] Refresh token implementado no auth.interceptor
- [ ] Testar login novamente

### Componente não carrega
- [ ] Verificar console para erros
- [ ] Verificar se o componente está exportado corretamente
- [ ] Verificar lazy loading routes

### Form não submite
- [ ] Validations estão ativas (form.invalid)?
- [ ] Campos obrigatórios preenchidos?
- [ ] Verificar console para erros

