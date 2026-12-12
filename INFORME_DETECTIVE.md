# 🕵️ Informe del detective: Cholo Juanito

| | |
|---|---|
| **Detective** | Cholo Juanito |
| **Placa** | 025 |
| **Cuenta pública** | [`GCS6N2RUB5AI42XIOVV65AXJXRTBFHJM7PU4WGE7P6K6U4HV2DDPGTHI`](https://stellar.expert/explorer/testnet/account/GCS6N2RUB5AI42XIOVV65AXJXRTBFHJM7PU4WGE7P6K6U4HV2DDPGTHI) |
| **Presupuesto** | 0.04 USDC |
| **Gasto total** | 0.0277 USDC |
| **Sospechoso acusado** | kapchi |
| **Resultado** | ✅ Caso resuelto en el intento 1 · puesto 10 del ranking |

## Compras (cada una es un pago x402 público en Stellar testnet)

| Compra | Precio | Pago en Stellar Expert |
|---|---|---|
| `GET /pista/1` | 0.001 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/15f1082afd6c8b1b0e7ed20d125103d450c8df03bee1f2c3c12856244456f032) |
| `GET /pista/4` | 0.0011 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/f0f4b39ba137a343f42c6c425be893a0fcccb4667417ba5ce2894bcfea782b06) |
| `GET /pista/2` | 0.002 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/78c355d09c0c0b99507aab671c8042bcc280e3ff17b738aa693b42e47a782ec8) |
| `GET /pista/3` | 0.003 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/71572824eb9c3dd68a43ce60a948c0efeaa8ad3b3f23b38abdebc8ab51601b7d) |
| `GET /interrogar/timpu` | 0.0054 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/b61193c534753bf423873a58145b41c71ab9ede09eb3824d23dc26d459d7c46f) |
| `GET /interrogar/kapchi` | 0.0052 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/de5a9ef09548703caedf76cd41d936d98fe1a861066166f71cf29064d02160ad) |
| `POST /acusar` → kapchi | 0.01 USDC | [ver pago](https://stellar.expert/explorer/testnet/tx/4dc68ed1b0f361a16d2bb6eb8caff5ce0ac103497649766bcbf9447aba34c2fc) |

## Razonamiento

Paso 1 · comprar GET /pista/1: Comprando pista 1 para ver el candado y descartar sospechosos

Paso 1 · comprar GET /pista/1: Primera pista barata, candado

Paso 1 · comprar GET /pista/1: Comprando pista 1 para ver el candado del almacén

Paso 2 · comprar GET /pista/4: Comprando pista 4 para descartar

Paso 3 · comprar GET /pista/2: Necesito saber si hubo apagón para descartar culpables.

Paso 4 · comprar GET /pista/3: Compra pista 3 para conocer el movimiento de dinero y descartar sospechosos.

Paso 5 · comprar GET /interrogar/timpu: Descartamos a chiriuchu y api; Timpu tiene clave y pago, interrogamos

Paso 6 · comprar GET /interrogar/kapchi: chiriuchu y api descartados, solo lechon y kapchi tienen llave; interrogación de kapchi para confirmar alibi

Acusé a kapchi: tiene llave del candado y mintió: dijo que vio la novela completa, pero a las 10:15 hubo un apagón de 20 minutos en la cuadra. Timpu tiene coartada pagada en USDC (memo timpu-reunion) y Chiriuchu y Api no tienen llave.

---
_Generado con `pnpm caso:cerrar`. Caso: El Caso del Choclo Gigante · Stellar AI Lab - Cusco · red: Stellar testnet._
