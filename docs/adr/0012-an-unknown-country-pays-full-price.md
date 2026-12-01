# An unknown country pays full price, with no network lookup

Purchasing-power prices depend on the buyer's country, which `resolveCountry` reads from the `CF-IPCountry` header. When a request doesn't carry it, the buyer pays full price; we don't look their address up. A lookup would put a network call in front of the course list, the purchase page and every lesson page of a discounted purchase, and we'd rather a buyer without the header miss their discount than make every buyer wait.

## Considered Options

- **Look up the `X-Forwarded-For` address on ip-api.com.** Tried and dropped: the latency showed up on every page that needs the country.
- **Bundle a MaxMind GeoLite2 database.** Rejected: it needs a licence key, a download of tens of megabytes, and an update every month.
