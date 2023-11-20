`alias: "[Area de Servico][Aquecedor] Bloqueio temperatura maxima"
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