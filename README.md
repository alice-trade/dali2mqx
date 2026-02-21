# dali2mqx
A TypeScript client library for interacting with DALI-2-MQTT for ESP bridges. It provides a simple API to control DALI devices, groups, and listen to input events over MQTT.

## Structure

* **`src/`** — Core library source code. Contains the `DaliBridge` implementation, entity models (Devices, Groups, Inputs), and MQTT adapters.
* **`examples/`** — Integration examples:
  * `dalimqx-example-web`: A modern frontend panel built with Vue 3 and Tailwind CSS.
  * `dalimqx-rest-example`: A backend service exposing DALI controls via REST API using Nest.js.

## Installation

```bash
npm install dali2mqx
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
