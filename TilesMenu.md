## Атрибуты
Пример кода для понимания атрибутов класса: 

    def __init__(self, cam, tileSet, pathToMap):
        self.cam = cam
        self.batch = pyglet.graphics.Batch()
        self.sprites = []
        self.tileSet = tileSet
        self.selectTile = 0
        self.selectProc = 255
        self.pathToMap = pathToMap
        self.spCurs = pyglet.sprite.Sprite(tileSet[self.selectTile].texture,0, 0, batch=self.batch)

        self.sizeUpdate()

## Методы

* draw() - Отрисовка.
* control(x, y) - Выбор тайла.
* sizeUpdate() - Обновление размера, под разрешение экрана.
* keyboard(symbol) - Отслеживание клавиш клавиатуры.

## Пример

![image](https://github.com/deley0/Distormium/assets/88777312/85409367-6ea5-4b4a-abf3-fb0ebdff5470)