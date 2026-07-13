# MatchFin GO — prototipo de pre-reunión simulado

App mobile simulada: CUIT → cola de elicitación → highlights dirigidos → chat local
sobre el snapshot de la carpeta, con fuentes adicionales del usuario y modo voz.

No usa API externa, no requiere API key y no consume tokens. Todo corre en el navegador con snapshots demo embebidos en `index.html`.

## Estructura

```
matchfin-go/
└── index.html      ← app completa (frontend + reservorio demo + chat simulado)
```

## Probar local

Abrí `index.html` directamente en el navegador, o servilo como estático:

```bash
cd matchfin-go
python -m http.server 4173
```

Luego entrá a `http://127.0.0.1:4173`.

## Deploy estático

Podés subir solo `index.html` a Vercel, Netlify, GitHub Pages o cualquier hosting estático.
No hay build, backend ni variables de entorno.

En Vercel:

1. Crear/importar el repo.
2. Framework preset: **Other**.
3. Sin build command.
4. Deploy.

## Qué está simulado

- Reservorio con 3 snapshots demo embebidos.
- Elicitación pre-scraping y cola de preguntas.
- Progreso de extracción.
- Highlights por carpeta.
- Chat local determinístico por tópicos: deuda, balance, ventas, Quant, cheques, score, semáforos, MAV, societario y datos básicos.
- Adjuntos/notas del usuario se muestran como fuentes adicionales en el raw file, pero no se mandan a ninguna API.
- Modo voz usa APIs del navegador: dictado y lectura local cuando el navegador lo soporta.

## Notas

- La app nunca envía datos fuera del navegador.
- No hay control de consumo porque no hay consumo externo.
- Esta versión queda pensada como demo estática y simulada de punta a punta.

