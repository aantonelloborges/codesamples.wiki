# 1. Acesse o Banco de Dados do Home Assistant

O Home Assistant usa o SQLite por padrão para armazenar dados históricos. Para acessar o banco de dados:
* Conecte-se ao seu Home Assistant via SSH ou Terminal do Add-on.
* Navegue até o diretório do banco de dados:

```sh
cd /config
```

* Abra o banco de dados usando SQLite:

```sh
sqlite3 home-assistant_v2.db
```

* Liste as tabelas para encontrar onde os dados de energia estão armazenados:

```sql
.tables
```

* Normalmente, os dados de energia estão na tabela statistics ou statistics_short_term. Para visualizar os registros:

```sql
SELECT * FROM statistics WHERE metadata_id = (SELECT id FROM statistics_meta WHERE statistic_id = 'sensor.nome_do_sensor') ORDER BY created DESC LIMIT 10;
```

Substitua sensor.nome_do_sensor pelo nome correto do seu sensor de energia.


# 2. Exclua os Registros Zerados

Para remover os registros onde o valor de energia é zero:

```sql
DELETE FROM statistics WHERE state = 0 AND metadata_id = (SELECT id FROM statistics_meta WHERE statistic_id = 'sensor.nome_do_sensor');
```

Se os dados estiverem na tabela statistics_short_term, repita o comando para essa tabela:

```sql
DELETE FROM statistics_short_term WHERE state = 0 AND metadata_id = (SELECT id FROM statistics_meta WHERE statistic_id = 'sensor.nome_do_sensor');
```


# 3. Saia do SQL Lite e reinicie o Home Assistant

```sql
.exit
```

```sh
ha core restart
```


Não esqueça de realizar um backup do seu ambiente antes!

```sh
cp /config/home-assistant_v2.db /config/home-assistant_v2_backup.db
```


# 4. É possível remover via Ferramenta do Desenvolvedor... porém...

	1.	Vá para Configurações → Configuração do dispositivo e serviços → Estatísticas (ou diretamente em Desenvolvedor → Estatísticas)
	2.	Localize o sensor de energia específico na lista
	3.	Selecione Ajustar estatísticas
	4.	Se houver um valor incorreto (como 0), você pode:
	5.	Alterar manualmente o valor para o correto
	6.	Excluir a entrada errada

        Limitações
	* A interface gráfica permite ajustar ou excluir apenas alguns registros, mas não remove entradas antigas já armazenadas no banco de dados.
	* Se os registros de energia zerados persistirem, pode ser necessário apagar os dados via SQLite (como mencionado anteriormente).

        Se precisar de um método 100% garantido para remover os dados, a edição direta do banco de dados ainda é a melhor alternativa.