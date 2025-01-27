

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
