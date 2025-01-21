```Python


import boto3
import pymysql
import requests
import datetime
import os

# Configurações de conexão
DB_CONFIG = {
    'host': os.getenv('DB_HOST'),
    'user': os.getenv('DB_USER'),
    'password': os.getenv('DB_PASSWORD'),
    'database': os.getenv('DB_NAME')
}
EFS_MOUNT_POINT = "/mnt/efs"

# Lambda handler
def lambda_handler(event, context):
    # Conectar ao banco de dados
    connection = pymysql.connect(**DB_CONFIG)
    cursor = connection.cursor(pymysql.cursors.DictCursor)
    
    # Consultar os dados dos clientes
    query = "SELECT id, email, payment_id, nfs_path, last_email_date, created_at, nfs_deactivated FROM clients"
    cursor.execute(query)
    clients = cursor.fetchall()
    
    # Iterar sobre os clientes
    for client in clients:
        payment_status = check_payment_status(client['payment_id'])
        
        if payment_status == "PAID":
            print(f"Pagamento confirmado para o cliente {client['id']}")
            continue
        
        # Se o pagamento não foi realizado
        handle_unpaid_client(client, cursor, connection)
    
    # Fechar conexão com o banco
    cursor.close()
    connection.close()

# Verificar status de pagamento via API
def check_payment_status(payment_id):
    api_url = f"https://api.pagamento.com/v1/payments/{payment_id}/status"
    headers = {"Authorization": f"Bearer {os.getenv('PAYMENT_API_KEY')}"}
    
    response = requests.get(api_url, headers=headers)
    response_data = response.json()
    
    return response_data.get("status")

# Gerenciar cliente inadimplente
def handle_unpaid_client(client, cursor, connection):
    # Enviar e-mail a cada 5 dias
    last_email_date = client['last_email_date']
    if not last_email_date or (datetime.date.today() - last_email_date).days >= 5:
        send_email(client['email'])
        update_last_email_date(client['id'], cursor, connection)
    
    # Deletar pasta após 30 dias e atualizar status no banco
    created_at = client['created_at']
    if not client['nfs_deactivated'] and (datetime.date.today() - created_at).days >= 30:
        delete_nfs_folder(client['nfs_path'])
        update_nfs_status(client['id'], cursor, connection)

# Enviar e-mail via SES
def send_email(email):
    ses = boto3.client('ses', region_name='us-east-1')
    ses.send_email(
        Source=os.getenv('EMAIL_SOURCE'),
        Destination={'ToAddresses': [email]},
        Message={
            'Subject': {'Data': 'Pagamento pendente'},
            'Body': {'Text': {'Data': 'Seu pagamento está pendente. O serviço NFS foi desativado após 30 dias.'}}
        }
    )
    print(f"E-mail enviado para {email}")

# Atualizar data do último e-mail no banco de dados
def update_last_email_date(client_id, cursor, connection):
    query = "UPDATE clients SET last_email_date = %s WHERE id = %s"
    cursor.execute(query, (datetime.date.today(), client_id))
    connection.commit()

# Atualizar status do NFS no banco de dados
def update_nfs_status(client_id, cursor, connection):
    query = "UPDATE clients SET nfs_deactivated = TRUE WHERE id = %s"
    cursor.execute(query, (client_id,))
    connection.commit()
    print(f"NFS desativado no banco para o cliente {client_id}")

# Deletar pasta no NFS
def delete_nfs_folder(nfs_path):
    full_path = os.path.join(EFS_MOUNT_POINT, nfs_path)
    if os.path.exists(full_path):
        for root, dirs, files in os.walk(full_path, topdown=False):
            for file in files:
                os.remove(os.path.join(root, file))
            for dir in dirs:
                os.rmdir(os.path.join(root, dir))
        os.rmdir(full_path)
        print(f"Pasta {full_path} deletada")
    else:
        print(f"Pasta {full_path} não encontrada")

```
