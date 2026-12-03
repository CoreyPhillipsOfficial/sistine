# Sistine

Sistine is a collaborative artist marketplace prototype built with React, Express, MongoDB, and Stripe Checkout. It includes artist accounts, artwork listings, and a checkout flow.

## Run locally

```sh
git clone https://github.com/CoreyPhillipsOfficial/sistine.git
cd sistine
npm install
```

Create `server/.env` with a `JWT_SECRET`. Set a **test-mode** `STRIPE_SECRET_KEY` only if you want to use checkout. Without it, checkout returns 503 and the rest of the server can start. The server uses a local MongoDB database at `mongodb://127.0.0.1:27017/sistine_db` by default. For a hosted server, set `DB_URL` as well. Keep these values out of Git.

Run `npm run dev` to start the client and server. Run `npm run build` to check the client production build. This is a prototype and has not been reviewed for production deployment.

## Contributors

Built with [Rodolfo Espinosa](https://github.com/rodolfoespinosa01), [David Duran](https://github.com/ddurandev), and [Brian Maher](https://github.com/BrianJohnMaher).

## License

[MIT](LICENSE)
