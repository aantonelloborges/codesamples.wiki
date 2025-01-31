```yaml
#https://docs.frigate.video/configuration/

mqtt:
  host: <MQTT IP>
  port: 1883
  topic_prefix: frigate
  client_id: frigate
  user: <HOME ASSISTANT MQTT USER>
  password: <HOME ASSISTANT MQTT PASSWORD>
  stats_interval: 60

birdseye:
  enabled: false
  mode: continuous

#Global Object Settings
objects:
  track:
    - person
  filters:
    person:
      min_area: 5000
      max_area: 100000

cameras:
  frigate_sala:
    ffmpeg:
      inputs:
        - path: rtsp://<USER>:<PASSWORD>@<IP DA CAMERA>:554/channel=1_stream=1&onvif=0.sdp?real_st #A url pode variar conforme sua camera
          roles:
            - detect
            - record
            - rtmp
      input_args: -rtsp_transport tcp
      output_args:
        record: -f segment -segment_time 10 -segment_format mp4 -reset_timestamps 1 -strftime 1 -c:v copy -c:a aac
    onvif:
      host: <IP DA CAMERA>
      port: 8899 #80  # Porta padrão ONVIF
      user: <USER>
      password: <PASSWORD>
    detect:
      width: 1280
      height: 720
      fps: 5
    objects:
      track:
        - person
        - cat
      filters:
        person:
          threshold: 0.85
          min_area: 5000
          max_area: 100000
    snapshots:
      enabled: true
      timestamp: true
      bounding_box: false
      retain:
        default: 1 
    record:
      enabled: false
      expire_interval: 60
      retain:
        days: 1
        mode: all
      events:
        pre_capture: 3
        post_capture: 3
        retain:
          default: 4
          mode: active_objects
          objects:
            person: 4
            cat: 4
    # motion:
    #   mask:
    #     - 19,22,33,44,55,66,77
    # live:
    #   stream_name: rtsp_cam_1

    live:
      stream_name: camera.sala

  # ptz:
  #   ffmpeg:
  #     inputs:
  #       - path: rtsp://...
  #         roles:
  #           - detect
  #     output_args:
  #       record: -f segment -segment_time 10 -segment_format mp4 -reset_timestamps 1 -strftime 1 -c:v copy -c:a copy

  #   onvif:
  #     # Required: host of the camera being connected to.
  #     host: ...
  #     # Optional: ONVIF port for device (default: shown below).
  #     port: 8899
  #     # Optional: username for login.
  #     # NOTE: Some devices require admin to access ONVIF.
  #     user:
  #     # Optional: password for login.
  #     password: 
  #     # Optional: PTZ camera object autotracking. Keeps a moving object in
  #     # the center of the frame by automatically moving the PTZ camera.
  #     autotracking:
  #       # Optional: enable/disable object autotracking. (default: shown below)
  #       enabled: False
  #       # Optional: calibrate the camera on startup (default: shown below)
  #       # A calibration will move the PTZ in increments and measure the time it takes to move.
  #       # The results are used to help estimate the position of tracked objects after a camera move.
  #       # Frigate will update your config file automatically after a calibration with
  #       # a "movement_weights" entry for the camera. You should then set calibrate_on_startup to False.
  #       calibrate_on_startup: False
  #       # Optional: the mode to use for zooming in/out on objects during autotracking. (default: shown below)
  #       # Available options are: disabled, absolute, and relative
  #       #   disabled - don't zoom in/out on autotracked objects, use pan/tilt only
  #       #   absolute - use absolute zooming (supported by most PTZ capable cameras)
  #       #   relative - use relative zooming (not supported on all PTZs, but makes concurrent pan/tilt/zoom movements)
  #       zooming: disabled
  #       # Optional: A value to change the behavior of zooming on autotracked objects. (default: shown below)
  #       # A lower value will keep more of the scene in view around a tracked object.
  #       # A higher value will zoom in more on a tracked object, but Frigate may lose tracking more quickly.
  #       # The value should be between 0.1 and 0.75
  #       zoom_factor: 0.3
  #       # Optional: list of objects to track from labelmap.txt (default: shown below)
  #       track:
  #         - person
  #       # Required: Begin automatically tracking an object when it enters any of the listed zones.
  #       required_zones:
  #         - zone_name
  #       # Required: Name of ONVIF preset in camera's firmware to return to when tracking is over. (default: shown below)
  #       return_preset: home
  #       # Optional: Seconds to delay before returning to preset. (default: shown below)
  #       timeout: 10
  #       # Optional: Values generated automatically by a camera calibration. Do not modify these manually. (default: shown below)
  #       movement_weights: [1,2,3,4,5]

  #   live:
  #     stream_name: camera.sala
version: 0.14
```