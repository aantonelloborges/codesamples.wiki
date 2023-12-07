
```
alias: "[Area de Servico][Aquecedor] Bloqueio temperatura maxima"
description: ""
trigger:
  - platform: time_pattern
    seconds: "1"
condition:
  - condition: state
    entity_id: input_boolean.area_de_servico_aquecedor_bloquear_temperatura_maxima
    state: "on"
  - condition: template
    value_template: >-
      {{ (state_attr('climate.water_heater_rinnai_22193138', 'temperature') |
      int) >
      (states('input_number.area_de_servico_aquecedor_temperatura_maxima') |
      int) }}
action:
  - service: mqtt.publish
    data:
      qos: "0"
      payload_template: >-
        {{ states('input_number.area_de_servico_aquecedor_temperatura_maxima') |
        int }}
      topic: rinnai_22193138/temperature/set
mode: single
```


Dashboard para controle
![Dashboard Rinnai](https://github.com/aantonelloborges/codesamples/assets/24994711/483e4904-b2c8-428b-b53a-3b67c17cc62c)

Scripts para ajuste da temperatura
![Rinnai Scripts](https://github.com/aantonelloborges/codesamples/assets/24994711/035d3f0f-4266-44d9-9dc9-f51a5cdfff77)

```
alias: Ajustar temperatura da água para 36 graus
sequence:
  - service: mqtt.publish
    data:
      qos: "0"
      topic: rinnai_22193138/temperature/set
      payload: "36"
mode: single
icon: mdi:temperature-celsius
```

Publicação do Script do HA como cena na Alexa
https://github.com/aantonelloborges/codesamples/assets/24994711/3cf0d336-6943-4878-8beb-95454b54a3a1

Comandos de ajuste da temperatura via Alexa
https://github.com/aantonelloborges/codesamples/assets/24994711/af3dc28d-97a6-4b9f-9e03-c7f583c1032b
https://github.com/aantonelloborges/codesamples/assets/24994711/381a76ab-f8b5-491f-b349-71b22de518fd


