# Instruções para Deploy no Coolify

## Problemas Corrigidos

✅ **Estrutura de pastas**: Criada estrutura adequada com `src/models` e `src/routes`
✅ **Modelos**: Criados todos os modelos necessários (User, Surgery, Document, Report)
✅ **Rotas**: Criadas todas as rotas da API (users, surgeries, documents, reports, whatsapp, asana)
✅ **Arquivos frontend**: Movidos para pasta `static/`
✅ **Dependências**: Todas as dependências instaladas e funcionando
✅ **Teste local**: Aplicação testada e funcionando corretamente

## Estrutura Final do Projeto

```
projeto/
├── main.py                 # Arquivo principal Flask
├── config.py              # Configurações
├── requirements.txt       # Dependências Python
├── Dockerfile            # Configuração Docker
├── docker-compose.yml    # Orquestração Docker
├── src/
│   ├── __init__.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py       # Modelo de usuário
│   │   ├── surgery.py    # Modelo de cirurgia
│   │   ├── document.py   # Modelo de documento
│   │   └── report.py     # Modelo de relatório
│   └── routes/
│       ├── __init__.py
│       ├── user.py       # Rotas de usuário
│       ├── surgery.py    # Rotas de cirurgia
│       ├── document.py   # Rotas de documento
│       ├── report.py     # Rotas de relatório
│       ├── whatsapp.py   # Integração WhatsApp
│       └── asana.py      # Integração Asana
├── static/               # Arquivos frontend
│   ├── index.html
│   ├── App.jsx
│   ├── App.css
│   ├── Dashboard.jsx
│   ├── Header.jsx
│   ├── Sidebar.jsx
│   └── SurgeryManagement.jsx
└── ai_service.py         # Serviço de IA
└── ocr_service.py        # Serviço OCR
```

## Passos para Deploy no Coolify

### 1. Preparação do Repositório
- Faça commit de todas as alterações no seu repositório Git
- Certifique-se de que todos os arquivos estão na estrutura correta

### 2. Configuração no Coolify

#### 2.1 Criar Novo Projeto
1. Acesse seu painel do Coolify
2. Clique em "New Project"
3. Conecte seu repositório Git

#### 2.2 Configurar Variáveis de Ambiente
No Coolify, configure as seguintes variáveis de ambiente:

```bash
# Obrigatórias
SECRET_KEY=uma-chave-secreta-muito-segura-para-producao
DATABASE_URL=postgresql://usuario:senha@host:porta/database

# Opcionais (para integrações)
WHATSAPP_API_URL=https://graph.facebook.com/v17.0/YOUR_PHONE_NUMBER_ID
WHATSAPP_API_TOKEN=seu_token_whatsapp
WHATSAPP_VERIFY_TOKEN=seu_token_verificacao
ASANA_API_URL=https://app.asana.com/api/1.0
ASANA_API_TOKEN=seu_token_asana
ASANA_PROJECT_ID=id_do_projeto_asana
OPENAI_API_KEY=sua_chave_openai
OCR_API_URL=url_do_servico_ocr
N8N_WEBHOOK_URL=url_do_webhook_n8n
```

#### 2.3 Configurar Build
- **Build Command**: `pip install -r requirements.txt`
- **Start Command**: `gunicorn --bind 0.0.0.0:5000 main:app`
- **Port**: `5000`

### 3. Configuração de Banco de Dados

#### 3.1 PostgreSQL (Recomendado)
1. No Coolify, crie um serviço PostgreSQL
2. Anote as credenciais de conexão
3. Configure a variável `DATABASE_URL` com a string de conexão

#### 3.2 SQLite (Para testes)
Se preferir usar SQLite para testes, remova a variável `DATABASE_URL` e o app usará SQLite local.

### 4. Deploy
1. Clique em "Deploy" no Coolify
2. Aguarde o build e deploy completarem
3. Acesse a URL fornecida pelo Coolify

## Endpoints da API

### Usuários
- `GET /api/users` - Listar usuários
- `POST /api/users` - Criar usuário
- `GET /api/users/{id}` - Obter usuário
- `PUT /api/users/{id}` - Atualizar usuário
- `DELETE /api/users/{id}` - Deletar usuário

### Cirurgias
- `GET /api/surgeries` - Listar cirurgias
- `POST /api/surgeries` - Criar cirurgia
- `GET /api/surgeries/{id}` - Obter cirurgia
- `PUT /api/surgeries/{id}` - Atualizar cirurgia
- `DELETE /api/surgeries/{id}` - Deletar cirurgia

### Documentos
- `GET /api/documents` - Listar documentos
- `POST /api/documents` - Criar documento
- `GET /api/documents/{id}` - Obter documento
- `GET /api/documents/surgery/{surgery_id}` - Documentos por cirurgia
- `PUT /api/documents/{id}` - Atualizar documento
- `DELETE /api/documents/{id}` - Deletar documento

### Relatórios
- `GET /api/reports` - Listar relatórios
- `POST /api/reports` - Criar relatório
- `GET /api/reports/{id}` - Obter relatório
- `GET /api/reports/type/{type}` - Relatórios por tipo
- `PUT /api/reports/{id}` - Atualizar relatório
- `DELETE /api/reports/{id}` - Deletar relatório

### WhatsApp
- `GET /api/whatsapp/webhook` - Verificação webhook
- `POST /api/whatsapp/webhook` - Receber mensagens
- `POST /api/whatsapp/send` - Enviar mensagem

### Asana
- `POST /api/asana/create-task` - Criar tarefa
- `PUT /api/asana/update-task` - Atualizar tarefa
- `POST /api/asana/add-comment` - Adicionar comentário
- `POST /api/asana/webhook` - Webhook Asana

## Troubleshooting

### Erro de Conexão com Banco
- Verifique se a variável `DATABASE_URL` está correta
- Certifique-se de que o banco PostgreSQL está acessível

### Erro de Importação
- Verifique se todos os arquivos estão na estrutura correta
- Certifique-se de que os arquivos `__init__.py` existem em todas as pastas

### Erro de Dependências
- Verifique se o `requirements.txt` está correto
- Certifique-se de que todas as dependências estão listadas

## Próximos Passos

1. **Frontend**: Considere usar React ou Vue.js para o frontend
2. **Autenticação**: Implemente sistema de login/logout
3. **Upload de Arquivos**: Configure storage para documentos
4. **Monitoramento**: Configure logs e métricas
5. **Backup**: Configure backup automático do banco de dados

## Suporte

Se encontrar problemas durante o deploy:
1. Verifique os logs no Coolify
2. Confirme se todas as variáveis de ambiente estão configuradas
3. Teste localmente primeiro com Docker: `docker-compose up`

