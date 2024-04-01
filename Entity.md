Entity - класс представляющий собой простой живой объект.

## Атрибуты
Пример кода для понимания атрибутов класса: 

    def __init__(self, pos, size, textures ={"default": None}):
        global void
        if textures["default"] == None:
            textures["default"] = void

        self.colisSize = 50
        self.pos = pos
        self.size = size
        self.velocity = [0,0]
        self.hp = 100
        self.textures = textures
        self.batc = pyglet.graphics.Batch()

        self.friction = 1.05
        self.isDead = False

        self.spr = pyglet.sprite.Sprite(self.textures["default"], 0, 0, batch = self.batc)
        self.spr.scale_x = self.size[0]
        self.spr.scale_y = self.size[1]
        self.damageProgress = 0

## Методы

* draw() - Отрисовка.
* phys(dt) - Физика.
* colis(map, dt) - Коллизия.
