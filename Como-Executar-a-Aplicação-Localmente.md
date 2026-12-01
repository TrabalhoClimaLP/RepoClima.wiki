Para rodar o **Paondi?** localmente em modo de desenvolvimento, é necessário iniciar o servidor back-end (API em Go) e o servidor front-end (interface React/Vite) em dois terminais separados.

### Pré-requisitos
* **Go 1.24+** instalado e configurado no `PATH` do sistema (não exige instalação de pacotes externos nem `go get`).
* **Node.js 22.12+** (ou **24 LTS**) com `npm` instalado.
* **Chave da TomTom API** (opcional para o mapa básico, mas necessária para busca de estabelecimentos, horários de funcionamento e trânsito ao vivo).

---

### Passo 1 — Configurar variáveis de ambiente
Na pasta `backend/`, crie o arquivo `.env.local` (ou copie de `.env.example`) e informe sua chave da TomTom com permissão para **Search API** e **Traffic API**:

```sh
cp backend/.env.example backend/.env.local
```

Edite `backend/.env.local` e adicione:

```dotenv
TOMTOM_API_KEY=sua_chave_tomtom
```

*(Opcional)* Se desejar utilizar o renderizador **Mapbox GL JS** em vez do fallback gratuito **MapLibre + OpenFreeMap**, configure também um token público no front-end:

```sh
cp frontend/.env.example frontend/.env.local
```

Edite `frontend/.env.local` com:

```dotenv
VITE_MAPBOX_TOKEN=pk.seu_token_publico
```

---

### Passo 2 — Iniciar o Back-end (Terminal 1)
A partir da raiz do repositório, entre na pasta `backend` e inicie o servidor Go:

```sh
cd backend
go run .
```

O servidor será iniciado em `http://127.0.0.1:8080`. Mantenha esse terminal aberto.

---

### Passo 3 — Iniciar o Front-end (Terminal 2)
Em um segundo terminal, a partir da raiz do repositório, instale as dependências do front-end e inicie o servidor de desenvolvimento Vite:

```sh
cd frontend
npm ci
npm run dev
```

*(Alternativamente, você pode usar `make install` na raiz e depois rodar `make backend` e `make frontend` em terminais separados.)*

---

### Passo 4 — Acessar o Aplicativo
1. Abra o navegador em **`http://localhost:5173`** (o Vite encaminha automaticamente as chamadas `/api` para o back-end na porta `8080`).
2. Quando solicitado pelo navegador, **permita o acesso à localização (GPS)** para que o aplicativo calcule rotas, horários de chegada e alertas de saída a partir da sua posição real.

---

### Build de Produção (Execução Unificada)
Caso queira compilar o front-end e servi-lo diretamente pelo binário do back-end em uma única porta (`http://localhost:8080`):

```sh
make build
cd backend
./bin/repoclima
```

---

### Rodando os testes
Com o back-end e o front-end instalados, a partir da raiz do repositório:

```sh
make check        # go vet, testes do Go com -race, testes do Vitest e build
```

Ou separadamente:

```sh
cd backend && go vet ./... && go test -race ./...
cd frontend && npm test          # testes unitários (Vitest)
cd frontend && npm run test:e2e  # testes de ponta a ponta (Playwright)
```

Os testes do Go simulam todas as APIs externas com `httptest` e rodam sem internet nem chave do TomTom.

---

### Depois de atualizar o código
Depois de um `git pull`, **reinicie o back-end** (`Ctrl+C` e `go run .` de novo): o servidor que já estava rodando continua com o código antigo, e o app passa a mostrar dados com as regras anteriores (por exemplo, a regra antiga da chuva).
