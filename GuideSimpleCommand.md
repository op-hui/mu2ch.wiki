В evennia можно создавать свои команды. 
Это довольно просто, следует унаследоваться от класса Command

Рассмотрим пример на основе команды "телебонькать"
Сначала определимся, что эту команду можно использовать на предмет, а так же без предмета.
Так же, алиасом этой команды будет "телебонить"

Опишем класс

```python
# Создаем собственный класс CmdFap унаследованный от Command

class CmdFap(Command):
        # название команды
        key = "телебонькать"
        # так же команду можно вызывать через alias, алиасом может быть несколько
        aliases = ["телебонить"] 
        locks = "cmd:all()"
        help_category = "General"

        def parse(self):
            "Very trivial parser" 
            self.target = self.args.strip() 

        def func(self):
            caller = self.caller
            # Определяем как была использована команда 
            if not self.target or self.target == "here":
                # использована без аргумента объекта, телебонькам себе!

                # создаем строку, которую увидят все игроки локации
                string = "%s телебонькает." % caller.name
                # отслыаем в локацию оповещение, что ты телебонькаешь
                caller.location.msg_contents(string, exclude=caller)
                caller.msg("Ты телебонькаешь")
            else:
                # Если команда вызвана телебонькать <объекту>
                target = caller.search(self.target)
            
                # Проверяем, если объекта на кого ты телебонькаешь нету - то ничего не делаем
                if not target:  
                    # caller.search handles error messages
                    return
                # Объект есть, создаем сообщение, и отправляем его объекту на кого ты телебонькаешь
                string = "%s телебонькает на тебя!" % caller.name
                target.msg(string)
                # Сообщение тому, кто телебонькает
                string = "Ты телебонькаешь на %s." % target.name
                caller.msg(string)
                # Сообщение в локацию, что бы все увидели кто на кого телебонькает
                string = "%s фапает на %s." % (caller.name, target.name)           
                caller.location.msg_contents(string, exclude=[caller,target])
```