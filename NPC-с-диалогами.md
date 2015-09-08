###Для начала для самых маленьких

В этом гайде я покажу как запилить говорящую NPC, твою мамку, даже небо, даже аллаха.

И так. В движке муДАча находим файл evennia_server\mu2ch\typeclasses\npc.py - здесь мы пилим всех наших неписей.

Все нужные модули уже подключены но всякий случай тебе понадобиться:

    from evennia.contrib import menusystem

Далее создаем нашему NPC свой класс и метод срабатывающий при создании NPC:
```python
    class T_Abu(DefaultObject):
    """
    This implements a simple Object using the talk command and using the
    conversation defined above. .
    """	

    def at_object_creation(self):
        "This is called when object is first created."
        # store the conversation.
```
Этот класс мы будем в дальнейшем присваивать создаваемым нами объектам.

Далее строим сам диалог:
```python
    class T_Abu(DefaultObject):
    """
    This implements a simple Object using the talk command and using the
    conversation defined above. .
    """	

    def at_object_creation(self):
        "This is called when object is first created."
        # store the conversation.

	CONV = {"START": {"text": "Привет анон. Я %s. Добро пожаловать на Мудач. Снова." % self.key,
                  "links": ["i1", "i2"],
                  "linktexts": ["Ты кто?",
                                "Что делать?"],
                  "keywords": None,
                  "callback": None},
        "i1": {"text": "Я абу. Я шатаю Макабу.",
                  "links": ["START", "END"],
                  "linktexts":["Хочу еще кое что спросить.",
                               "Ясно. Пока"],
                 "keywords": None,
                 "callback": None},
        "i2": {"text": "Шатать Макабу Конечно!",
                 "links": ["START", "END"],
                 "linktexts": ["Хочу спросить?",
                               "Ясно. Пока"],
                 "keywords": None,
                 "callback": None},
```        

Поясняю за структуру. Диалог состоит из веток. В каждой ветке есть текст от npc, привязка к другим веткам и список вариантов ответа. Вариант привязывается к ветке по средствам двух массивов - Links и LinksTexts. Номер ветки в массиве Links будет соответствовать варианту ответа из массива LinksTexts. При выборе например первого варианта будет запущена ветка по первой ссылке. Надеюсь вы поняли. И так расписываем все ветки.

    "START" - имя ветки. Обязательная ветка. Первая ветка, которая будет показана при начале разговора. Далее идет массив ее параметров.
    "text" - Текст ветки. Ну типа что npc тебе говорит
    "links" - Массив ссылок на ветки, соответственно порядку а массиве linktexts. Здесь указываешь имена веток.
    "linktexts" - Варианты твоих ответов, соответственно порядку в массиве links
    "keywords": - ключевые слова (это тебе не нужно)
    "callback": - калбек (это тебе не нужно)
    "END" - заканчивает диалог

Когда наш диалог расписан. Задаем нашему npc этот диалог и описание.

```python
     self.db.conversation = CONV
     self.db.desc = "Это Абу. Он шатает Макабу."
```

Теперь в заходим в игру и тестим.

     @create/drop Абу:npc.T_Abu

Что бы поговорить с ним нужно использовать команду
 
     talk Абу
     или ск Абу (ск на русском)