alias: "[Sala] Tap Dial Button Actions"
description: ""
trigger:
  - platform: state
    entity_id:
      - sensor.sala_botao_hue_action
    to: button_1_press_release
    id: MESA
  - platform: state
    entity_id:
      - sensor.sala_botao_hue_action
    to: button_1_hold
    id: MESA_HOLD
  - platform: state
    entity_id:
      - sensor.sala_botao_hue_action
    to: button_2_press_release
    id: AR
    for:
      hours: 0
      minutes: 0
      seconds: 0
  - platform: state
    entity_id:
      - sensor.sala_botao_hue_action
    to: button_2_hold
    id: AR_HOLD
    enabled: true
  - platform: state
    entity_id:
      - sensor.sala_botao_hue_action
    to: button_3_press_release
    id: TV
    for:
      hours: 0
      minutes: 0
      seconds: 0
  - platform: state
    entity_id:
      - sensor.sala_botao_hue_action
    to: button_3_hold
    id: TV_HOLD
    for:
      hours: 0
      minutes: 0
      seconds: 0
  - platform: state
    entity_id:
      - sensor.sala_botao_hue_action
    to: button_4_press_release
    id: SPOTS
    for:
      hours: 0
      minutes: 0
      seconds: 0
  - platform: state
    entity_id:
      - sensor.sala_botao_hue_action
    to: button_4_hold
    id: SPOTS_HOLD
    for:
      hours: 0
      minutes: 0
      seconds: 0
  - platform: state
    entity_id:
      - sensor.sala_botao_hue_action_direction
    to: right
    id: increase_step
    enabled: true
  - platform: state
    entity_id:
      - sensor.sala_botao_hue_action
    to: dial_rotate_right_fast
    id: increase_step_fast
    enabled: false
  - platform: state
    entity_id:
      - sensor.sala_botao_hue_action_direction
    to: left
    id: decrease_step
  - platform: state
    entity_id:
      - sensor.sala_botao_hue_action
    to: dial_rotate_left_fast
    id: decrease_step_fast
    enabled: false
condition: []
action:
  - if:
      - condition: state
        entity_id: timer.controle_da_casa_dashboard_aberto_na_sala
        state: idle
    then:
      - data:
          media_content_id: abra o controle da casa
          media_content_type: routine
        target:
          device_id: b572829dacbdd6a077ebe36f66e89513
          entity_id: media_player.echo_show_sala
        action: media_player.play_media
      - metadata: {}
        data: {}
        target:
          entity_id: timer.controle_da_casa_dashboard_aberto_na_sala
        action: timer.start
      - event: "[Controle da Casa] Dashboard aberto na sala"
        event_data: {}
        enabled: false
  - choose:
      - conditions:
          - condition: trigger
            id:
              - MESA
        sequence:
          - data:
              option: Mesa
            target:
              entity_id: input_select.sala_tap_dial_action
            action: input_select.select_option
          - if:
              - condition: state
                entity_id: light.luz_da_mesa_de_jantar_light_0
                state: "off"
            then:
              - target:
                  entity_id:
                    - light.luz_da_mesa_de_jantar_light_0
                data:
                  brightness_pct: 30
                action: light.turn_on
      - conditions:
          - condition: trigger
            id:
              - MESA_HOLD
        sequence:
          - data:
              option: Mesa
            target:
              entity_id: input_select.sala_tap_dial_action
            action: input_select.select_option
          - target:
              entity_id:
                - light.luz_da_mesa_de_jantar_light_0
            data: {}
            action: light.turn_off
      - conditions:
          - condition: trigger
            id:
              - AR
        sequence:
          - data:
              option: Ar
            target:
              entity_id: input_select.sala_tap_dial_action
            action: input_select.select_option
          - if:
              - condition: state
                entity_id: climate.ar_da_sala
                state: "off"
            then:
              - target:
                  entity_id: climate.ar_da_sala
                  device_id: 7cfea814cec6864926684be23661957d
                data:
                  hvac_mode: heat_cool
                action: climate.set_hvac_mode
      - conditions:
          - condition: trigger
            id:
              - AR_HOLD
        sequence:
          - data:
              option: Ar
            target:
              entity_id: input_select.sala_tap_dial_action
            action: input_select.select_option
          - target:
              entity_id: climate.ar_da_sala
              device_id: 7cfea814cec6864926684be23661957d
            data:
              hvac_mode: "off"
            action: climate.set_hvac_mode
      - conditions:
          - condition: trigger
            id:
              - TV
        sequence:
          - data:
              option: TV
            target:
              entity_id: input_select.sala_tap_dial_action
            action: input_select.select_option
          - data:
              mac: 74-E6-B8-46-F1-71
              broadcast_address: 192.168.1.16
            enabled: false
            action: wake_on_lan.send_magic_packet
          - metadata: {}
            data: {}
            target:
              entity_id: media_player.lg_tv_sala
            enabled: false
            action: media_player.turn_on
          - data:
              media_content_id: ligue a tv da sala
              media_content_type: custom
            target:
              device_id: b572829dacbdd6a077ebe36f66e89513
              entity_id: media_player.echo_show_sala
            action: media_player.play_media
      - conditions:
          - condition: trigger
            id:
              - TV_HOLD
        sequence:
          - data:
              option: TV
            target:
              entity_id: input_select.sala_tap_dial_action
            action: input_select.select_option
          - metadata: {}
            data: {}
            target:
              entity_id: media_player.lg_tv_sala
            action: media_player.turn_off
      - conditions:
          - condition: trigger
            id:
              - SPOTS
        sequence:
          - data:
              option: Spots
            target:
              entity_id: input_select.sala_tap_dial_action
            action: input_select.select_option
          - parallel:
              - target:
                  entity_id:
                    - light.spots_da_tv
                data:
                  brightness_pct: 30
                  transition: 5
                action: light.turn_on
              - target:
                  entity_id:
                    - light.spots_da_entrada
                data:
                  brightness_pct: 30
                  transition: 5
                action: light.turn_on
              - target:
                  entity_id:
                    - light.spots_do_sofa
                data:
                  brightness_pct: 30
                  transition: 5
                action: light.turn_on
      - conditions:
          - condition: trigger
            id:
              - SPOTS_HOLD
        sequence:
          - data:
              option: Spots
            target:
              entity_id: input_select.sala_tap_dial_action
            action: input_select.select_option
          - target:
              entity_id:
                - light.spots_da_entrada
                - light.spots_da_tv
                - light.spots_do_sofa
            data:
              transition: 7
            action: light.turn_off
      - conditions:
          - condition: trigger
            id:
              - increase_step
        sequence:
          - choose:
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: Mesa
                sequence:
                  - target:
                      entity_id: light.luz_da_mesa_de_jantar_light_0
                    data:
                      brightness_step_pct: 1
                    enabled: true
                    action: light.turn_on
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: Spots
                sequence:
                  - data:
                      brightness_step_pct: 10
                    enabled: true
                    target:
                      entity_id:
                        - light.spots_da_entrada
                        - light.spots_da_tv
                        - light.spots_do_sofa
                    action: light.turn_on
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: Ar
                sequence:
                  - metadata: {}
                    data: {}
                    action: script.ar_da_sala_aumentar_temperatura
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: TV
                sequence:
                  - data:
                      entity_id: media_player.lg_tv_sala
                      button: VOLUMEUP
                    action: webostv.button
      - conditions:
          - condition: trigger
            id:
              - increase_step_fast
        sequence:
          - choose:
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: Mesa
                sequence:
                  - target:
                      entity_id: light.luz_da_mesa_de_jantar_light_0
                    data:
                      brightness_step_pct: 10
                    enabled: true
                    action: light.turn_on
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: Spots
                sequence:
                  - data:
                      brightness_step_pct: 10
                    enabled: true
                    target:
                      entity_id:
                        - light.spots_da_entrada
                        - light.spots_da_tv
                        - light.spots_do_sofa
                    action: light.turn_on
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: Ar
                sequence:
                  - metadata: {}
                    data: {}
                    action: script.ar_da_sala_aumentar_temperatura
                  - metadata: {}
                    data: {}
                    action: script.ar_da_sala_aumentar_temperatura
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: TV
                sequence:
                  - data:
                      entity_id: media_player.lg_tv_sala
                      button: VOLUMEUP
                    action: webostv.button
                  - data:
                      entity_id: media_player.lg_tv_sala
                      button: VOLUMEUP
                    action: webostv.button
      - conditions:
          - condition: trigger
            id:
              - decrease_step
        sequence:
          - choose:
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: Mesa
                sequence:
                  - target:
                      entity_id: light.luz_da_mesa_de_jantar_light_0
                    data:
                      brightness_step_pct: -1
                    enabled: true
                    action: light.turn_on
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: Spots
                sequence:
                  - data:
                      brightness_step_pct: -10
                    enabled: true
                    target:
                      entity_id:
                        - light.spots_da_entrada
                        - light.spots_da_tv
                        - light.spots_do_sofa
                    action: light.turn_on
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: Ar
                sequence:
                  - data: {}
                    action: script.ar_da_sala_diminuir_temperatura
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: TV
                sequence:
                  - data:
                      entity_id: media_player.lg_tv_sala
                      button: VOLUMEDOWN
                    action: webostv.button
      - conditions:
          - condition: trigger
            id:
              - decrease_step_fast
        sequence:
          - choose:
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: Mesa
                sequence:
                  - target:
                      entity_id: light.luz_da_mesa_de_jantar_light_0
                    data:
                      brightness_step_pct: -10
                    enabled: true
                    action: light.turn_on
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: Spots
                sequence:
                  - data:
                      brightness_step_pct: -10
                    enabled: true
                    target:
                      entity_id:
                        - light.spots_da_entrada
                        - light.spots_da_tv
                        - light.spots_do_sofa
                    action: light.turn_on
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: Ar
                sequence:
                  - data: {}
                    action: script.ar_da_sala_diminuir_temperatura
                  - data: {}
                    action: script.ar_da_sala_diminuir_temperatura
                  - target:
                      entity_id: climate.ar_da_sala
                    data:
                      temperature: >-
                        {{state_attr('climate.ar_da_sala', 'temperature') | int
                        - 1}}
                      hvac_mode: auto
                    enabled: false
                    action: climate.set_temperature
              - conditions:
                  - condition: state
                    entity_id: input_select.sala_tap_dial_action
                    state: TV
                sequence:
                  - data:
                      entity_id: media_player.lg_tv_sala
                      button: VOLUMEDOWN
                    action: webostv.button
                  - data:
                      entity_id: media_player.lg_tv_sala
                      button: VOLUMEDOWN
                    action: webostv.button
mode: parallel
max: 20