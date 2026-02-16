# Sistema de Cotizaciones
## 1. Interpretacion del Escenario y Suposiciones
### Interpretacion
Dado un par de monedas (por ejemplo `BTC/USD`) y una accion (`BID` o `ASK`), el sistema debe devolver la mejor cotizacion disponible
consultando multiples proveedores, cada uno con cobertura parcial de monedas.

El mayor desafio es, servir 1000 req/s con cotizaciones frescas sin destruir los proveedores con requests.

Lo cual se resuelve con un modelo push/pull con cache local que se refresca todo el tiempo.

### Supuestos
- **BID:** precio al que el mercado compra (nosotros vendemos)
- **ASK:** precio al que el mercado vende (nosotros compramos)
- **Proveedores:** 3 proveedores, cada uno cubriendo distintos pares de monedas/fiats, un par puede estar cubierto por multiples proveedores
- **Costo de consulta:** cada request a un proveedor tiene un costo monetario y/o de latencia, no podemos (y no deberiamos) hacer 1000 req/s a cada proveedor
- **Las Cotizaciones son volatiles:** pero no cambian 1000 veces por segundo para un mismo par, un refresh cada 5-30 segundos por par es suficiente mientras
la API lo permita
- **Disponibilidad:** si un proveedor cae, servimos la mejor cotizacion de los restantes

## 2. Diagrama de Infraestructura
![Diagrama de Infra](./diagrama.png)

### Componentes
- **Load Balancer**: Distribuye requests, rate limit por IP/cliente
- **Reader Nodes (N)**: Leer cache, comparar cotizaciones, devolver la mejor (de 1 a 3 nodos dependiendo de la latencia de respuesta)
- **Quote Cache**: Almacen centralizado de cotizaciones frescas
- **Writer Node**: Un solo proceso que pollea proveedores y escribe al cache (un solo nodo)

## 3. Estructura y Flujo del Programa
### Modelo de datos
```ts
type Currency = 'BTC' | 'ETH' | 'USDT' | 'USD' | 'ARS' | 'EUR'; // ...
type Side = 'BID' | 'ASK';
type Provider = 'BINANCE' | 'BANCO' | 'FIAT/STABLE_C'; // idealmente tendrian mejores nombres

interface Quote {
  base: Currency;
  quote: Currency;
  side: Side;
  provider: Provider;
  price: string;     // string para evitar floats
  fetchedAt: number; // unix time
}

interface ProviderConfig {
  id: string;
  pollIntervalMs: number;  // cada cuanto refrescar
  supportedPairs: { base: Currency; quote: Currency }[];
  fetchQuotes: (base: Currency, quote: Currency) => Promise<{ bid: string; ask: string }>;
}
```

Lo central es que price es string y no number, en JS los floats pierden precision (el tipico [0.1 + 0.2 !== 0.3](https://www.youtube.com/watch?v=Js99ciGwho0)),
y en cotizaciones financieras eso es inaceptable. Se parsea a numero solo al momento de comparar, nunca se almacena como float, en el caso de que sea necesario usar
floats y que devuelva un valor mas preciso se puede usar una libreria como [bignumber.js](https://mikemcl.github.io/bignumber.js/).

ProviderConfig encapsula todo lo que necesitamos de cada proveedor, que pares cubre, cada cuanto refrescar, y como pedirle cotizaciones.

```
key:  quote:{base}:{quote}:{side}:{provider}
val:  { price, fetchedAt, provider }
TTL:  60s
```

Y asi se veria el cache de cada cotizacion.

### Reader Node
```ts
@Get()
async getQuote(
    @Query('base') base: Currency,
    @Query('quote') quote: Currency,
    @Query('side') side: Side,
) {
    const best = await this.quoteService.getBestQuote(base, quote, side);

    return {
      pair: `${base}/${quote}`,
      side,
      price: best.price,
      provider: best.provider,
      ageMs: Date.now() - best.fetchedAt,
    };
}
```

Es intencionalmente simple, lo unico que hace es leer del cache y devolver, y no toca ningun proveedor externo. Esto es importante porque el hot path que recibe las
1000 req/s tiene que ser lo mas rapido posible. La mayor complejidad deberia estar en el writer.

### Fetcher
```ts
let providers: ProviderConfig[] = [
    {
      id: 'BINANCE',
      supportedPairs: [
        { base: 'BTC', quote: 'ETH' },
        { base: 'BTC', quote: 'USDT' },
        // ... resto de crypto
      ],
      pollIntervalMs: 5_000,
      fetchQuotes: (base, quote) => this.binanceAdapter.getQuote(base, quote),
    },
    {
      id: 'FIAT/STABLE_C',
      supportedPairs: [
        { base: 'USDT', quote: 'USD' },
        { base: 'USDT', quote: 'ARS' },
        // ... resto de fiat y stablecoins
      ],
      pollIntervalMs: 15_000,
      fetchQuotes: (base, quote) => this.stablecoinAdapter.getQuote(base, quote),
    },
    {
      id: 'BANCO',
      supportedPairs: [
        { base: 'USD', quote: 'ARS' },
        { base: 'USD', quote: 'EUR' },
        // ... resto de fiat
      ],
      pollIntervalMs: 20_000,
      fetchQuotes: (base, quote) => this.bancoAdapter.getQuote(base, quote),
    },
];
```

Cada proveedor tiene un `pollIntervalMs` distinto porque:

- **Binance (5s)**: los mercados crypto son mas volatiles, BTC puede moverse 1-2% en minutos.
- **Fiat/Stablecoin (15s)**: los stablecoins como USDT fluctuan **muy** poco.
- **Banco (20s)**: los tipos de cambio fiat se mueven incluso **mas** lento, y las APIs bancarias suelen tener rate limits
mas estrictos.

En los tres casos el cache expira despues de 60s, por lo que si un fetch falla 2-3 veces, todavia tenemos cotizaciones cacheadas.
El `pollIntervalMs` tambien podria cambiar dinamicamente dependiendo de los limites de la API.

Cada adapter abstrae la llamada a la API dependiendo el proveedor, podria hacer una sola llamada bulk a la API y que nos
devuelva todos los pares, mientras que en otros casos quizas debamos hacer una call por `pair`, lo cual dependiendo del proveedor
se puede hacer con un `Promise.allSettled` o con diferentes delays, lo que tambien cambiaria el `pollIntervalMs`.

## 4. Conclusion
Dependiendo la latencia p99 se puede simplificar o complicar la arquitectura.

Para 1000 req/s tecnicamente un solo nodo con un HashMap podria ser suficiente, **pero** para
mantener estabilidad lo ideal seria tener multiples nodos de lectura y uno para fetchear.

En el caso de tener un solo nodo, se podria quitar el load balancer y redis.

En el caso de que se llegaran a necesitar mas nodos de lectura siempre se puede expandir horizontalmente
y lo mismo en el caso de nodos de escritura.

