```
views:
  - title: Home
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
    sections:
      - type: grid
        cards:
          - type: alarm-panel
            states:
              - arm_home
              - arm_away
            entity: alarm_control_panel.home_alarm
            visibility:
              - condition: state
                entity: alarm_control_panel.home_alarm
                state: triggered
            grid_options:
              columns: full
              rows: auto
            card_mod:
              style: |
                :host {
                  display: block;
                  padding-bottom: 80px !important; /* espaço extra real */
                  padding-top: 120px !important; /* espaço extra real */
                }
                ha-card {
                  zoom: 2.6;
                  border-radius: 12px;
                  overflow: visible;
                }
        column_span: 4
      - type: grid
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
          - type: custom:gap-card
            grid_options:
              columns: 1
              rows: auto
        column_span: 2
      - type: grid
        cards:
          - type: tile
            features_position: bottom
            vertical: false
            grid_options:
              columns: full
            entity: input_boolean.status_da_hora_de_dormir
            tap_action:
              action: perform-action
              perform_action: script.hora_de_dormir
              target: {}
              data:
                tipo: Home
            icon_tap_action:
              action: none
            visibility:
              - condition: state
                entity: binary_sensor.night_routines_enabled
                state: 'on'
            name: Hora de Dormir
            hide_state: true
          - type: tile
            entity: script.desligar_luzes
            icon: mdi:lightbulb-group-off-outline
            hide_state: true
            hold_action:
              action: none
            tap_action:
              action: perform-action
              perform_action: script.desligar_luzes
              target: {}
            icon_tap_action:
              action: none
          - type: tile
            entity: script.luz_ambiente
            icon: mdi:lightbulb-night
            hide_state: true
            hold_action:
              action: none
            tap_action:
              action: perform-action
              perform_action: script.luz_ambiente
              target: {}
            icon_tap_action:
              action: none
            features_position: bottom
            vertical: false
            name: Luz Ambiente
          - type: tile
            entity: script.luz_ambiente_em_100
            icon: mdi:lightbulb-night
            hide_state: true
            hold_action:
              action: none
            tap_action:
              action: perform-action
              perform_action: script.luz_ambiente_em_100
              target: {}
            icon_tap_action:
              action: none
            features_position: bottom
            vertical: false
            name: Luz Ambiente no máximo
          - type: tile
            entity: script.jantar
            icon: mdi:food-turkey
            hide_state: true
            hold_action:
              action: none
            tap_action:
              action: perform-action
              perform_action: script.jantar
              target: {}
            icon_tap_action:
              action: none
            features_position: bottom
            vertical: false
            name: Almoço/Jantar
          - type: tile
            entity: switch.wol_tv_sala
            features_position: bottom
            vertical: false
            tap_action:
              action: toggle
            icon_tap_action:
              action: none
            name: TV da Sala (On/Off)
            hold_action:
              action: navigate
              navigation_path: /sala-vertical/controle-da-tv-da-sala
          - type: tile
            entity: switch.modo_cinema
            icon: ''
            hide_state: true
            hold_action:
              action: none
            features_position: bottom
            vertical: false
            name: Modo Cinema
            icon_tap_action:
              action: none
            tap_action:
              action: toggle
          - type: tile
            entity: light.sala_tomada_do_sofa_lado_esquerdo_l4
            features_position: bottom
            vertical: false
            tap_action:
              action: toggle
            icon_tap_action:
              action: none
            name: Luz de Leitura
            icon: mdi:floor-lamp-torchiere
          - type: tile
            entity: light.luz_da_varanda
            features_position: bottom
            vertical: false
            tap_action:
              action: toggle
            icon_tap_action:
              action: none
            name: Luz da Varanda
            icon: ''
        column_span: 2
      - type: grid
        cards:
          - type: custom:slider-button-card
            card_mod:
              style: |
                :host {
                  max-height: 300px;
                  min-height: 300px;
                  height: 300px;
                  width: 100px;                        
                }
            entity: light.spots_da_tv
            slider:
              direction: bottom-top
              background: gradient
              use_state_color: true
              use_percentage_bg_opacity: true
              show_track: true
              toggle_on_click: false
              force_square: true
              show_attribute: false
            show_name: true
            show_state: true
            compact: false
            icon:
              show: true
              use_state_color: true
              tap_action:
                action: toggle
              icon: phu:single-spot
            action_button:
              mode: toggle
              icon: mdi:power
              show: true
              show_spinner: true
              tap_action:
                action: toggle
            attribute: brightness
            grid_options:
              columns: 3
              rows: 4
          - type: custom:slider-button-card
            entity: light.pendentes_da_tv
            slider:
              direction: bottom-top
              background: gradient
              use_state_color: true
              use_percentage_bg_opacity: true
              show_track: true
              toggle_on_click: false
              force_square: true
              show_attribute: false
            show_name: true
            show_state: true
            compact: false
            icon:
              show: true
              use_state_color: true
              tap_action:
                action: toggle
              icon: ''
            action_button:
              mode: toggle
              icon: mdi:power
              show: true
              show_spinner: true
              tap_action:
                action: toggle
            grid_options:
              columns: 3
              rows: 4
            name: Pendentes
            card_mod:
              style: |
                :host {
                  max-height: 300px;
                  min-height: 300px;
                  height: 300px;
                  width: 100px;                        
                }
          - type: custom:slider-button-card
            entity: light.pico_da_frente_do_sofa
            slider:
              direction: bottom-top
              background: gradient
              use_state_color: true
              use_percentage_bg_opacity: true
              show_track: true
              toggle_on_click: false
              force_square: true
              show_attribute: false
            show_name: true
            show_state: true
            compact: false
            icon:
              show: true
              use_state_color: true
              tap_action:
                action: toggle
              icon: mdi:wall-sconce-flat
            action_button:
              mode: toggle
              icon: mdi:power
              show: true
              show_spinner: true
              tap_action:
                action: toggle
            attribute: brightness
            grid_options:
              columns: 3
              rows: 4
            name: Pico frente
            card_mod:
              style: |
                :host {
                  max-height: 300px;
                  min-height: 300px;
                  height: 300px;
                  width: 100px;                        
                }
          - type: custom:slider-button-card
            entity: light.pico_costas_do_sofa
            slider:
              direction: bottom-top
              background: gradient
              use_state_color: true
              use_percentage_bg_opacity: true
              show_track: true
              toggle_on_click: false
              force_square: true
              show_attribute: false
            show_name: true
            show_state: true
            compact: false
            icon:
              show: true
              use_state_color: true
              tap_action:
                action: toggle
              icon: ''
            action_button:
              mode: toggle
              icon: mdi:power
              show: true
              show_spinner: true
              tap_action:
                action: toggle
            grid_options:
              columns: 3
              rows: 4
            name: Pico costas
            card_mod:
              style: |
                :host {
                  max-height: 300px;
                  min-height: 300px;
                  height: 300px;
                  width: 100px;                        
                }
          - type: custom:slider-button-card
            entity: light.dimmer_do_vao_de_luz
            slider:
              direction: bottom-top
              background: gradient
              use_state_color: true
              use_percentage_bg_opacity: true
              show_track: true
              toggle_on_click: false
              force_square: true
              show_attribute: false
            show_name: true
            show_state: true
            compact: false
            icon:
              show: true
              use_state_color: true
              tap_action:
                action: toggle
              icon: ''
            action_button:
              mode: toggle
              icon: mdi:power
              show: true
              show_spinner: true
              tap_action:
                action: toggle
            grid_options:
              columns: 3
              rows: 4
            card_mod:
              style: |
                :host {
                  max-height: 300px;
                  min-height: 300px;
                  height: 300px;
                  width: 100px;                        
                }
          - type: custom:slider-button-card
            card_mod:
              style: |
                ha-card.square slide-button-card {
                  max-height: 300px;
                  min-height: 300px;
                  height: 300px;
                  width: 100px;
                }                   
            entity: light.spots_da_entrada
            slider:
              direction: bottom-top
              background: gradient
              use_state_color: true
              use_percentage_bg_opacity: true
              show_track: true
              toggle_on_click: false
              force_square: true
              show_attribute: false
            show_name: true
            show_state: true
            compact: false
            icon:
              show: true
              use_state_color: true
              tap_action:
                action: toggle
              icon: phu:single-spot
            action_button:
              mode: toggle
              icon: mdi:power
              show: true
              show_spinner: true
              tap_action:
                action: toggle
            attribute: brightness
            grid_options:
              columns: 3
              rows: 4
          - type: custom:slider-button-card
            entity: light.spot_da_porta_do_corredor
            slider:
              direction: bottom-top
              background: gradient
              use_state_color: true
              use_percentage_bg_opacity: true
              show_track: true
              toggle_on_click: false
              force_square: true
              show_attribute: false
            show_name: true
            show_state: true
            compact: false
            icon:
              show: true
              use_state_color: true
              tap_action:
                action: toggle
              icon: phu:single-spot
            action_button:
              mode: toggle
              icon: mdi:power
              show: true
              show_spinner: true
              tap_action:
                action: toggle
            grid_options:
              columns: 3
              rows: 4
            card_mod:
              style: |
                ha-card.square slide-button-card {
                  max-height: 300px;
                  min-height: 300px;
                  height: 300px;
                  width: 100px;
                }                   
          - type: custom:slider-button-card
            entity: light.lustre_da_mesa_de_jantar
            slider:
              direction: bottom-top
              background: gradient
              use_state_color: true
              use_percentage_bg_opacity: true
              show_track: true
              toggle_on_click: false
              force_square: true
              show_attribute: false
            show_name: true
            show_state: true
            compact: false
            icon:
              show: true
              use_state_color: true
              tap_action:
                action: toggle
              icon: ''
            action_button:
              mode: toggle
              icon: mdi:power
              show: true
              show_spinner: true
              tap_action:
                action: toggle
            grid_options:
              columns: 3
              rows: 4
            card_mod:
              style: |
                :host {
                  max-height: 300px;
                  min-height: 300px;
                  height: 300px;
                  width: 100px;                        
                }
          - type: custom:gap-card
        column_span: 7
      - type: grid
        cards:
          - type: tile
            entity: script.controle_do_sofa
            features_position: bottom
            vertical: true
            name: Fechar sofá
            icon: mdi:sofa
            hide_state: true
            tap_action:
              action: perform-action
              perform_action: script.controle_do_sofa
              target: {}
              data:
                lado: ambos
                sentido: fechado
            icon_tap_action:
              action: none
            card_mod:
              style: |
                ha-state-icon {
                  --mdc-icon-size: 32px !important;
                  width: 32px !important;
                  height: 32px !important;
                }
          - type: tile
            entity: script.controle_do_sofa
            features_position: bottom
            vertical: true
            name: Abrir sofá
            icon: mdi:bed-king
            hide_state: true
            tap_action:
              action: perform-action
              perform_action: script.controle_do_sofa
              target: {}
              data:
                lado: ambos
                sentido: aberto
            icon_tap_action:
              action: none
            card_mod:
              style: |
                ha-state-icon {
                  --mdc-icon-size: 32px !important;
                  width: 32px !important;
                  height: 32px !important;
                }
          - type: custom:double-curtain-card
            left_entity: cover.cortina_da_sala_de_tv
            right_entity: cover.cortina_da_sala_de_jantar
            left_label: TV
            right_label: Varanda
            invert_left: false
            invert_right: false
            left_fixed_position: 30
            right_fixed_position: 30
            left_fixed_icon: mdi:door-open
            right_fixed_icon: mdi:door-open
            blink_motion: true
            name: Cortinas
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
                  - entity_id: media_player.music_assistant_*
              sort:
                method: entity_id
                numeric: false
                reverse: false
                ignore_case: false
                ip: false
              show_empty: false
          - type: custom:mushroom-vacuum-card
      - type: grid
        cards:
          - type: horizontal-stack
            cards:
              - type: thermostat
                entity: climate.ar_da_sala
                show_current_as_primary: false
                theme: ios-dark-mode-light-green-alternative
                features:
                  - type: climate-hvac-modes
                    hvac_modes:
                      - auto
                      - heat_cool
                      - heat
                      - cool
                      - dry
                      - fan_only
                      - 'off'
                  - type: climate-fan-modes
                    style: icons
                    fan_modes:
                      - auto
                      - high
                      - low
                      - medium
                      - turbo
                  - type: climate-preset-modes
                    style: icons
                    preset_modes:
                      - home
                      - eco
                      - windFree
            grid_options:
              columns: 12
              rows: auto
          - show_name: true
            show_icon: true
            type: button
            entity: media_player.spotify_familia_borges
            show_state: true
            tap_action:
              action: navigate
              navigation_path: /sala-vertical/4
      - type: grid
        cards:
          - type: custom:mushroom-title-card
            title: Utilitários
            grid_options:
              columns: full
            card_mod:
              style: |
                ha-card { 
                  margin-right: 0px;
                }
                .title {
                  font-size: 24px !important;
                  font-weight: bold !important;
                  text-color: blue;
                } 
          - type: horizontal-stack
            cards:
              - show_name: true
                show_icon: true
                type: button
                tap_action:
                  action: toggle
                entity: input_boolean.alexa_sala_emuso
                show_state: false
                icon_height: 50px
                hold_action:
                  action: navigate
                  navigation_path: /sala-vertical/media
            grid_options:
              columns: 3
              rows: auto
          - type: horizontal-stack
            cards:
              - show_name: true
                show_icon: true
                type: button
                tap_action:
                  action: navigate
                  navigation_path: /dashboard-tempo/tempo
                icon: mdi:weather-partly-rainy
                show_state: false
                hold_action:
                  action: none
                icon_height: 50px
                entity: binary_sensor.inmet_alerts
                name: Tempo
            grid_options:
              columns: 3
              rows: auto
          - type: horizontal-stack
            cards:
              - show_name: true
                show_icon: true
                type: button
                icon: mdi:air-conditioner
                tap_action:
                  action: navigate
                  navigation_path: /dashboard-climatizacao/climate
                name: Climatização da Casa
                show_state: false
                icon_height: 50px
                entity: binary_sensor.ar_qualquer_ligado
                hold_action:
                  action: perform-action
                  perform_action: script.desligar_todos_os_condicionadores_de_ar
                  target: {}
            grid_options:
              columns: 3
              rows: auto
          - type: horizontal-stack
            cards:
              - show_name: true
                show_icon: true
                type: button
                tap_action:
                  action: navigate
                  navigation_path: /map
                hold_action:
                  action: none
                show_state: false
                icon: mdi:map
                name: Mapa
                icon_height: 50px
                entity: sensor.angelo_borges_location_permission
            grid_options:
              columns: 3
              rows: auto
          - type: horizontal-stack
            cards:
              - show_name: true
                show_icon: true
                type: button
                tap_action:
                  action: navigate
                  navigation_path: /dashboard-plantas
                hold_action:
                  action: none
                show_state: false
                icon: mdi:sprout
                name: Plantas
                icon_height: 50px
                entity: image.simple_plant_picture_blueberry
            grid_options:
              columns: 3
              rows: auto
          - type: horizontal-stack
            cards:
              - show_name: true
                show_icon: true
                type: button
                tap_action:
                  action: navigate
                  navigation_path: /sala-vertical/wifi
                hold_action:
                  action: none
                show_state: false
                icon: mdi:wifi
                name: Internet
                icon_height: 50px
                entity: sensor.isp_status
            grid_options:
              columns: 3
              rows: auto
          - type: horizontal-stack
            cards:
              - show_name: true
                show_icon: true
                type: button
                tap_action:
                  action: navigate
                  navigation_path: /sala-vertical/system-monitor
                hold_action:
                  action: none
                show_state: false
                icon: mdi:poll
                name: System Monitor
                icon_height: 50px
                entity: binary_sensor.qemu_haos_200_integridade
            grid_options:
              columns: 3
              rows: auto
          - type: horizontal-stack
            cards:
              - show_name: true
                show_icon: true
                type: button
                tap_action:
                  action: navigate
                  navigation_path: /sala-vertical/schedule
                icon: ''
                show_state: false
                hold_action:
                  action: none
                icon_height: 50px
                entity: calendar.family
                name: Agenda
            grid_options:
              columns: 3
              rows: auto
        column_span: 2
    type: sections
    max_columns: 2
    theme: ios-dark-mode-blue-red
    cards: []
    icon: mdi:sofa
  - title: Schedule
    path: schedule
    icon: mdi:calendar
    type: custom:grid-layout
    subview: true
    cards:
      - type: calendar
        initial_view: dayGridMonth
        entities:
          - calendar.inbox
          - calendar.lista_de_tarefas_alexa
          - calendar.aantonelloborges_gmail_com
          - calendar.family
          - calendar.feriados_no_brasil
        theme: Caule Dark Green
      - type: custom:scheduler-card
        title: Agendamentos de dispositivos
        show_header_toggle: true
        time_step: 5
        sort_by:
          - state
          - relative-time
        display_options:
          primary_info: '{entity}: {action}'
          secondary_info:
            - relative-time
            - days
            - time
            - additional-tasks
          icon: action
        include:
          - button
          - calendar
          - light
          - media_player
          - script
          - switch
        exclude: []
  - title: Wifi
    path: wifi
    icon: mdi:wifi-star
    type: custom:grid-layout
    subview: true
    badges: []
    cards:
      - type: vertical-stack
        cards:
          - type: custom:layout-card
            layout_type: custom:grid-layout
            layout:
              grid-template-columns: 30% 30% 15% 25%
              grid-template-areas: |
                "gauge1 gauge2 ping qrcode"
            cards:
              - type: gauge
                entity: sensor.speedtest_baixar
                name: Download
                unit: Mbps
                max: 500
                min: 0
                needle: true
                severity:
                  green: 300
                  yellow: 100
                  red: 0
              - type: gauge
                entity: sensor.speedtest_carregar
                unit: Mbps
                min: 0
                needle: true
                severity:
                  green: 180
                  yellow: 50
                  red: 0
                name: Upload
                max: 380
              - type: entity
                entity: sensor.speedtest_ping
                name: Ping
                unit: ms
                state_color: true
              - type: picture
                image_entity: image.cerberus_wifi
                alt_text: Cerberus Wifi
                tap_action:
                  action: none
                hold_action:
                  action: none
          - type: horizontal-stack
            cards:
              - type: vertical-stack
                cards:
                  - type: custom:uptime-card
                    entity: binary_sensor.uptimekuma_isp
                    hours_to_show: 0.5
                    title_adaptive_color: true
                    status_adaptive_color: true
                    tooltip_adaptive_color: true
                    icon_adaptive_color: true
                    icon: mdi:web
                    ko-icon: mdi:web-cancel
                    update_interval: 5
                    severity: 10
                    alias:
                      - ok: Conectado
                      - ko: Desconectado
                    title_template: Internet (last 30m)
                    bar:
                      height: 26
                    color: {}
                  - type: custom:uptime-card
                    entity: binary_sensor.uptimekuma_isp
                    hours_to_show: 3
                    title_adaptive_color: true
                    status_adaptive_color: true
                    tooltip_adaptive_color: true
                    icon_adaptive_color: true
                    icon: mdi:web
                    ko-icon: mdi:web-cancel
                    update_interval: 60
                    severity: 10
                    alias:
                      - ok: Conectado
                      - ko: Desconectado
                    title_template: Internet (last 3h)
                    init: {}
                    bar:
                      height: 26
                  - type: custom:uptime-card
                    entity: binary_sensor.uptimekuma_isp
                    hours_to_show: 24
                    title_adaptive_color: true
                    status_adaptive_color: true
                    tooltip_adaptive_color: true
                    icon_adaptive_color: true
                    icon: mdi:web
                    ko-icon: mdi:web-cancel
                    update_interval: 300
                    severity: 10
                    alias:
                      - ok: Conectado
                      - ko: Desconectado
                    title_template: Internet (last 24h)
                    init: {}
                    bar:
                      height: 26
          - type: history-graph
            entities:
              - entity: sensor.speedtest_baixar
              - entity: sensor.speedtest_carregar
            logarithmic_scale: true
            hours_to_show: 3
      - type: vertical-stack
        cards:
          - type: custom:gap-card
          - type: custom:mushroom-chips-card
            chips:
              - type: back
            alignment: justify
          - type: custom:gap-card
  - type: custom:grid-layout
    path: controle-da-tv-da-sala
    title: Controle da TV da Sala
    icon: mdi:television
    subview: true
    cards:
      - type: custom:lg-remote-control
        entity: media_player.lg_tv_sala
        name: ''
        mac: 74:E6:B8:46:F1:71
        sources:
          - icon: mdi:youtube
            name: YouTube
          - icon: amazon
            name: Prime Video
          - icon: disney
            name: Disney+
          - icon: phu:apple-tv
            name: Apple TV
          - icon: mdi:netflix
            name: Netflix
          - icon: mdi:spotify
            name: Spotify - Músicas e podcasts
        color_buttons: false
        av_receiver_family: ''
        ampli_entity: ''
        dimensions:
          scale: '1.4'
          border_width: 2px
        grid_options:
          columns: full
        channels:
          - image: /local/lg_remote/tv_logo/cnn-logo-1522x723.png
            number: '321'
  - title: Media
    type: sections
    icon: mdi:music
    cards: []
    subview: true
    max_columns: 4
    top_margin: true
    sections:
      - type: grid
        cards:
          - type: heading
            heading: New section
            heading_style: title
            grid_options:
              columns: full
          - type: horizontal-stack
            cards:
              - type: custom:maxi-media-player
                sections:
                  - player
                entities:
                  - media_player.spotify_familia_borges
                topFavorites:
                  - ''
                entitiesToIgnoreVolumeLevelFor: []
                playerVolumeEntityId: media_player.echo_show_sala
              - type: custom:maxi-media-player
                sections:
                  - media browser
                  - queue
                  - groups
                  - grouping
                  - volumes
                entities:
                  - media_player.spotify_familia_borges
                topFavorites:
                  - ''
                playerVolumeEntityId: media_player.echo_show_sala
                startSection: media browser
                favoritesItemsPerRow: 1
                artworkAsBackground: false
            grid_options:
              columns: full
        column_span: 4
```
![Dashboard Sala - bug](https://github.com/aantonelloborges/codesamples/assets/24994711/f323641b-94e9-4dbd-986b-cb9b89f5f444)


https://github.com/aantonelloborges/codesamples/assets/24994711/46446541-255f-4780-af4b-84ba84d1212c

