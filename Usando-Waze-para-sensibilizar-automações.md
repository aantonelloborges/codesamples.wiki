## 1. Configurar a latitude de longitude da sua residencia no secrets.yaml do HA

No arquivo secrets.yaml (normalmente na mesma pasta que o configuration.yaml), adicione as variáveis de latitude e longitude:

```yaml
casa_longitude: -23.567  # Latitude do destino
casa_longitude: -46.647  # Longitude do destino
```

## 2. Configurar o script para acessar o Waze

No VSCode da sua instalação, crie um sub-diretório chamado "/scripts" abaixo do diretório "/config" e crie o arquivo (waze_eta.py) do script nessa pasta.

Abaixo está o código do script que irá consultar o ETA diretamente do Waze (considerando um destino fixo).


```Python


import requests
import sys

def get_eta_waze(origin_lat, origin_lon, destination_lat, destination_lon, region='EU'):
    url = "https://www.waze.com/row-RoutingManager/routingRequest"
    params = {
        'from': f'x:{origin_lon} y:{origin_lat}',
        'to': f'x:{destination_lon} y:{destination_lat}',
        'region': region,
        'returnGeometries': False,
        'returnInstructions': False,
        'timeout': 60000,
        'returnJSON': True,
        'nPaths': 1,
        'clientVersion': '4.0.0',
        'options': 'AVOID_TRAILS:t,ALLOW_UTURNS:t'
    }

    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36',
        'Accept': '*/*',
        'Content-Type': 'application/json'
    }

    try:
        response = requests.get(url, params=params, headers=headers)
        if response.status_code == 200:
            data = response.json()
            if "response" in data and "totalRouteTime" in data['response']:
                eta_seconds = data['response']['totalRouteTime']
                eta_minutes = eta_seconds // 60
                return eta_minutes
            else:
                print("Erro: JSON repsonse structure problem")
                return None
        else:
            print(f"Erro na API Waze: Status Code {response.status_code}")
            return None
    except Exception as e:
        print(f"Waze API connection error: {e}")
        return None


if __name__ == "__main__":
    # Get command line arguments
    if len(sys.argv) != 5:
        print("Uso: python3 waze_eta.py <origin_lat> <origin_lon> <dest_lat> <dest_lon>")
        print(sys.argv)
        sys.exit(1)

    origin_lat = float(sys.argv[1])
    origin_lon = float(sys.argv[2])
    dest_lat = float(sys.argv[3])
    dest_lon = float(sys.argv[4])


    # ETA Calc
    eta = get_eta_waze(origin_lat, origin_lon, dest_lat, dest_lon)

    # Return resulta to shell_command
    if eta is not None:
        print(eta)  #Return ETA
        sys.exit(0)  # Success code
    else:
        sys.exit(1)  # Error code

```

## 3. Criar o comando no Home Assistant

Adicione o seguinte comando em configuration.yaml para executar o script:

```yaml
shell_command:
  consultar_eta: "python3 /config/scripts/waze_eta.py {{ current_lat }} {{ current_lon }} {{ dest_lat }} {{ dest_lon }} EU"
```

## 4. Criação de um script para executar as ações (scripts lidam melhor com variáveis)

```yaml
alias: "[Internal Services][Script] Ativar ar-condicionado com Waze ETA"
description: ""
fields:
  current_latitude:
    selector:
      number:
        min: -90
        max: 90
    name: Latitude Atual
    description: Latitude do Dispositivo
    required: true
  current_longitude:
    selector:
      number:
        min: -180
        max: 180
    name: Longitude Atual
    description: Longitude do Dispositivo
    required: true
  ETA:
    selector:
      number:
        min: 1
        max: 100
    name: ETA
    description: Tempo em mínutos para a chegada ao destino
    default: 15
    required: true
sequence:
  - data:
      message: >
        Origin: {{ current_latitude }}, {{ current_longitude }} Destination: {{
        states('input_text.casa_latitude') }}, {{
        states('input_text.casa_longitude') }} ETA: {{ ETA }}
      level: info
    action: system_log.write
  - action: shell_command.consultar_eta
    data:
      current_lat: "{{ current_latitude }}"
      current_lon: "{{ current_longitude }}"
      dest_lat: "{{ states('input_text.casa_latitude') }}"
      dest_lon: "{{ states('input_text.casa_longitude') }}"
    response_variable: shell_command_output
  - data:
      message: |
        shell_command_output: {{ shell_command_output }}
      level: info
    action: system_log.write
  - if:
      - condition: template
        value_template: "{{ 0 < (shell_command_output['stdout'] | int) < (ETA | int) }}"
    then:
      - data:
          temperatura: 22
          ligar_quarto_de_hospedes: false
          ligar_escritorio: false
          ligar_suite: false
          ligar_sala: true
          hvac_mode_selection: cool
        action: script.ar_condicionado_ligar_todos

```

## 5. Automação para aplicar os triggers e condições de execução do script

Crie uma automação para executar o script de ETA

```yaml
alias: "[Internal Service][Automation] Triggers e condições do Waze ETA"
description: ""
triggers:
  - trigger: time_pattern
    minutes: /5
    enabled: true
conditions:
  - condition: state
    entity_id: person.angelo_borges
    state: not_home
    enabled: true
actions:
  - action: script.internal_services_script_ativar_ar_condicionado_com_waze_eta
    metadata: {}
    data:
      current_latitude: >-
        {{ state_attr('device_tracker.iphone_de_angelo_corporativo', 'latitude')
        }}
      current_longitude: >-
        {{ state_attr('device_tracker.iphone_de_angelo_corporativo',
        'longitude') }}
      ETA: 15
  - action: script.internal_services_script_ativar_ar_condicionado_com_waze_eta
    metadata: {}
    data:
      current_latitude: "-23.69"
      current_longitude: "-46.4222"
      ETA: 24
    enabled: false
mode: single

```

Não esqueça de alterar as entidades:
- person.<seu_usuário_associado_ao_dispositivo>
- device_tracker.<seu_device>