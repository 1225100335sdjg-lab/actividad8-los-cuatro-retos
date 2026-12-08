# Actividad 8: Los Cuatro Retos

**Alumna:** Daniela  
**Profesor:** Barrientos  
**Materia:** Desarrollo Móvil Integral

Una sola app con un menú y los 4 retos, cada uno consume una API:

| Reto | Qué hace | API | ¿Llave? |
|---|---|---|---|
| 1 🚀 Películas | Recomienda una película al azar según tu estado de ánimo | TMDB | Sí (gratis) |
| 2 🐱 Memes de gatos | Escribes una frase y sale encima de un gato | Cataas | No |
| 3 🌦️ Clima | Clima actual de Dolores Hidalgo (o la ciudad que escribas) | OpenWeatherMap | Sí (gratis) |
| 4 🪙 Cripto | Precio de BTC, ETH y SOL y cuántas compras con tus dólares | CoinGecko | No |

## Estructura

```
lib/
  config/api_keys.dart          <- aquí pegas tus llaves
  servicios/                    servicio_peliculas, servicio_clima, servicio_cripto
  retos/                        reto1_peliculas, reto2_gatos, reto3_clima, reto4_cripto
  main.dart                     menú principal
test/retos_test.dart
```

## Cómo correrlo

```bash
flutter pub get
flutter test      # corre las pruebas
flutter run       # abre la app
```

## Antes de correrlo: pon tus API keys

Abre `lib/config/api_keys.dart` y pega:
- **TMDB** (Reto 1): crea cuenta en https://www.themoviedb.org/ → Ajustes → API → "API Key (v3)".
- **OpenWeatherMap** (Reto 3): crea cuenta en https://openweathermap.org/ → My API keys. (Puede tardar un rato en activarse.)

Los retos 2 y 4 funcionan sin llave.

## Cómo subirlo a GitHub

Dentro de esta carpeta:

```bash
git init
git add .
git commit -m "Primera versión"
git branch -M main
git remote add origin https://github.com/1225100392cgvr-cell/actividad8-los-cuatro-retos.git
git push -u origin main
```
