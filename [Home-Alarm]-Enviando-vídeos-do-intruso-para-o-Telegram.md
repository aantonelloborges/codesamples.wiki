# 1. Contexto

Gerar uma automação que quando invocada chamará um comando bash para gravar pequenos vídeos de 10 e 30 segundos e envia-los para o Telegram

# 2. Requisitos
## 2.1. Conhecimento básico de linux, YAML, Configurações do Home Assistant 
## 2.2. FFMPEG instalado
```bash
apt update && apt install -y ffmpeg
```
## 2.3. Camera configurada e acessível via RTSP
## 2.4. Telegram configurado para recebimento de notificações

# 3. Estrutura
## 3.1. Código

### 3.1.1. "configuration.yaml"
Fará o include dos arquivos yaml ("shell_commands.yaml", "secrets.yaml", automations.yaml, scripts.yaml...)

### 3.1.2. "shell_commands.yaml"
Possuirá as variáveis dos comandos as serem executados no shell (nossos comandos não estarão neste arquivo por possuirem dados sensíveis como IPs de cameras, logins e senhas)

### 3.1.3. "secrets.yaml"
Armazenará os comandos FFMPEG com os dados de acesso das cameras

### 3.1.4. "automations.yaml"
Armazenará os códigos das automações criadas no Home Assistant

### 3.1.5. "scripts.yaml" e "fullscreen.html" (Extra para quem possui televisores LG)
Criaremos um script para exibir o vídeo na TV com alerta para o intruso



## 3.2. Estrutura de pastas
Para que nossos vídeos possam ser acessados fora do Home Assistant precisaremos criar uma estrutura de pastas dentro da pasta www

**"../config/www/records/alarm"**



# 4. Código
## 4.1 "configuration.yaml"

**Criar o arquivo "shell_commands.yaml" na pasta "config" do Home Assistant**

**Realizar o include do "shell_commands.yaml" no "configuration.yaml"**

```yaml
shell_command: !include shell_commands.yaml
automation: !include automations.yaml
script: !include scripts.yaml
```

## 4.2 "shell_commands.yaml"

**Criar as variáveis abaixo que serão usadas na automação para invocar os comandos de dentro do arquivo "secrets.yaml"**

```yaml
snapshotv_10_1: !secret snapv_10_1
snapshotv_10_2: !secret snapv_10_2
snapshotv_10_3: !secret snapv_10_3
snapshotv_10_4: !secret snapv_10_4
snapshotv_10_5: !secret snapv_10_5
snapshotv_30: !secret snapv_30
```

## 4.3 "secrets.yaml"

**Crie as variáveis abaixo lembrando de substituir os parâmetros USUARIO, SENHA e IP_CAMERA**

**Recomendo testar um desses comandos no bash para garantir que o arquivo MP4 esta sendo gerado na pasta destino**

```yaml
snapv_10_1: ffmpeg -rtsp_transport tcp -r 25 -i "rtsp://<USUARIO>:<SENHA>@<IP_CAMERA>:554/channel=1_stream=1&onvif=0.sdp?real_st" -an -t 10 -c copy -map 0 -y /config/www/records/alarm/10_1.mp4
snapv_10_2: ffmpeg -rtsp_transport tcp -r 25 -i "rtsp://<USUARIO>:<SENHA>@<IP_CAMERA>:554/channel=1_stream=1&onvif=0.sdp?real_st" -an -t 10 -c copy -map 0 -y /config/www/records/alarm/10_2.mp4
snapv_10_3: ffmpeg -rtsp_transport tcp -r 25 -i "rtsp://<USUARIO>:<SENHA>@<IP_CAMERA>:554/channel=1_stream=1&onvif=0.sdp?real_st" -an -t 10 -c copy -map 0 -y /config/www/records/alarm/10_3.mp4
snapv_10_4: ffmpeg -rtsp_transport tcp -r 25 -i "rtsp://<USUARIO>:<SENHA>@<IP_CAMERA>:554/channel=1_stream=1&onvif=0.sdp?real_st" -an -t 10 -c copy -map 0 -y /config/www/records/alarm/10_4.mp4
snapv_10_5: ffmpeg -rtsp_transport tcp -r 25 -i "rtsp://<USUARIO>:<SENHA>@<IP_CAMERA>:554/channel=1_stream=1&onvif=0.sdp?real_st" -an -t 10 -c copy -map 0 -y /config/www/records/alarm/10_5.mp4
snapv_30: ffmpeg -rtsp_transport tcp -r 25 -i "rtsp://<USUARIO>:<SENHA>@<IP_CAMERA>:554/channel=1_stream=1&onvif=0.sdp?real_st" -an -t 30 -c copy -map 0 -y /config/www/records/alarm/30.mp4

```

**Verifique se os seus comandos estão aparecendo no Developer Tools e estão gerando os arquivos quando executados**

<img width="674" alt="image" src="https://github.com/user-attachments/assets/2e8e41e2-6f89-4435-b89d-677ac6e7834d" />


## 4.4 "automations.yaml"

**Não faremos alterações diretamente no arquivo, pois é importante que o próprio Home Assistant crie um id único para a automação. Dessa forma, via interface gráfica crie uma nova automação e edite o seu yaml**

<img width="1461" alt="image" src="https://github.com/user-attachments/assets/06805c54-2372-4379-ac51-00b57b4c0ba6" />

**Cole o código abaixo lembrando de alterar os TARGETS do seus bots do Telegram**

```yaml
alias: "[Alarm][Notify] Send current video"
description: Grava vídeos curtos e longos em caso de alarme
triggers:
  - event_type: alarm_video_telegram_callback
    trigger: event
actions:
  - parallel:
      - data:
          target:
            - <ID_DO_TARGET>
          title: Intruso detectado
          message: >
            Gravação de vídeo em progresso: {{ now().strftime('%Y-%m-%d
            %H:%M:%S') }}
        action: telegram_bot.send_message
      - action: shell_command.snapshotv_30
        data: {}
      - sequence:
          - action: shell_command.snapshotv_10_1
            data: {}
          - delay:
              seconds: 10
          - data:
              target:
                - <ID_DO_TARGET>
              disable_notification: true
              caption: >-
                Alerta de intruso (1) – {{ now().strftime('%Y-%m-%d %H:%M:%S')
                }}
              timeout: 180
              file: /config/www/records/alarm/10_1.mp4
            action: telegram_bot.send_video
          - action: shell_command.snapshotv_10_2
            data: {}
          - delay:
              seconds: 10
          - data:
              target:
                - <ID_DO_TARGET>
              disable_notification: true
              caption: >-
                Alerta de intruso (2) – {{ now().strftime('%Y-%m-%d %H:%M:%S')
                }}
              timeout: 180
              file: /config/www/records/alarm/10_2.mp4
            action: telegram_bot.send_video
          - action: shell_command.snapshotv_10_3
            data: {}
          - delay:
              seconds: 10
          - data:
              target:
                - <ID_DO_TARGET>
              disable_notification: true
              caption: >-
                Alerta de intruso (3) – {{ now().strftime('%Y-%m-%d %H:%M:%S')
                }}
              timeout: 180
              file: /config/www/records/alarm/10_3.mp4
            action: telegram_bot.send_video
          - action: shell_command.snapshotv_10_4
            data: {}
          - delay:
              seconds: 10
          - data:
              target:
                - <ID_DO_TARGET>
              disable_notification: true
              caption: >-
                Alerta de intruso (4) – {{ now().strftime('%Y-%m-%d %H:%M:%S')
                }}
              timeout: 180
              file: /config/www/records/alarm/10_4.mp4
            action: telegram_bot.send_video
          - action: shell_command.snapshotv_10_5
            data: {}
          - delay:
              seconds: 10
          - data:
              target:
                - <ID_DO_TARGET>
              disable_notification: true
              caption: >-
                Alerta de intruso (5) – {{ now().strftime('%Y-%m-%d %H:%M:%S')
                }}
              timeout: 180
              file: /config/www/records/alarm/10_5.mp4
            action: telegram_bot.send_video
  - delay:
      seconds: 5
  - data:
      target:
        - <ID_DO_TARGET>
      disable_notification: true
      caption: Vídeo completo de intrusão – {{ now().strftime('%Y-%m-%d %H:%M:%S') }}
      timeout: 180
      file: /config/www/records/alarm/30.mp4
    action: telegram_bot.send_video
mode: queued

```

## 4.5 "scripts.yaml" (Extra para quem possui televisores LG)

**Não faremos alterações diretamente no arquivo, pois é importante que o próprio Home Assistant crie um id único para o script. Dessa forma, via interface gráfica crie um novo script e edite o seu yaml**

<img width="1458" alt="image" src="https://github.com/user-attachments/assets/a227a26f-fce6-4870-ac3a-534fe5376402" />

**Cole o código abaixo lembrando de alterar o IP_HAOS**

```yaml
alias: "[TV] Abrir vídeo de alarme na sala"
mode: single
sequence:
  - action: switch.turn_on
    data: {}
    target:
      entity_id: switch.wol_tv_sala
  - delay:
      seconds: 10
  - action: media_player.select_source
    target:
      entity_id: media_player.lg_tv_sala
    data:
      source: Navegador Web
  - delay:
      seconds: 3
  - data:
      entity_id: media_player.lg_tv_sala
      command: system.launcher/open
      payload:
        target: http://<IP_HAOS>:8123/local/records/alarm/fullscreen.html
    action: webostv.command
description: ""
```

**Importante criar um switch para facilitar a interação de ON/OFF com a sua TV LG**

```yaml
- platform: wake_on_lan
  name: WOL_TV_SALA
  mac: <MACADDRESS_TV>
  host: <IP_TV>
  turn_off:
    action: media_player.turn_off
    target:
      entity_id: media_player.lg_tv_sala
    data: {}
```

**Importante voltar na automação criada para envio dos vídeos e invocar ao final o script para integração com a TV**

```yaml
  - action: script.tv_abrir_video_de_alarme_na_sala
    metadata: {}
    data: {}
```


## 4.6 "fullscreen.html" (Extra para quem possui televisores LG)

**Crie o arquivo "fullscreen.html" na pasta "../config/www/records/alarm"**

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Alarme - Vídeos</title>
    <meta charset="UTF-8" />
    <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      height: 100vh;
      background: black;
      display: flex;
      flex-direction: column;
      font-family: sans-serif;
    }

    .main-video {
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      background: black;
      overflow: hidden;
    }

    .main-video video {
      width: 95%;
      height: 95%;
      object-fit: contain;
    }

    .overlay-text {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background: rgba(0, 0, 0, 0.6);
      color: white;
      font-size: 3vw;
      font-weight: bold;
      padding: 1rem 2rem;
      border-radius: 8px;
      z-index: 2;
      text-align: center;
      pointer-events: none;
    }
    </style>
  </head>
  <body>
    <div class="main-video">
      <video id="mainVideo" src="/local/records/alarm/30.mp4" autoplay muted loop></video>
      <div class="overlay-text">Você está sendo gravado</div>
    </div>

    <script>
      const videos = [
        document.getElementById('mainVideo')
      ];

      function tryPlay(video) {
        const promise = video.play();
        if (promise !== undefined) {
          promise.catch(() => {
            setTimeout(() => tryPlay(video), 1000);
          });
        }
      }

      document.addEventListener('DOMContentLoaded', () => {
        videos.forEach(tryPlay);
      });
    </script>
  </body>
</html>
```
<img width="676" alt="image" src="https://github.com/user-attachments/assets/e7911a19-ee91-4e6a-a482-8616da467454" />

# 5. Resultado

**Sempre que o evento "alarm_video_telegram_callback" for invocado o HA irá gravar um vídeo de 30 segundos e pequenos vídeos de 10 segundos e envia-los para o Telegram, bem como exibirá o video de 30 segundos na TV**

**Recomendo que esse evento seja disparado antes de qualquer notificação sonora como no exemplo abaixo**

```yaml
actions:
  - event: alarm_video_telegram_callback
    event_data: {}
  - data:
      volume_level: 0.4
    target:
      entity_id:
        - media_player.echo_X
        - media_player.echo_Y
        - media_player.echo_Z
    action: media_player.volume_set
  - if:
      - condition: state
        entity_id: alarm_control_panel.home_alarm
        state: armed_away
    then:
      - repeat:
          sequence:
            - parallel:
                - action: script.disparar_a_sirene
                  metadata: {}
                  data:
                    duracao: 3
                - data:
                    media_content_id: amzn_sfx_scifi_alarm_04
                    media_content_type: sound
                  target:
                    entity_id:
                      - media_player.echo_X
                      - media_player.echo_Y
                      - media_player.echo_Z
                  action: media_player.play_media
                  enabled: true
            - delay:
                hours: 0
                minutes: 0
                seconds: 10
                milliseconds: 0
              enabled: true
          while:
            - condition: not
              conditions:
                - condition: state
                  entity_id: alarm_control_panel.home_alarm
                  state: disarmed
    else:
      - repeat:
          sequence:
            - data:
                media_content_id: amzn_sfx_scifi_alarm_04
                media_content_type: sound
              target:
                entity_id:
                  - media_player.echo_X
                  - media_player.echo_Y
                  - media_player.echo_Z
              action: media_player.play_media
            - delay:
                hours: 0
                minutes: 0
                seconds: 10
                milliseconds: 0
              enabled: true
          while:
            - condition: not
              conditions:
                - condition: state
                  entity_id: alarm_control_panel.home_alarm
                  state: disarmed
```


