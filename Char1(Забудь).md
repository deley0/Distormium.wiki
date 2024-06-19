Char1 - Базовый персонаж в команде.

## Атрибуты
Пример кода для понимания атрибутов класса: 

    def __init__(self, pos, size, textures ={"default": None}):
        super().__init__(pos, size, textures ={"default": pyglet.image.load(f"res/pl.png")})
        self.target = pos.copy()

## Методы

* movement(dt) - Перемещение.
* draw(cam) - Отрисовка.
* phys(dt) - Физика.
* colis(map, dt) - Коллизия.
* up(dt) - перемещение вверх.
* down(dt) - перемещение вниз.
* right(dt) - перемещение вправо.
* left(dt) - перемещение влево.
* control(symbol) - Управление.
* ai(t, map, cel) - ИИ.
