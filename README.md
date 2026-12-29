# KUKA KR6 con ROS y YOLO (Python)

Paquetes ROS (`pkg1/` a `pkg3/`) para mover un KUKA KR6 a partir de detecciones YOLO: cinemática directa (`fk_kr6.py`), movimiento del modelo (`model_move*.py`, `move_obj.py`) y puente con YOLO (`yolo_bridge.py`).

## Abrir

ROS (catkin) con Python 3; copiar los paquetes en `src/` de un workspace y compilar con `catkin_make`.
