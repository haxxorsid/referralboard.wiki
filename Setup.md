## Requirements
- Go
- Node + NPM
- Postgres v14.1

## Steps to run
Clone this repository first.

### Start server
1. Change the directory to server : `cd server`
2. Create a database `appdb` and a schema `app` in your Postgres server.
3. Set Postgres database credentials in `config/config.go` file.
4. Run the server `go run main.go`

### Start client
1. Change the directory to client : `cd client`
2. Install dependencies (react, react-router, etc) : `npm install`
3. Start client : `npm start`