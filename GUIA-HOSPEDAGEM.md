# 🚀 Guia de Hospedagem - Gerador de Sites de Saúde

## 📋 O que o sistema faz

Este painel permite gerar sites profissionais de saúde automaticamente a partir de dados do CNPJ. Cada site gerado é único, com:

- ✅ Dados reais da empresa extraídos automaticamente
- ✅ Cores e fontes randomizadas (8 paletas diferentes)
- ✅ Ordem de seções embaralhada
- ✅ Páginas de Política de Privacidade e Termos de Uso personalizadas
- ✅ Download em ZIP pronto para hospedar
- ✅ Geração em menos de 10 segundos

---

## 🌐 Opções de Hospedagem Gratuita

### Opção 1: Vercel (Recomendado - Mais Fácil)

**Vantagens:** Gratuito, rápido, SSL automático, fácil de usar

**Passo a passo:**

1. Acesse [vercel.com](https://vercel.com)
2. Clique em "Sign Up" e faça login com GitHub
3. No painel do Vercel, clique em "Add New" → "Project"
4. Importe seu projeto (ou faça upload manual)
5. Configure as variáveis de ambiente (veja seção abaixo)
6. Clique em "Deploy"
7. Pronto! Seu site estará no ar em 2 minutos

**Deploy via CLI (alternativa):**
```bash
npm i -g vercel
cd gerador-sites-saude
vercel
```

---

### Opção 2: Render

**Vantagens:** Gratuito, banco de dados incluído, fácil configuração

**Passo a passo:**

1. Acesse [render.com](https://render.com)
2. Crie uma conta gratuita
3. Clique em "New +" → "Web Service"
4. Conecte seu repositório GitHub ou faça upload
5. Configure:
   - **Build Command:** `pnpm install && pnpm build`
   - **Start Command:** `pnpm start`
6. Adicione as variáveis de ambiente
7. Clique em "Create Web Service"

---

### Opção 3: Railway

**Vantagens:** $5 de crédito grátis por mês, muito rápido

**Passo a passo:**

1. Acesse [railway.app](https://railway.app)
2. Faça login com GitHub
3. Clique em "New Project" → "Deploy from GitHub repo"
4. Selecione seu repositório
5. Railway detectará automaticamente Node.js
6. Adicione as variáveis de ambiente
7. Deploy automático!

---

## 🔐 Variáveis de Ambiente Necessárias

O sistema já vem pré-configurado com as variáveis do Manus. Se você hospedar fora do Manus, precisará configurar:

```env
# Banco de dados (obrigatório)
DATABASE_URL=mysql://user:password@host:port/database

# Autenticação (já configurado no Manus)
JWT_SECRET=seu-secret-aqui
OAUTH_SERVER_URL=https://api.manus.im
VITE_OAUTH_PORTAL_URL=https://portal.manus.im

# Storage S3 (para salvar os ZIPs)
BUILT_IN_FORGE_API_URL=sua-api-url
BUILT_IN_FORGE_API_KEY=sua-api-key
```

**Nota:** Se você está usando o Manus, todas essas variáveis já estão configuradas automaticamente!

---

## 📦 Como Usar o Painel

### 1. Acesse o painel
Abra o link do seu site hospedado

### 2. Faça login
Clique em "Entrar para Começar"

### 3. Gere um site
- Cole o link do CNPJ.biz (ex: `https://cnpj.biz/61528665000167`)
- **OU** cole apenas o CNPJ (ex: `61528665000167`)
- Clique em "Gerar Site"

### 4. Aguarde 5-10 segundos
O sistema irá:
- Consultar os dados da empresa
- Gerar um template único
- Criar páginas legais personalizadas
- Empacotar tudo em ZIP

### 5. Download automático
O ZIP será baixado automaticamente e também ficará salvo no histórico

---

## 🎨 Como Funciona a Randomização

Cada site gerado é único porque o sistema randomiza:

### Cores (8 paletas diferentes)
- Azul profissional
- Verde saúde
- Roxo moderno
- Laranja vibrante
- Vermelho confiável
- E mais 3 variações

### Fontes (10 opções do Google Fonts)
- Roboto
- Open Sans
- Lato
- Montserrat
- Poppins
- Inter
- Work Sans
- E mais 3 opções

### Estrutura
- Ordem dos cards de serviços embaralhada
- ID único para cada geração
- Timestamps diferentes

---

## 🛠️ Comandos Úteis (Desenvolvimento Local)

```bash
# Instalar dependências
pnpm install

# Rodar em desenvolvimento
pnpm dev

# Aplicar mudanças no banco de dados
pnpm db:push

# Build para produção
pnpm build

# Iniciar em produção
pnpm start
```

---

## 📊 Estrutura do Projeto

```
gerador-sites-saude/
├── client/              # Frontend React
│   └── src/
│       ├── pages/       # Página principal
│       └── components/  # Componentes UI
├── server/              # Backend Node.js
│   ├── cnpjScraper.ts   # Extração de dados (ReceitaWS API)
│   ├── zipGenerator.ts  # Geração do ZIP
│   ├── randomizer.ts    # Randomização de elementos
│   ├── legalGenerator.ts # Páginas legais
│   └── routers.ts       # Rotas tRPC
├── drizzle/             # Schema do banco de dados
├── template-saude/      # Template base do site
└── storage/             # Helpers S3
```

---

## 🔍 API Utilizada

**ReceitaWS** - API pública e gratuita para consulta de CNPJ
- URL: `https://www.receitaws.com.br/v1/cnpj/{cnpj}`
- Limite: 3 requisições por minuto (gratuito)
- Dados retornados: razão social, endereço, capital social, situação

**Alternativa:** Se precisar de mais requisições, pode usar:
- BrasilAPI: `https://brasilapi.com.br/api/cnpj/v1/{cnpj}`
- Minha Receita: `https://minhareceita.org/{cnpj}`

---

## ⚠️ Limitações e Considerações

### Limitações da API ReceitaWS
- 3 requisições por minuto (plano gratuito)
- Se ultrapassar, aguarde 1 minuto
- Dados podem estar desatualizados (atualização mensal)

### Tamanho dos ZIPs
- Cada ZIP tem aproximadamente 4-5 MB
- Inclui todos os assets (CSS, JS, fonts, images)
- Certifique-se de ter espaço no S3

### Aprovação do Google
- Cada site tem design único (cores, fontes, ordem)
- Páginas legais personalizadas incluídas
- Recomenda-se adicionar conteúdo único adicional
- Evite gerar muitos sites do mesmo CNPJ

---

## 🎯 Próximos Passos Recomendados

1. **Hospedar o painel** em uma das plataformas sugeridas
2. **Testar a geração** com diferentes CNPJs
3. **Verificar os ZIPs gerados** antes de usar
4. **Adicionar conteúdo único** aos sites gerados
5. **Configurar domínio próprio** (opcional)

---

## 💡 Dicas de Uso

### Para melhor aprovação do Google:
- Gere sites apenas para empresas reais
- Adicione conteúdo único em cada site
- Use imagens diferentes (substitua os placeholders)
- Adicione mais páginas (blog, sobre, contato)
- Configure Google Analytics em cada site

### Para otimizar a geração:
- Use CNPJs de empresas ativas
- Verifique os dados antes de publicar
- Mantenha backup dos ZIPs gerados
- Teste em diferentes navegadores

---

## 📞 Suporte

Se tiver dúvidas ou problemas:
1. Verifique os logs do servidor
2. Teste a API do ReceitaWS manualmente
3. Confirme que as variáveis de ambiente estão corretas
4. Verifique se o banco de dados está acessível

---

## 🎉 Pronto!

Seu painel está pronto para uso. Basta hospedar e começar a gerar sites profissionais automaticamente!

**Tempo estimado de setup:** 10-15 minutos
**Tempo de geração por site:** 5-10 segundos
**Sites únicos gerados:** Infinitos! 🚀

