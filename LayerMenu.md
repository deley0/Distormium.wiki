## Атрибуты
Пример кода для понимания атрибутов класса: 

    def __init__(self,cam, tileSet):
        self.cam = cam
        self.batch = pyglet.graphics.Batch()
        self.sprites = []
        self.tileSet = tileSet
        self.selectTile = 0
        self.selectProc = 255

## Методы

* draw(tiles, layer) - Отрисовка, аргументы это тайлы и выбранный слой.