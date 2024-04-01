## Атрибуты
Пример кода для понимания атрибутов класса: 

    def __init__(self, cam, tileSet):
        self.cam = cam
        self.batch = pyglet.graphics.Batch()
        self.sprites = []
        self.tileSet = tileSet
        self.selectTile = 0
        self.selectProc = 255

## Методы

* draw(tiles, layer) - Отрисовка, аргументы это тайлы и выбранный слой.

## Пример

![image](https://github.com/deley0/Distormium/assets/88777312/8b2fb264-3f74-439d-9d67-561257e70e68)
