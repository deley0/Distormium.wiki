## Атрибуты
Пример кода для понимания атрибутов класса: 

    def __init__(self, pos, size, textures ={"default": None}):
        super().__init__(pos, size, textures ={"default": pyglet.image.load(f"res/player/playerS1.png")})
        self.speed = 1000#1000
        self.maxHp = 100
        #self.hud = PlayerHud(self.batc)
        self.cam = [0,0]
        self.pVelocity = [self.velocity[0], self.velocity[1]]
        self.keys = {'w':False,'s':False, 'd':False, 'a':False}
        self.t = 0
        self.tp = 0
        self.animW = [pyglet.image.load('res/player/playerW1.png'), pyglet.image.load('res/player/playerW2.png'), pyglet.image.load('res/player/playerW3.png')]
        self.animA = [pyglet.image.load('res/player/playerA1.png'), pyglet.image.load('res/player/playerA2.png'), pyglet.image.load('res/player/playerA3.png')]
        self.animS = [pyglet.image.load('res/player/playerS1.png'), pyglet.image.load('res/player/playerS2.png'), pyglet.image.load('res/player/playerS3.png')]
        self.animD = [pyglet.image.load('res/player/playerD1.png'), pyglet.image.load('res/player/playerD2.png'), pyglet.image.load('res/player/playerD3.png')]


        self.upProgress = 0

## Методы

* movement(dt) - Перемещение.
* draw(cam) - Отрисовка.
* phys(dt) - Физика.
* colis(map, dt) - Коллизия.
* up(dt) - перемещение вверх.
* down(dt) - перемещение вниз.
* right(dt) - перемещение вправо.
* left(dt) - перемещение влево.
* controlPress(symbol) - Нажатие клавиш.
* controlRel(symbol) - Отжатие клавиш.

## Пример

![image](https://github.com/deley0/Distormium/assets/88777312/958bcf63-97f1-43b2-a97f-9570150a4d85)
