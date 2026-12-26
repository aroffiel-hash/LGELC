# LA GEMA · Registro

Herramienta de control de registro y cobro para un torneo presencial de juegos de pelea (KOF XV y Fatal Fury: City of the Wolves, Ciudad de México, marzo de 2026).

## Qué hace

- Sincroniza participantes desde start.gg con el token y el slug del torneo.
- Lleva el estado de cada registro (confirmado, pendiente, cancelado), el tipo de pase, el método de pago y el monto.
- Calcula lo recaudado y reparte el pozo de premios entre los eventos.
- Registra espectadores en puerta.
- Exporta a Excel y a un respaldo en texto.
- Guarda cada corte en Supabase mediante una función sin servidor (`api/registro.js`).

## Cómo está hecho

Una sola página (`index.html`) desplegada en Vercel. Las credenciales de Supabase viven en variables de entorno del despliegue, no en el repositorio.

Creado por Adrián Roffiel.
