## Атрибуты
Пример кода для понимания атрибутов класса: 

    def __init__(self, name):
        self.pos = [0, 0]

        self.load(name)

        self.sizeTile = [100, 100]
        self.tick = 0

        self.batchNums = 100
        self.batchForTiles = []
        for i in range(self.batchNums):
            self.batchForTiles.append(pyglet.graphics.Batch())
        self.spriteTiles = {}

## Методы

* load(name) - Загрузка карты.
* create(name) - Создание карты на основе другой.
* create2(name, sizeX, sizeY) - Создание карты.
* findTile(x, y) - Возращает True если tile найден.
* fill(tile) - Закрашивает карту тайлом.
* betwen(self, vec1, vec2, pos) - True если pos входит в диапазон.
* draw(cam, zoom) - Отрисовка карты.

## Пример

![image](https://github.com/deley0/Distormium/assets/88777312/5593cd53-deca-4531-bdb3-5ff2a6fa6b5c)
