```title: Casa
views:
  - path: default_view
    title: Home
    type: sections
    panel: true
    layout:
      width: 110%
      margin: 0px
    badges:
      - type: entity
        show_name: false
        show_state: true
        show_icon: true
        entity: alarm_control_panel.home_alarm
        color: ''
        state_content: state
        show_entity_picture: false
        card_mod:
          style: |
            state-display {
              font-size: 1.8em !important;
              font-weight: normal !important;
            }
            ha-state-icon {
              --mdc-icon-size: 32px !important;
              width: 32px !important;
              height: 32px !important;
            }
      - type: entity
        show_name: false
        show_state: true
        show_icon: true
        entity: sensor.varanda_sensor_t_h_temperature
        card_mod:
          style: |
            state-display {
              font-size: 1.8em !important;
              font-weight: normal !important;
            }
            ha-state-icon {
              --mdc-icon-size: 32px !important;
              width: 32px !important;
              height: 32px !important;
            }
      - type: entity
        show_name: false
        show_state: true
        show_icon: true
        entity: sensor.varanda_sensor_t_h_humidity
        card_mod:
          style: |
            state-display {
              font-size: 1.8em !important;
              font-weight: normal !important;
            }
            ha-state-icon {
              --mdc-icon-size: 32px !important;
              width: 32px !important;
              height: 32px !important;
            }       
      - type: custom:mushroom-template-badge
        content: Porta da frente aberta
        icon: mdi:door-open
        color: red
        entity: binary_sensor.sala_sensor_da_porta_contact
        visibility:
          - condition: state
            entity: binary_sensor.sala_sensor_da_porta_da_frente_contact
            state: 'on'
        card_mod:
          style: |
            .content {
              font-size: 1.8em !important;
              font-weight: normal !important;
            }
            ha-state-icon {
              --mdc-icon-size: 32px !important;
              width: 32px !important;
              height: 32px !important;
            }
      - type: custom:mushroom-template-badge
        content: Porta da cozinha
        icon: mdi:door-open
        color: red
        entity: binary_sensor.cozinha_sensor_da_porta_contact
        visibility:
          - condition: state
            entity: binary_sensor.cozinha_sensor_da_porta_de_servico_contact
            state: 'on'
        card_mod:
          style: |
            .content {
              font-size: 1.8em !important;
              font-weight: normal !important;
            }
            ha-state-icon {
              --mdc-icon-size: 32px !important;
              width: 32px !important;
              height: 32px !important;
            }           
      - type: entity
        show_name: true
        show_state: false
        show_icon: true
        color: yellow
        visibility:
          - condition: state
            entity: binary_sensor.ar_qualquer_ligado
            state: 'on'
        name: Desligar Condicionadores de Ar
        tap_action:
          action: perform-action
          perform_action: script.desligar_todos_os_condicionadores_de_ar
          target: {}
        entity: binary_sensor.ar_qualquer_ligado
        icon: mdi:air-conditioner
        card_mod:
          style: |
            .content {
              font-size: 1.8em !important;
              font-weight: normal !important;
            }
            ha-state-icon {
              --mdc-icon-size: 32px !important;
              width: 32px !important;
              height: 32px !important;
            }       
      - type: entity
        show_name: false
        show_state: true
        show_icon: true
        entity: sensor.b32
        name: Tempo até B32 (toque para atualizar)
        show_entity_picture: false
        state_content:
          - name
          - state
        tap_action:
          action: perform-action
          perform_action: script.internal_services_google_maps_atualiza_sensor
          target: {}
        card_mod:
          style: |
            state-display {
              font-size: 1.8em !important;
              font-weight: normal !important;
            }
            ha-state-icon {
              --mdc-icon-size: 32px !important;
              width: 32px !important;
              height: 32px !important;
            } 
      - type: entity
        show_name: true
        show_state: true
        show_icon: true
        entity: weather.tomorrow_io_casa_daily
        tap_action:
          action: navigate
          navigation_path: /dashboard-tempo/tempo
        name: TOQUE PARA DETALHES DO TEMPO
    cards: []
    theme: ios-dark-mode-blue-red
    max_columns: 3
    sections:
      - type: grid
        cards:
          - type: horizontal-stack
            cards:
              - type: custom:clock-weather-card
                entity: weather.tomorrow_io_casa_daily
                sun_entity: sun.sun
                temperature_sensor: weather.tomorrow_io_casa_daily
                humidity_sensor: weather.tomorrow_io_casa_daily
                animated_icon: true
                forecast_rows: 1
                locale: pt-BR
                time_pattern: HH:mm:ss
                time_format: 24
                date_pattern: cccc, d 'de' MMMM 'de' yyyy
                hide_today_section: false
                hide_forecast_section: true
                show_humidity: true
                hide_clock: false
                hide_date: false
                hourly_forecast: false
                use_browser_time: false
                time_zone: GMT-3
                show_decimal: false
                grid_options:
                  columns: full
                card_mod:
                  style: |
                    :host {
                      --ha-card-padding: 0 !important;
                    }
                    ha-card {
                      padding: 0 !important;
                      margin: 0 !important;
                    }
                    .card-content {
                      padding: 0 !important;
                      margin: 0 !important;
                    }
                    clock-weather-card-today {
                      display: flex;
                      align-items: center !important;
                      padding: 0 !important;
                      margin: 0 !important;
                    }

                    clock-weather-card-today-left {
                      display: flex !important;
                      align-items: center !important;
                      justify-content: center !important;
                      padding: 0 !important;
                      margin: 0 !important;
                    }

                    clock-weather-card-today-left .grow-img {
                      height: 300px !important;
                      width: auto !important;
                      max-height: none !important;
                    }

                    clock-weather-card-today-right {
                      padding: 0 !important;
                      margin: 0 !important;
                    }

                    clock-weather-card-today-right-wrap-top {
                      font-size: 1.8em !important;
                      text-align: left !important;
                    }

                    clock-weather-card-today-right-wrap-center {
                      font-size: 5.5em !important;
                      font-weight: bold !important;
                      padding-top: 24px !important;    /* aumenta o espaço acima */
                      padding-bottom: 8px !important;  /* reduz um pouco abaixo */
                      text-align: left !important;
                    }

                    clock-weather-card-today-right-wrap-bottom {
                      font-size: 2.2em !important;
                      text-align: left !important;
                    }
              - type: custom:weather-chart-card
                entity: weather.tomorrow_io_casa_daily
                show_main: false
                show_temperature: true
                show_current_condition: true
                show_attributes: false
                show_time: false
                show_time_seconds: false
                show_day: false
                show_date: false
                show_humidity: true
                show_pressure: false
                show_wind_direction: false
                show_wind_speed: false
                show_sun: false
                show_feels_like: false
                show_dew_point: false
                show_wind_gust_speed: false
                show_visibility: false
                show_last_changed: true
                use_12hour_format: true
                icons_size: '52'
                animated_icons: true
                icon_style: style2
                autoscroll: false
                forecast:
                  precipitation_type: rainfall
                  show_probability: true
                  labels_font_size: '19'
                  precip_bar_size: '90'
                  style: style2
                  show_wind_forecast: true
                  condition_icons: true
                  round_temp: true
                  type: hourly
                  number_of_forecasts: '8'
                  disable_animation: false
                units:
                  speed: ''
                style: |
                  ha-card {
                    min-height: 360px !important;  /* ajuste conforme necessário */
                    display: flex;
                    flex-direction: column;
                    justify-content: space-between;
                  }
                  .wind--details {
                    font-size: 1.8em !important;
                  }
                  .conditions,
                  .updated {
                    font-size: 1.7em !important;
                  }
                card_mod: null
            grid_options:
              columns: full
        column_span: 3
      - type: grid
        cards:
          - type: heading
            heading: Iluminação
            heading_style: title
            icon: phu:bulb-group-classic-hung-3
          - square: false
            type: grid
            cards:
              - type: light
                entity: light.luz_principal_da_cozinha
                name: Luz principal
              - type: light
                entity: light.luz_da_mesa_da_cozinha
              - type: light
                entity: light.led_da_pia_da_cozinha
            columns: 3
            grid_options:
              columns: full
              rows: auto
          - square: false
            type: grid
            cards:
              - type: light
                entity: light.luz_da_area_de_servico
              - type: light
                entity: light.luz_da_despensa
              - show_name: true
                show_icon: true
                type: button
                entity: input_boolean.alexa_cozinha_emuso
            columns: 3
      - type: grid
        cards:
          - type: heading
            heading: Água
            heading_style: title
            icon: mdi:water-boiler
          - square: false
            type: grid
            cards:
              - type: thermostat
                entity: climate.water_heater_rinnai_22193138
                show_current_as_primary: false
            columns: 1
      - type: grid
        cards:
          - type: heading
            icon: ''
            heading_style: title
          - type: horizontal-stack
            cards:
              - type: conditional
                conditions:
                  - condition: state
                    entity: sensor.water_heater_error
                    state: ' -'
                card:
                  type: tile
                  entity: sensor.water_heater_message
                  color: red
                  vertical: false
                  hide_state: false
                  state_content:
                    - state
                    - last-changed
                  tap_action:
                    action: none
                  icon_tap_action:
                    action: none
              - type: tile
                entity: binary_sensor.water_heater_in_use
                show_entity_picture: true
                vertical: false
                state_content:
                  - state
                  - last-changed
                name: Status do aquecedor
                features_position: bottom
              - type: conditional
                conditions:
                  - condition: state
                    entity: sensor.water_heater_error
                    state: ' -'
                card:
                  type: tile
                  entity: sensor.water_heater_message
                  color: red
                  vertical: false
                  hide_state: false
                  state_content:
                    - state
                    - last-changed
                  tap_action:
                    action: none
                  icon_tap_action:
                    action: none
          - type: entities
            entities:
              - type: custom:toggle-control-button-row
                entity: automation.aquecedor_regulagem_tempo_banho
                name: Controle de Tempo
                icon: mdi:timer
              - type: custom:toggle-control-button-row
                entity: switch.water_heater_locked
                name: Prioridade
              - type: custom:toggle-control-button-row
                entity: >-
                  input_boolean.area_de_servico_aquecedor_temperatura_maxima_habilitada
                name: Ativar a temperatura máxima
                icon: phu:max
              - type: custom:toggle-control-button-row
                entity: >-
                  input_boolean.area_de_servico_aquecedor_bloquear_temperatura_maxima
                name: Bloqueio de Temperatura Máxima
              - type: custom:slider-button-card
                entity: input_number.area_de_servico_aquecedor_temperatura_maxima
                slider:
                  direction: left-right
                  background: gradient
                  use_state_color: false
                  use_percentage_bg_opacity: true
                  show_track: true
                  toggle_on_click: false
                  force_square: false
                show_name: true
                show_state: true
                compact: false
                icon:
                  show: true
                  use_state_color: true
                  tap_action:
                    action: more-info
                  icon: ''
                action_button:
                  mode: toggle
                  icon: mdi:power
                  show: false
                  show_spinner: true
                  tap_action:
                    action: toggle
                name: Temperatura Máxima
                show_attribute: false
      - type: grid
        cards:
          - type: heading
            heading: Dispositivos Ligados
            heading_style: title
            icon: mdi:home-lightning-bolt
          - type: conditional
            conditions:
              - condition: state
                entity: binary_sensor.night_routines_enabled
                state_not: unavailable
            card:
              type: custom:auto-entities
              card:
                type: entities
                state_color: true
                show_header_toggle: true
                title: Dispositivos ligados
              filter:
                include:
                  - entity_id: light.*
                    state: 'on'
                  - entity_id: switch.modo_cinema
                    state: 'on'
                  - entity_id: media_player.*
                    state: 'on'
                  - entity_id: media_player.*
                    state: playing
                  - entity_id: media_player.tv_*
                    state: idle
                  - entity_id: climate.*
                    state: heat_cool
                  - entity_id: climate.*
                    state: heat
                  - entity_id: climate.*
                    state: cool
                  - entity_id: climate.*
                    state: dry
                  - entity_id: climate.*
                    state: auto
                  - entity_id: climate.*
                    state: fan_only
                exclude:
                  - entity_id: sensor.*
                  - entity_id: number.*
                  - entity_id: input_number.*
                  - entity_id: button.*
                  - entity_id: switch.sala_detect_2
                  - entity_id: switch.sala_motion_2
                  - entity_id: switch.sala_snapshots_2
                  - entity_id: switch.a44001c2d4
                  - entity_id: light.luzes_da_cozinha
                  - entity_id: light.suite_master_luzes_ambiente
                  - entity_id: light.sala_screen
                  - entity_id: light.browser_da_sala_screen
                  - entity_id: light.athom_presence_sensor_9bd10b_status_led
                  - entity_id: light.luzes_da_suite_master
                  - entity_id: light.sala_qualquer_luz_ligada
                  - entity_id: climate.water_heater_2219313
                  - entity_id: climate.water_heater_rinnai_22193138
                  - entity_id: light.vao_de_luz_0_10vdc
                  - entity_id: light.sala_qualquer_luz_exceto_spots_da_entrada
                  - entity_id: light.browser_da_cozinha_screen
              sort:
                method: entity_id
                numeric: false
                reverse: false
                ignore_case: false
                ip: false
              show_empty: false
      - type: grid
        cards:
          - type: heading
            heading: Camera da Sala
            heading_style: title
            icon: mdi:cctv
          - type: custom:frigate-card
            cameras:
              - camera_entity: camera.frigate_sala
            view:
              update_force: true
              scan:
                enabled: true
              default: live
              camera_select: live
              dark_mode: auto
            menu:
              buttons:
                mute:
                  enabled: true
            live:
              show_image_during_load: true
              preload: true
            dimensions:
              aspect_ratio_mode: dynamic
              min_height: '300'
            grid_options:
              columns: full
        column_span: 2
    dense_section_placement: true
    visible:
      - user: d9476aeca2cd495f88335acbf4dc255f
      - user: ad57fc327a374d998894625451489e73
      - user: cc4a6567258f4d739e5aac7473de55e8
    icon: mdi:fridge
```