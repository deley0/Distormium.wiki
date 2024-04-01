PlayerController - контролирует всех персонажей.
## Атрибуты
Пример кода для понимания атрибутов класса: 

    def __init__(self, players, cam, window):
        self.selectPlayer = 0
        self.players = players
        self.playerHud = PlayerHud(cam, len(players), self.getHps(), window)

## Методы

* getHps(self) - Получить hp игроков.
* controlPress(symbol) - Нажатия клавиш.
* controlRel(symbol) - Отжатия клавиш.
* ai(t, map) - ИИ для невыбранных персонажей.
* colis(map, dt) - Коллизия.
* getSelectPlayer() - Получить выбранного персонажа.
* draw(cam) - Отрисовка.
* movement(dt) - Перемещение.
* phys(dt) - Физика.
* restart() - Рестарт при game over.
* drawGui(drHp) - Отрисовка интерфейса.
