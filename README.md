# POS System

The front end of a point-of-sale platform: a single Angular application covering the till, the catalogue, sales documents and the reporting views behind them.

**Live build:** https://pos-system-two-jet.vercel.app (it opens on the sign-in screen; there is no public demo account).

## Stack

- Angular 20, standalone components, Angular Material and CDK
- PrimeNG 20 with the PrimeUIX theme layer, plus Tailwind 4 for layout
- JWT authentication with `@auth0/angular-jwt` and route guards
- `@ngx-translate` for runtime language switching, with `intl-tel-input` and `google-libphonenumber` for international customer numbers
- Chart.js for reporting views, `jsbarcode` for printing barcode labels
- `country-state-city` for address entry, `class-transformer` for mapping API payloads

## Run it locally

```bash
npm install
npm start        # ng serve, http://localhost:4200
npm run build    # production bundle
npm test         # unit tests
npm run format   # prettier
```

The app expects the API from [POS-BE](https://github.com/alielzoghby/POS-BE) running locally; point it at that base URL in the environment file.

## What is notable

Feature modules are lazy loaded, the API layer is typed end to end and transformed through `class-transformer` rather than being used raw, and every string runs through `ngx-translate` so the UI can be switched without a rebuild.
