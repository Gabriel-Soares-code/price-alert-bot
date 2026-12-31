# Price Alert Bot

Bot em Node.js que acompanha rotas aéreas entre Brasil e Europa e envia alertas de preço pelo Telegram quando a passagem cai abaixo do valor máximo definido para cada rota.

![status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![node](https://img.shields.io/badge/node-%3E%3D18-brightgreen)

---

## 📋 Sobre

Acompanhar preço de passagem manualmente é inviável, e promoção boa dura horas. Este bot resolve isso: você cadastra uma rota com um valor-teto, ele verifica os preços periodicamente e avisa no Telegram assim que encontra algo abaixo da meta — com botões que levam direto para as buscas no Google Flights e no Skyscanner.

**Funcionalidades:**

- Cadastro de alertas por rota (origem, destino, data e preço máximo)
- Verificação automática a cada 30 minutos, com checagem imediata ao subir o servidor
- Rota HTTP para disparar uma verificação manual quando quiser
- Notificação no Telegram com formatação HTML, economia calculada em reais e percentual, e botões inline
- Controle de repetição: só notifica quando o preço muda em relação à última verificação
- Um erro em uma rota não interrompe a verificação das demais
- Persistência dos alertas em arquivo JSON

Projeto construído durante a trilha de **Desenvolvimento Back-End e APIs** (111 etapas), aplicando na prática HTTP, Express, roteamento, variáveis de ambiente, agendamento de tarefas e integração com o Telegram.

> **Sobre os preços:** a consulta é simulada. O módulo `src/services/flights.js` mantém uma tabela de preços-base por rota (`BSB-MAD`, `PMW-MAD` etc.) e devolve esse valor com uma variação aleatória — não há chamada a nenhuma API de passagens. O fluxo de alerta, a persistência e a notificação são reais; só a fonte do preço é local. Trocar a simulação por uma API real exige mudar apenas esse arquivo.

---

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Runtime | Node.js (CommonJS) |
| Framework HTTP | Express 5 |
| Bot | node-telegram-bot-api |
| Agendamento | `setInterval` nativo |
| Requisições HTTP | `fetch` nativo (Node 18+) e axios |
| Configuração | dotenv |
| Consulta de preços | Simulação local (sem API externa) |
| Persistência | `fs` nativo + JSON |
| Outros | better-sqlite3, cors, nodemailer *(instalados, ainda não em uso)* |
| Desenvolvimento | nodemon |

---

## 🚀 Como rodar localmente

### Pré-requisitos

- Node.js 18 ou superior
- Um bot criado no Telegram, com token obtido via [@BotFather](https://t.me/BotFather)
- Um `chat_id` para onde as notificações serão enviadas

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/Gabriel-Soares-code/price-alert-bot.git
cd price-alert-bot

# 2. Instale as dependências
npm install

# 3. Crie o arquivo .env na raiz com as variáveis da seção abaixo

# 4. Suba o servidor
npm start
```

Saída esperada no terminal:

```
Servidor rodando em http://localhost:3000
⏱️ Agendador ativo! Checando a cada 30 minutos.
🔍 [Scheduler] Verificando voos para a Espanha...
```

---

## 📡 Rotas da API

### `GET /`

Verifica se o servidor está no ar e informa quantos alertas estão cadastrados.

```bash
curl http://localhost:3000/
```

```json
{
  "ok": true,
  "message": "Bot de alertas de passagens está rodando 🚀",
  "totalAlerts": 10
}
```

### `GET /checar-agora`

Dispara uma verificação de preços imediatamente, sem esperar o ciclo automático.

```bash
curl http://localhost:3000/checar-agora
```

```json
{
  "ok": true,
  "message": "Verificação executada com sucesso!"
}
```

### `POST /alertas/voo`

Cadastra um novo alerta de passagem. Todos os campos do corpo são obrigatórios.

```bash
curl -X POST http://localhost:3000/alertas/voo \
  -H "Content-Type: application/json" \
  -d '{
    "origin": "PMW",
    "destination": "MAD",
    "departureDate": "Qualquer data",
    "maxPrice": 3800
  }'
```

```json
{
  "ok": true,
  "alerta": {
    "id": "1766875200000",
    "type": "flight",
    "origin": "PMW",
    "destination": "MAD",
    "departureDate": "Qualquer data",
    "maxPrice": 3800,
    "lastPrice": null,
    "active": true,
    "createdAt": "2026-12-27T18:00:00.000Z"
  }
}
```

O `id` é gerado com `Date.now()`. `origin` e `destination` são convertidos para maiúsculas automaticamente, então `pmw` e `PMW` dão no mesmo resultado.

Resposta quando falta campo obrigatório — status `400`:

```json
{
  "ok": false,
  "error": "Campos obrigatórios: origin, destination, departureDate, maxPrice"
}
```

---

## ⚙️ Variáveis de ambiente

Crie um `.env` na raiz do projeto. **Nunca** versione esse arquivo: token exposto dá controle total do bot a terceiros.

| Variável | Descrição | Obrigatória |
|---|---|---|
| `TELEGRAM_BOT_TOKEN` | Token do bot, obtido com o @BotFather | Sim |
| `TELEGRAM_CHAT_ID` | ID do chat que recebe os alertas | Sim |
| `PORT` | Porta do servidor Express (padrão: 3000) | Não |

Se `TELEGRAM_BOT_TOKEN` ou `TELEGRAM_CHAT_ID` não estiverem definidos, o envio falha com a mensagem: `TELEGRAM_BOT_TOKEN ou TELEGRAM_CHAT_ID não definidos no .env`.

---

## 📁 Estrutura do projeto

```
price-alert-bot/
├── src/
│   ├── index.js            # servidor Express, rotas e inicialização
│   ├── db.js               # readAlerts, addFlightAlert, updateAlertPrice
│   ├── scheduler.js        # checkFlightAlerts e startScheduler
│   └── services/
│       ├── flights.js      # searchFlightPrice — consulta de preços
│       └── notifier.js     # sendMessage — envio pelo Telegram
├── alerts.json             # persistência dos alertas cadastrados
├── test-buttons.js         # teste isolado do envio com botões inline
├── package.json
└── .gitignore
```

---

## 🔄 Como funciona por dentro

**Ciclo de verificação** (`src/scheduler.js`)

1. Ao subir o servidor, `startScheduler(30)` roda uma verificação imediata e agenda as próximas a cada 30 minutos via `setInterval`.
2. `checkFlightAlerts()` lê os alertas de `alerts.json` e filtra os que são do tipo `flight` e estão `active`.
3. Para cada alerta, chama `searchFlightPrice(origin, destination, departureDate)`, que devolve preço, companhia aérea e data.
4. Se o preço retornado for **menor ou igual** ao `maxPrice` da rota, e **diferente** do último preço registrado, monta e envia a notificação.
5. Em seguida, `updateAlertPrice()` grava o novo preço — aconteça ou não a notificação.
6. Cada rota roda dentro do seu próprio `try/catch`: uma falha de consulta não derruba a verificação das outras.

**A notificação** (`src/services/notifier.js`)

Mensagem em HTML com rota, data, companhia aérea, preço atual, meta, economia em reais e percentual, e hora da atualização. Os botões inline são montados por rota, com `encodeURIComponent` nos códigos de aeroporto, apontando para o Google Flights e o Skyscanner.

O controle de repetição é o que evita spam: o bot só avisa quando o preço **muda**. Se a passagem segue no mesmo valor, ele atualiza o registro em silêncio.

---

## 🧪 Testando o envio de mensagens

O `test-buttons.js` envia uma mensagem de exemplo com os botões inline, sem depender da consulta de preços. Serve para validar token e `chat_id` logo na configuração.

```bash
node test-buttons.js
```

Saída esperada: `TESTE_BOTOES_ENVIADO_COM_SUCESSO`

---

## 🗺️ Próximos passos

- Testes automatizados para as rotas e para a lógica de comparação de preços
- Migrar a persistência de JSON para SQLite (a dependência já está instalada)
- Restringir o CORS às origens necessárias
- Envio de relatório periódico por e-mail com o nodemailer
- Deploy com as variáveis de ambiente configuradas em produção

---

## 📄 Licença

ISC

---

## 👤 Autor

Gabriel Soares Parrião
🔗 [GitHub](https://github.com/Gabriel-Soares-code) · 💼 [LinkedIn](https://linkedin.com/in/gabriel-s-)
