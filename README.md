# xmr-price-scraper

Simple live Monero (XMR) price tracker in EUR. SvelteKit frontend, Go/Gin backend, price data from Kraken.

![xmr-price-scraper](docs/screenshot.png)

## Features

- Live XMR/EUR price from the Kraken public API
- Manual refresh button
- Last-updated timestamp
- Responsive UI for desktop and mobile

## Tech Stack

| Layer    | Technology                                  |
| -------- | ------------------------------------------- |
| Frontend | SvelteKit, Svelte 5 (runes), TypeScript, Vite |
| Backend  | Go, Gin, CORS middleware                    |
| Data     | Kraken public ticker API                    |

## Getting Started

### Prerequisites

- Go 1.25+
- Node.js 18+ and npm

### Backend

```bash
cd backend
go mod download
go run main.go
```

Backend runs on `http://localhost:8080`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on `http://localhost:5173`. It expects the backend on `http://localhost:8080`.

## API

### `GET /price`

Returns the current XMR price in EUR.

Sample response:

```json
{
  "lastUpdated": "2026-12-03T12:00:00Z",
  "price": "123.45"
}
```

Errors return a JSON object with an `error` field and HTTP status `500`.

## Project Structure

```
xmr-price-scraper/
├── backend/
│   ├── main.go        # Gin server, /price endpoint
│   └── go.mod
├── frontend/
│   └── src/
│       ├── components/card.svelte   # price card UI
│       └── routes/+page.svelte
└── README.md
```

## License

[MIT](LICENSE)
