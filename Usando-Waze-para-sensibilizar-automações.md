## 1. Configurar o script para acessar o Waze

Abaixo está o exemplo de script para consultar o ETA diretamente (considerando um destino fixo).


```Python
import requests

def get_eta_waze(destination_lat, destination_lon, region='EU'):
    # URL para consultar o ETA
    url = f"https://www.waze.com/row-RoutingManager/routingRequest"
    params = {
        'from': 'user',  # Isso faz com que o Waze use a localização do usuário autenticado
        'to': f'{destination_lat},{destination_lon}',
        'region': region,
        'returnGeometries': False,
        'returnInstructions': False,
        'timeout': 60000
    }

    try:
        response = requests.get(url, params=params)
        if response.status_code == 200:
            data = response.json()
            # Extrair o ETA em minutos
            eta_seconds = data['response']['totalRouteTime']
            eta_minutes = eta_seconds // 60
            return eta_minutes
        else:
            return None
    except Exception as e:
        print(f"Erro ao consultar o Waze API: {e}")
        return None

# Teste
if __name__ == "__main__":
    # Coordenadas fixas do destino (sua casa)
    dest_lat, dest_lon = -23.567, -46.647
    eta = get_eta_waze(dest_lat, dest_lon)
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