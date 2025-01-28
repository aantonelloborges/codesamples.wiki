## 1. Configurar a latitude de longitude da sua residencia no secrets.yaml do HA

No arquivo secrets.yaml (normalmente na mesma pasta que o configuration.yaml), adicione as variáveis de latitude e longitude:

```yaml
casa_longitude: -23.567  # Latitude do destino
casa_longitude: -46.647  # Longitude do destino
```

## 2. Configurar o script para acessar o Waze

Abaixo está o exemplo de script para consultar o ETA diretamente (considerando um destino fixo).


```Python


import requests
import sys

def get_eta_waze(origin_lat, origin_lon, destination_lat, destination_lon, region='EU'):
    url = "https://www.waze.com/row-RoutingManager/routingRequest"
    params = {
        'from': f'x:{origin_lon} y:{origin_lat}',  # Origem: longitude primeiro
        'to': f'x:{destination_lon} y:{destination_lat}',  # Destino: longitude primeiro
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
                print("Erro: Resposta JSON não contém os dados esperados.")
                return None
        else:
            print(f"Erro na API Waze: Status Code {response.status_code}")
            return None
    except Exception as e:
        print(f"Erro ao conectar ao Waze API: {e}")
        return None


if __name__ == "__main__":
    # Pega os argumentos da linha de comando
    if len(sys.argv) != 5:
        print("Uso: python3 waze_eta.py <origin_lat> <origin_lon> <dest_lat> <dest_lon>")
        print(sys.argv)
        sys.exit(1)

    origin_lat = float(sys.argv[1])
    origin_lon = float(sys.argv[2])
    dest_lat = float(sys.argv[3])
    dest_lon = float(sys.argv[4])


    # Calcula o ETA
    eta = get_eta_waze(origin_lat, origin_lon, dest_lat, dest_lon)

    # Envia o resultado para o shell_command
    if eta is not None:
        print(eta)  # Este é o valor que o Home Assistant captura
        sys.exit(0)  # Indica sucesso
    else:
        sys.exit(1)  # Indica erro

```

## 3. Criar o comando no Home Assistant

Adicione o seguinte comando em configuration.yaml para executar o script:

```yaml
shell_command:
  consultar_eta: "python3 /config/scripts/waze_eta.py {{ current_lat }} {{ current_lon }} {{ dest_lat }} {{ dest_lon }}"
```

Importante substituir o "meu_celular" pelo id do seu dispositivo/smartphone.

## 4. Automação para ligar o ar-condicionado

Crie uma automação para executar o comando e verificar o ETA:

```yaml

EM AJUSTES - GERANDO ERRO



alias: "[Internal Service] Ativar ar-condicionado com Google Maps ETA"
description: ""
triggers:
  - trigger: time_pattern
    minutes: /5
    enabled: false
  - trigger: event
    event_type: ETA
    event_data: {}
conditions: []
actions:
  - action: shell_command.calcular_eta
    metadata: {}
    data: {}
    response_variable: shell_command_output
  - if:
      - condition: template
        value_template: "{{ shell_command_output | int < 15 }}"
    then:
      - action: script.ar_condicionado_ligar_todos
        metadata: {}
        data:
          temperatura: 22
          ligar_quarto_de_hospedes: false
          ligar_escritorio: false
          ligar_suite: false
          ligar_sala: true
          hvac_mode_selection: cool
mode: single


```