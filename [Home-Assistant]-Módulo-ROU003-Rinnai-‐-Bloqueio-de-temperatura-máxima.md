![Ajuste a temperatura da água](https://github.com/aantonelloborges/codesamples/assets/24994711/bb66a3ee-ef64-4ef3-b91f-3018413d146c)

![Ajuste a temperatura da água](https://github.com/aantonelloborges/codesamples/assets/24994711/f394e9f6-9e2d-438c-8dc5-b3247b43f400)
![Ajuste a temperatura da água](https://github.com/aantonelloborges/codesamples/assets/24994711/81fe0d39-601c-4081-b170-f20c1158bd19)


![Rinnai Scripts](https://github.com/aantonelloborges/codesamples/assets/24994711/035d3f0f-4266-44d9-9dc9-f51a5cdfff77)
![Dashboard Rinnai](https://github.com/aantonelloborges/codesamples/assets/24994711/483e4904-b2c8-428b-b53a-3b67c17cc62c)




`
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
`
