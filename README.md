# Ọja Fresh Pricing

Delivery fee tables read by the Ọja Fresh checkout service.

| File | Purpose |
|---|---|
| `pricing/delivery-fees.csv` | Fee per Lagos delivery zone |

Columns: `zone`, `base_fee_ngn` (flat fee), `per_km_ngn` (added per km), `free_over_ngn` (order value above which delivery is free).

A base fee of 0 is never valid. Every change must go through a pull request.
