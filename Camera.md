## Атрибуты
Пример кода для понимания атрибутов класса: 

    def __init__(self, pos, zoom, resolution, window):
        self.pos = pos
        self.zoom = zoom
        self.var1 = 0.5
        self.resolution = resolution
        self.speedMag = 2
        self.window = window

## Методы

* on() - Пассивные действия.
* go(pos) - Следование камеры.
* begin() - Начало отрисовки всего в камере.
* end() - Конец отрисовки всего в камере.
* center(pos, dt) - Центрирование камеры на точке.

