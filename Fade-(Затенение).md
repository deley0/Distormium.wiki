## Атрибуты
Пример кода для понимания атрибутов класса: 

    def __init__(self, start):
        self.batch = pyglet.graphics.Batch()
        texture = pyglet.image.load("res/gui/fade.png")
        self.sp = pyglet.sprite.Sprite(texture, 0, 0, batch=self.batch)
        self.progress = start
        self.func = "normal"
        self.speed = 50
        self.target = 0

## Методы

* on(dt) - Обновление процесса затенения.
* set(target, speed) - Установка цели для затенения, цель число в диапазоне 0-255, скорость изменение в секунду.
* draw(cam) - Рисование затенения.

## Пример
fade.set(200, 100)  
![image](https://github.com/deley0/Distormium/assets/88777312/37a82c7e-6f59-4911-b738-019026dcb055)
