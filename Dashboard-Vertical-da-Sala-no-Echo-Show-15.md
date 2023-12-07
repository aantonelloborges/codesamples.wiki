```
title: Default
background: var(--background-image)
views:
  - path: default_view
    title: Todos os Sensores
    icon: mdi:home-assistant
    visible:
      - user: d9476aeca2cd495f88335acbf4dc255f
      - user: cc4a6567258f4d739e5aac7473de55e8
      - user: 3d0ec027584445f98e4d84b7b3f5db8f
    subview: false
    type: custom:grid-layout
    theme: ios-dark-mode-blue-red
    badges:
      - entity: person.angelo_borges
      - entity: person.giani_borges
    cards:
      - type: conditional
        conditions:
          - condition: state
            entity: binary_sensor.night_routines_enabled
            state: 'on'
        card:
          type: custom:auto-entities
          card:
            type: entities
            title: Lights on
            state_color: true
            show_header_toggle: true
          filter:
            include:
              - entity_id: light.*
                state: 'on'
              - entity_id: switch.modo_cinema
                state: 'on'
              - entity_id: media_player.*
                state: 'on'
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
          sort:
            method: state
            numeric: true
          show_empty: false
      - type: custom:expander-card
        gap: 0.6em
        padding: 1em
        clear: false
        title: Forecast
        overlay-margin: 2em
        child-padding: 0.5em
        button-background: transparent
        expanded: false
        cards:
          - type: custom:hourly-weather
            entity: weather.forecast_casa
            name: Previsão nas próximas horas
            icons: true
            show_wind: barb-speed-and-direction
            show_date: boundary
            show_precipitation_amounts: true
            show_precipitation_probability: true
            num_segments: '24'
          - type: custom:weather-radar-card
            card_title: Tempo
            data_source: RainViewer-TWC
            map_style: Light
            zoom_level: 9
            show_marker: true
            static_map: false
            show_scale: true
            show_range: true
            show_playback: true
            show_zoom: true
            square_map: false
            show_recenter: true
            extra_labels: false
            marker_latitude: -23.6596406
            marker_longitude: null
        title-card:
          type: custom:layout-card
          layout_type: custom:grid-layout
          layout:
            grid-template-columns: 20% 1fr
            grid-template-areas: |
              "left right"
          cards:
            - show_current: true
              show_forecast: false
              type: weather-forecast
              entity: weather.forecast_casa
              forecast_type: daily
            - show_current: false
              show_forecast: true
              type: weather-forecast
              entity: weather.forecast_casa
              forecast_type: daily
              secondary_info_attribute: humidity
      - square: false
        type: grid
        cards:
          - show_name: true
            show_icon: true
            type: button
            tap_action:
              action: toggle
            entity: light.luz_da_sala_de_jantar
            show_state: false
            icon: mdi:chandelier
          - square: false
            type: grid
            cards:
              - show_name: true
                show_icon: true
                type: button
                tap_action:
                  action: toggle
                entity: light.spots_da_entrada
                show_state: false
                icon: mdi:lightbulb-spot
              - show_name: true
                show_icon: true
                type: button
                tap_action:
                  action: toggle
                entity: light.spots_da_tv
                show_state: false
                icon: mdi:lightbulb-spot
            columns: 1
          - type: light
            entity: light.luz_de_leitura_1
          - show_name: true
            show_icon: true
            type: button
            tap_action:
              action: toggle
            entity: switch.modo_cinema
            show_state: false
        columns: 4
      - type: custom:layout-card
        layout_type: custom:grid-layout
        cards:
          - type: vertical-stack
            cards:
              - type: custom:mushroom-person-card
                entity: person.angelo_borges
                icon_type: entity-picture
                primary_info: name
                secondary_info: state
                fill_container: true
              - type: custom:mushroom-person-card
                entity: person.giani_borges
                layout: horizontal
                icon_type: entity-picture
              - type: custom:mushroom-person-card
                layout: horizontal
                icon_type: entity-picture
                entity: device_tracker.320i
              - show_name: false
                show_icon: true
                show_state: true
                type: glance
                entities:
                  - entity: binary_sensor.320i_check_control_messages
                  - entity: binary_sensor.320i_condition_based_services
                  - entity: binary_sensor.320i_door_lock_state
                  - entity: binary_sensor.320i_windows
                  - entity: binary_sensor.320i_lids
                  - entity: sensor.320i_remaining_range_total
                state_color: true
                columns: 3
              - type: custom:auto-entities
                card:
                  type: entities
                  title: Alertas de bateria
                  state_color: true
                  show_header_toggle: false
                filter:
                  include:
                    - entity_id: sensor.*battery*
                      state: <=30
                  exclude:
                    - entity_id: sensor.*conduit_battery*
                show_empty: false
                sort:
                  method: state
                  numeric: true
          - type: vertical-stack
            cards:
              - type: map
                entities:
                  - entity: person.angelo_borges
                  - entity: person.giani_borges
                  - entity: device_tracker.320i
                  - entity: zone.home
                  - entity: zone.b32
                dark_mode: true
                default_zoom: 11
              - type: picture
                image: http://192.168.1.247:8123/local/wifi/qrcode.jpg
                hold_action:
                  action: none
                tap_action:
                  action: navigate
                  navigation_path: /sala-vertical/wifi
        layout:
          grid-template-columns: 50% 50%
          grid-template-areas: |
            "left left"
      - type: custom:layout-card
        layout_type: custom:grid-layout
        cards:
          - type: calendar
            entities:
              - calendar.feriados_no_brasil
              - calendar.aantonelloborges_gmail_com
          - type: vertical-stack
            cards:
              - type: custom:mushroom-alarm-control-panel-card
                entity: alarm_control_panel.home_alarm
                states:
                  - armed_home
                  - armed_away
                fill_container: false
                show_keypad: true
        layout:
          100%grid-template-columns: 100%
          grid-template-areas: |
            "center"
  - title: Wifi
    path: wifi
    icon: mdi:wifi-star
    type: custom:grid-layout
    subview: true
    badges: []
    cards:
      - type: horizontal-stack
        cards:
          - type: gauge
            entity: sensor.speedtest_baixar
            name: Download
            unit: Mbps
            max: 300
            min: 0
            needle: true
            severity:
              green: 200
              yellow: 100
              red: 0
          - type: gauge
            entity: sensor.speedtest_carregar
            unit: Mbps
            min: 0
            needle: true
            severity:
              green: 100
              yellow: 50
              red: 0
            name: Upload
            max: 150
          - type: entity
            entity: sensor.speedtest_ping
            name: Ping
            unit: ms
            state_color: true
      - type: picture
        image: http://192.168.1.247:8123/local/wifi/qrcode.jpg
        alt_text: Cerberus Network
        tap_action:
          action: navigate
          navigation_path: /sala-vertical/default_view
        hold_action:
          action: none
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
        title_template: Internet (last 30m)
        init: {}
        bar:
          height: 26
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
        title_template: Internet (last 3h)
        bar:
          height: 26
        color: {}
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
```
![Dashboard Sala - bug](https://github.com/aantonelloborges/codesamples/assets/24994711/f323641b-94e9-4dbd-986b-cb9b89f5f444)


https://github.com/aantonelloborges/codesamples/assets/24994711/46446541-255f-4780-af4b-84ba84d1212c

