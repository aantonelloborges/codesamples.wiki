```
alias: "[Area de Servico][Aquecedor] Tempo do banho"
description: ""
trigger:
  - platform: state
    entity_id:
      - binary_sensor.water_heater_in_use
    to: "on"
condition: []
action:
  - delay:
      hours: 0
      minutes: 9
      seconds: 0
      milliseconds: 0
  - service: mqtt.publish
    data:
      qos: "0"
      payload_template: >-
        {{ ((state_attr('climate.water_heater_rinnai_22193138', 'temperature'))
        | int) - 1 }}
      topic: rinnai_22193138/temperature/set
  - delay:
      hours: 0
      minutes: 1
      seconds: 0
      milliseconds: 0
  - service: mqtt.publish
    data:
      qos: "0"
      payload_template: >-
        {{ ((state_attr('climate.water_heater_rinnai_22193138', 'temperature'))
        | int) - 2 }}
      topic: rinnai_22193138/temperature/set
  - delay:
      hours: 0
      minutes: 1
      seconds: 0
      milliseconds: 0
  - service: mqtt.publish
    data:
      qos: "0"
      payload_template: >-
        {{ ((state_attr('climate.water_heater_rinnai_22193138', 'temperature'))
        | int) - 3 }}
      topic: rinnai_22193138/temperature/set
mode: single
```