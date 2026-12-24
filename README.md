# BinomoTradeBot

Sistema que recebia sinais de um canal do Telegram e os executava na corretora Binomo por uma extensão do Chrome. Desenvolvido em 2023, com o nome comercial Cash Alien.

## Como funciona

1. Um serviço em Python lê as mensagens do Telegram e extrai ativo, direção e tempo.
2. O backend recebe o sinal por webhook, grava no banco e o repassa em tempo real por Socket.IO.
3. A extensão do cliente recebe o sinal e preenche a operação na página da corretora.

Um operador também pode enviar sinais manualmente por uma segunda extensão, de administração.

## Partes do projeto

| Pasta | O que faz | Tecnologias |
| --- | --- | --- |
| `backend` | API, login, assinaturas e envio dos sinais | Node.js, Express, MongoDB, Socket.IO, JWT, Jest |
| `binomo-extension-client` | Extensão do cliente | React, TypeScript, Vite, Tailwind, Zustand |
| `binomo-extension` | Extensão do operador | React, TypeScript, Vite, Tailwind |
| `telegram-scrapping` | Leitura dos sinais | Python, Telethon |
| `perfectpay-webhook` | Cria o acesso após a compra e envia o email | Python, Flask |
| `whatsapp-signal-sender` | Envio de sinais por WhatsApp | Node.js |

## Rodando localmente

```bash
# backend
cd backend
npm install
npm start

# extensão do cliente
cd binomo-extension-client
npm install
npm run build
```

O backend lê estas variáveis de ambiente: `JWT_SECRET`, `MONGO_URI`, `PORT`.

Os testes do backend rodam com `npm test`, dentro de `backend`.

## Telas

![App Screenshot](https://lh3.googleusercontent.com/svacrg9UBsoeSKmkxntOdmrzEonxB9Fu0UfxCNO_w0as6JNFHM4JSDOBFwvwbp6hcOxckwopNvmWOI8qzHqWoafZyA=w640-h400-e365-rj-sc0x00ffffff)
![App Screenshot](https://lh3.googleusercontent.com/dwita2vj2V8jtD6Mc7PmAW61pBUUYMTC_Yf6BCU3aKAjSpqYccWOXqWLTtq9UaBPsiu-_X3nhFC86XKa-58QNIFRXA=w640-h400-e365-rj-sc0x00ffffff)
![App Screenshot](https://lh3.googleusercontent.com/wppKy9RCgOzJVN9j036NNYPVhUXaO53HKNxi95c6-h1cXgXrCer6chygXdf6p-kDDdX7i-16hAw7W0f69xvJfs-A=w640-h400-e365-rj-sc0x00ffffff)
![App Screenshot](https://lh3.googleusercontent.com/wjzSER2nniXStTqr1DL-I7JYd8C-s7_sZX6Uc7r-gvy3jrgqwOrk7ncHCYvn2EXllieBgI3MB5AwGbTpW_diuYF1=w640-h400-e365-rj-sc0x00ffffff)

## Estado do projeto

Encerrado em 2023 e mantido como histórico. Não é recomendação de investimento: opções binárias têm alto risco de perda.
