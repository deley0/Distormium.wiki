# DialogWin (Диалоговое окно)

Пример кода для понимания атрибутов класса:  

    def __init__(self, cam):
        self.textProcess = 0
        self.text = "Пример текста"
        self.fontSize = 36

        self.cam = cam

        self.pad = 50
        self.padMini = 10
        self.posX = self.pad
        self.sizeX = cam.resolution[0] - self.pad * 2
        self.sizeY = cam.resolution[1] / 4

        self.label = pyglet.text.Label("",
                                  font_name='Times New Roman',
                                  font_size=self.fontSize,
                                  x=self.posX + self.padMini, y=self.sizeY - self.fontSize - self.padMini,
                                  multiline=True, width=self.sizeX - self.padMini)

## Методы класса:

* sizeUpdate() - Обновления размера окна, под разрешение экрана.
* draw() - Рисование окна на экране.  
  


![image](https://github.com/deley0/Distormium/assets/88777312/1329b6ae-ee1c-495c-8cea-e2f12bb0e530)
