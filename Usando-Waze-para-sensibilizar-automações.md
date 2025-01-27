## 1. Configurar o script para acessar o Waze

Abaixo está o exemplo de script para consultar o ETA diretamente (considerando um destino fixo).


```Python

import requests

def get_eta_waze(origin_lat, origin_lon, destination_lat, destination_lon, region='EU'):
    url = f"https://www.waze.com/row-RoutingManager/routingRequest"
    #url = f"https://www.waze.com/row-RoutingManager/routingRequest?from=x:4.4024643+y:51.2194475&to=x:4.3517103+y:50.8503396&at=0&returnJSON=true&returnGeometries=false&returnInstructions=false&timeout=60000&nPaths=1&clientVersion=4.0.0&options=AVOID_TRAILS:t,ALLOW_UTURNS:t"
    params = {
        'from': f'x:{origin_lon} y:{origin_lat}',  # Origem: longitude primeiro, depois latitude
        'to': f'x:{destination_lon} y:{destination_lat}',  # Destino: longitude primeiro, depois latitude
        'at': 0,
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
        'Accept': 'application/json'
    }

    try:
        response = requests.get(url, params=params, headers=headers)
        print(f"Status Code: {response.status_code}")
        print(f"Resposta bruta: {response.text}")  # Depuração: Mostra a resposta completa

        if response.status_code == 200:
            data = response.json()
            eta_seconds = data['response']['totalRouteTime']
            eta_minutes = eta_seconds // 60
            return eta_minutes
        else:
            print(f"Erro na API Waze: {response.status_code}")
            return None
    except Exception as e:
        print(f"Erro ao conectar ao Waze API: {e}")
        return None


# Teste
if __name__ == "__main__":
    # Coordenadas da origem (exemplo) e destino (sua casa)
    origin_lat, origin_lon = -23.55052, -46.633308  # Exemplo: localização atual
    dest_lat, dest_lon = -23.567, -46.647          # Exemplo: casa
    eta = get_eta_waze(origin_lat, origin_lon, dest_lat, dest_lon)
    print(f"ETA para casa: {eta} minutos")
```

## 2. Criar o comando no Home Assistant

Adicione o seguinte comando em configuration.yaml para executar o script:

```
shell_command:
  consultar_eta_waze: "python3 /config/scripts/waze_eta.py {{ origin_lon }} {{ origin_lat }} {{ dest_lat }} {{ dest_lon }}"
```

## 3. Automação para ligar o ar-condicionado

Crie uma automação para executar o comando e verificar o ETA:

```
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