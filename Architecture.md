# Описание архитектуры

## Обзор
Система состоит из трёх слоёв:
1. **Headunit (Raspberry Pi)** — инфраструктура (Wi‑Fi/AP, MQTT-брокер, шлюз в SaaS, UI).
2. **Узлы ESP32 (cd-esp)** — модульные прошивки узлов (core/hal/drivers/rpk).
3. **SaaS (cd-saas)** — API, телеметрия, OTA-оркестрация, Web UI (React+Vite, статический билд).

```mermaid
flowchart LR
    subgraph Device["Кофемашина"]
      HU[Headunit] -->|MQTT| P1[Pump Node]
      HU -->|MQTT| V1[Valve Node]
      HU -->|MQTT| B1[Boiler Node]
    end
    HU <--> |HTTPS/mTLS| SaaS[(SaaS Cloud)]
    P1 --> |Telemetry| SaaS
    V1 --> |Telemetry| SaaS
    B1 --> |Telemetry| SaaS
```

## Контракты и данные
- JSON Schemas: см. [[Repositories]] → `cd-schemas`.
- Темы MQTT: `devices/<id>/cmd`, `devices/<id>/telemetry/*` (детализация в `cd-schemas/mqtt`).
