# Változásnapló

A csomag a [SemVer](https://semver.org/lang/hu/) szerint verziózódik. A `0.x`
sor azt jelenti, hogy a nyilvános API még mozog: egy `0.y.z` → `0.(y+1).0`
váltás törő változást is tartalmazhat, a javító kiadások (`0.y.z` → `0.y.(z+1)`)
viszont visszafelé kompatibilisek.

## [Nem kiadott]

## [0.1.0] – 2026-12-08

Az első kiadás. Az OTP SimplePay v2 protokoll-kliense, Payum-, Sylius- és
keretrendszer-függetlenül; a háromrétegű SimplePay-integráció legalsó rétege
(a Payum-réteg a
[`codeconjure/simplepay-payum`](https://github.com/connorhu/simplepay-payum),
a Sylius-réteg a
[`codeconjure/simplepay-sylius-plugin`](https://github.com/connorhu/simplepay-sylius-plugin)).
Eddig tag nélküli `dev-main`-en élesben futott a
`praemonstratensis/egyhazzene-bolt` boltban.

### Hozzáadva

- `Client` — a v2 API négy művelete PSR-18 kliensen és PSR-17 factorykon:
  `start()`, `query()`, `refund()`, plus a bejövő oldal: `ipn()` (az értesítés
  aláírás-ellenőrzése és az aláírt visszaigazolás előállítása,
  `IpnConfirmation`) és `parseReturn()` (a fizetőoldalról visszatérő `r`/`s`
  paraméterek ellenőrzése, `ReturnData`).
- `Signature` — HMAC-SHA384 aláírás és időzítésbiztos (`hash_equals`)
  ellenőrzés.
- `Config` és `Environment` (`Sandbox`, `Production`) a végpontok
  feloldásával; üres merchant vagy kulcs `ConfigurationException`.
- Kérés-DTO-k (`StartRequest`, `QueryRequest`, `RefundRequest`, `Invoice`,
  `Urls`) és válasz-DTO-k (`StartResponse`, `QueryResponse`,
  `RefundResponse`, `Transaction`, `ReturnData`).
- `Money` és `Currency` (`HUF`, `EUR`, `USD`) a pénznemenkénti
  tizedesjegy-szabállyal; `Language`, `PaymentMethod`, `TransactionStatus`,
  `ReturnEvent` enumok.
- `ErrorCatalog` és `SimplePayError` — a SimplePay hibakódjai magyar
  leírással; kivételhierarchia a `SimplePayException` alatt
  (`ConfigurationException`, `DeveloperException`, `RequestException`,
  `SignatureException`, `TransportException`,
  `UnexpectedResponseException`).
- Kapuk: PHPUnit, PHPStan, ECS — GitHub Actionsön, PHP 8.4, 8.5 és 8.6
  mátrixon, plusz egy `--prefer-lowest` tesztfutás; a valódi sandbox elleni
  kontraktus-tesztek külön, kézzel indítható jobban (`--group sandbox`).

### Ismert korlátok

- A sandbox kontraktus-job drift-ellenőrzése a futásonként változó mezőket
  (`orderRef`, `transactionId`, `paymentUrl`, dátumok) is eltérésnek látja,
  ezért eddig minden ütemezett futása bukott; a GitHub inaktivitás miatt
  letiltotta. A protokoll-tesztek maguk zöldek voltak.

[Nem kiadott]: https://github.com/connorhu/simplepay-lib/compare/0.1.0...main
[0.1.0]: https://github.com/connorhu/simplepay-lib/releases/tag/0.1.0
