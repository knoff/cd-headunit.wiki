# Описание архитектуры

## Обзор
Система состоит из трёх слоёв:
1. **Headunit (Raspberry Pi)** — инфраструктура (Wi‑Fi/AP, MQTT‑брокер, шлюз в SaaS, UI).
2. **Узлы ESP32 (cd-esp)** — модульные прошивки узлов (core/hal/drivers/rpk).
3. **SaaS (cd-saas)** — API, телеметрия (агрегированная от Headunit), OTA‑оркестрация, Web UI (React+Vite).

```mermaid
flowchart LR
    subgraph Device["Кофемашина"]
      HU[Headunit]
      P1[Pump Node]
      V1[Valve Node]
      X[...]
      B1[Boiler Node]

      %% Телеметрия от узлов в Headunit через MQTT
      P1 -->|MQTT telemetry| HU
      V1 -->|MQTT telemetry| HU
      X  -->|MQTT telemetry| HU
      B1 -->|MQTT telemetry| HU

      %% Команды/управление от Headunit к узлам
      HU -->|MQTT control| P1
      HU -->|MQTT control| V1
      HU -->|MQTT control| X
      HU -->|MQTT control| B1
    end

    %% Headunit обменивается с SaaS по HTTPS/mTLS
    HU <--> |HTTPS/mTLS| SaaS[(SaaS Cloud)]

    %% В SaaS уходит ТОЛЬКО агрегированная телеметрия по кофемашине
    HU --> |Aggregated Telemetry| SaaS
```

## Контракты и данные
- Узлы публикуют **локальную телеметрию** только в Headunit по MQTT.
- Headunit отправляет в SaaS **агрегированную телеметрию кофемашины** по HTTPS/mTLS.
- JSON Schemas: см. [[Repositories]] → `cd-schemas`.
- Темы MQTT: `devices/<id>/cmd`, `devices/<id>/telemetry/*` (детализация в `cd-schemas/mqtt`).
