## 1. Configurar o script para acessar o Waze

Abaixo está o exemplo de script para consultar o ETA diretamente (considerando um destino fixo).


```Python

import requests

def get_eta_waze(origin_lat, origin_lon, destination_lat, destination_lon, region='EU'):
    url = f"https://www.waze.com/row-RoutingManager/routingRequest"
    params = {
        'from': f'{origin_lat},{origin_lon}',  # Origem explícita
        'to': f'{destination_lat},{destination_lon}',  # Destino
        'region': region,
        'returnGeometries': False,
        'returnInstructions': False,
        'timeout': 60000
    }

    try:
        response = requests.get(url, params=params)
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
  consultar_eta_waze: "python3 /config/scripts/waze_eta.py {{ dest_lat }} {{ dest_lon }}"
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
          dest_lat: -23.567  # Latitude da casa
          dest_lon: -46.647  # Longitude da casa
      - service: shell_command.consultar_eta_waze
        data:
          dest_lat: "{{ dest_lat }}"
          dest_lon: "{{ dest_lon }}"
      - condition: template
        value_template: "{{ (shell_command_output | int) < 15 }}" # Verifica se o ETA é menor que 15 minutos
      - service: climate.turn_on
        target:
          entity_id: climate.seu_ar_condicionado
```