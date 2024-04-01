PlayerHud - показывает hp всех персонажей в команде и окно поражения.

## Атрибуты
Пример кода для понимания атрибутов класса: 

    def __init__(self, cam, numPl, hps, window):
        self.batch = pyglet.graphics.Batch()
        self.cam = cam
        self.div = 1/numPl
        self.sp = []
        self.numPl = numPl
        self.hps = hps
        self.window = window
        self.texGameOver = pyglet.image.load(f"res/gui/gameOvers/winGameOver1.png")
        self.texBut = pyglet.image.load(f"res/gui/butReborn.png")
        self.batch = pyglet.graphics.Batch()
        self.spGameOver = pyglet.sprite.Sprite(self.texGameOver, 0, 0)
        self.pushbutton = pyglet.gui.PushButton(0, 0, pressed=self.texBut, depressed=self.texBut, batch=self.batch)
        self.pIsGameOver = False

## Методы

* update(players) - Обновление hp для hp бара, аргумент players, это персонажи, нужны чтобы взять у них значения hp.
* draw(isGameOver, restart) - Отрисовка hud.

## Пример

![image](https://github.com/deley0/Distormium/assets/88777312/acef313d-0c69-45d7-9989-39c2e9f437d3)
