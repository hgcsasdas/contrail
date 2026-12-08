git add .
# Contrail

[![CI](https://github.com/hgcsasdas/contrail/actions/workflows/ci.yml/badge.svg)](https://github.com/hgcsasdas/contrail/actions/workflows/ci.yml)

Vigilante de vuelos: le dices qué vigilar (un avión, un vuelo o el precio de una ruta) y te avisa cuando pasa algo.

## Servicios

| Servicio | Lenguaje | Base de datos | Qué hace |
|---|---|---|---|
| `tracker` | Java 21 · Spring Boot | MongoDB | Lee posiciones ADS-B alrededor de Madrid y las publica en Kafka. |
| `watch` | Java 21 · Spring Boot | PostgreSQL | API REST de vigilancias y alertas. |
| `fares` | Kotlin · Spring Boot | MongoDB | Vigila precios de rutas (Duffel en modo test: precios no reales). |

Los servicios se comunican por **Kafka**. Despliegue con Docker Compose en **Coolify**; CI/CD con **GitHub Actions**.

## Estado

- [x] `tracker`: esqueleto con Actuator y CI
- [ ] Imagen Docker en GHCR
- [ ] Despliegue en Coolify con Kafka y MongoDB
- [ ] `watch`
- [ ] `fares`

## Ejecutar en local

Requisitos: JDK 21.

```bash
./gradlew build                 # compila y pasa los tests
./gradlew :tracker:bootRun      # arranca tracker en http://localhost:8080
```

Comprobación: `http://localhost:8080/actuator/health` → `{"status":"UP"}`.

## Fuentes de datos

- Posiciones: [airplanes.live](https://airplanes.live/api-guide) (respaldo: [adsb.lol](https://api.adsb.lol/docs)).
- Rutas de vuelos: [adsbdb](https://www.adsbdb.com).
- Precios: [Duffel](https://duffel.com/docs/api) en modo test.
