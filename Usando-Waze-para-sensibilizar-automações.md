## 1. Configurar a latitude de longitude da sua residencia no secrets.yaml do HA

No arquivo secrets.yaml (normalmente na mesma pasta que o configuration.yaml), adicione as variáveis de latitude e longitude:

```yaml
dest_latitude: -23.567  # Latitude do destino
dest_longitude: -46.647  # Longitude do destino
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
        sys.exit(1)

    origin_lat = float(sys.argv[1])
    origin_lon = float(sys.argv[2])
    dest_lat = float(sys.argv[3])
    dest_lon = float(sys.argv[4])

    eta = get_eta_waze(origin_lat, origin_lon, dest_lat, dest_lon)
    if eta is not None:
        print(f"ETA: {eta} minutos")
    else:
        print("Não foi possível calcular o ETA.")
```

## 3. Criar o comando no Home Assistant

Adicione o seguinte comando em configuration.yaml para executar o script:

```yaml
shell_command:
  calcular_eta: "python3 /config/scripts/waze_eta.py {{ states('device_tracker.meu_celular_lat') }} {{ states('device_tracker.meu_celular_lon') }} {{ secret dest_latitude }} {{ secret dest_longitude }}"
```

## 4. Automação para ligar o ar-condicionado

Crie uma automação para executar o comando e verificar o ETA:

```yaml
automation:
  - alias: "Ativar ar-condicionado baseado no ETA do Waze"
    trigger:
      - platform: time_pattern
        minutes: "/5"  # Executa a cada 5 minutos
    condition: []
    action:
      - variables:
          origin_lon: -23.55052 # Latitude da origem ou posição atual
          origin_lat: -46.633308 # Longitude da origem ou posição atual
          dest_lat: -23.567  # Latitude da casa
          dest_lon: -46.647  # Longitude da casa
      - service: shell_command.consultar_eta_waze
        data:
          origin_lon: "{{ origin_lon }}"
          origin_lat: "{{ origin_lat }}"
          dest_lat: "{{ dest_lat }}"
          dest_lon: "{{ dest_lon }}"
      - condition: template
        value_template: "{{ (shell_command_output | int) < 15 }}" # Verifica se o ETA é menor que 15 minutos
      - service: climate.turn_on
        target:
          entity_id: climate.seu_ar_condicionado
```