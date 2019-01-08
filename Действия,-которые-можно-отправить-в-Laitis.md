#### Действия из перечисления <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/ActionType.cs">`ActionType`</a>:

№ | Название | Описание | Параметры
-- | -------- | -------- | ---------
`0`  | OpenFile | Открыть файл или программу | `string` Путь к файлу<br/> `string` Параметры запуска
`1`  | CloseApp | Завершить процесс | `string` Имя процесса<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/CloseAppBehaviour.cs">`CloseAppBehaviour`</a> Тип закрытия процесса
`2`  | Hotkeys | Нажать сочетание клавиш | `string` Сочетания клавиш (<a href="https://msdn.microsoft.com/ru-ru/library/system.windows.forms.keys(v=vs.110).aspx">подробнее</a>)<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/ButtonAction.cs">`ButtonAction`</a> Тип нажатия
`3`  | MouseMove | Переместить курсор | `int` X<br/> `int` Y<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/MouseMoveType.cs">`MouseMoveType`</a> Тип передвижения
`4`  | Say | Произнести/Сказать | `string` Строка, которую надо произнести
`5`  | Type | Напечатать | `string` Строка, которую надо ввести
`6`  | PlayAudio | Проиграть аудио/звук | `string` Путь к аудио файлу
`7`  | OpenURL | Открыть ссылку | `string` Ссылка
`8`  | WebPageScript | Запустить JS скрипт | `string` JS script
`9`  | Pause | Подождать между действиями, мс | `int` Кол-во миллисекунд
`10` | IfProcessSelected | Условие, Если активен процесс | `string` Имя процесса
`11` | IfProcessExists | Условие, Если запущен процесс | `string` Имя процесса
`12` | IfWebsiteSelected | Условие, Если открыт веб-сайт | `string` Часть ссылки
`13` | MouseButton | Нажать кнопку мыши | <a href="https://msdn.microsoft.com/ru-ru/library/system.windows.input.mousebutton(v=vs.110).aspx">`System.Windows.Input.MouseButton`</a> Кнопка мыши<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/ButtonAction.cs">`ButtonAction`</a> Тип нажатия кнопки
`14` | HttpWebRequest | Отправить HTTP запрос | <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/HttpWebRequestMethod.cs">`HttpWebRequestMethod`</a> Тип HTTP запроса<br/> `string` Ссылка
`15` | SetVariableValue | Задать значение пользовательской переменной | `string` Имя переменной<br/> `string` Значение<br/><a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/ArithmeticOperation.cs">`ArithmeticOperation`</a> Арифметическая операция (может быть пустой)<br/> `string` операнд (пустой, если операция пуста)
`16` | IfVariableValue | Условие, Если значение переменной равно | `string` Имя переменной<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/VariableOperator.cs">`VariableOperator`</a> Тип сравнения<br/> `string` Значение
`17` | IfWebsiteNavValue | Условие, Если навигация на веб-сайта сфокусирована на элементе с селектором | `string` CSS селектор
`18` | ShowWindow | Показать/Спрятать/Свернуть/Развернуть главное окно процесса | `string` Имя процесса<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/ShowWindowCommandType.cs">`ShowWindowCommandType`</a> Тип состояния окна
`19` | WebPageFocus | Переместить фокус на элемент на веб-странице | `string` CSS селектор
`20` | WebPageClick | Кликнуть на элемент на веб-странице | `string` CSS селектор
`21` | WebPageRead | Прочитать текстовое значение элемента на веб-странице | `string` CSS селектор
`22` | WebPageNavigate | Навигация по элементам на странице или выбор элемента на странице | `string` CSS селектор<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/WebPageNavigateAction.cs">`WebPageNavigateAction`</a> Тип навигации<br/> `int` Номер элемента
`23` | WebPageNavClick | Кликнуть на выбранный навигацией элемент на странице | `string` CSS селектор внутреннего элемента, относительно элемента, на котором навигация
`24` | WebPagePopupOpen | Открыть маленькое окошко в углу экрана с урезанным контентом веб-сайта | `string` Ссылка<br/> `string` CSS селектор
`25` | MouseMoveOn | Найти элемент в активном окне приложения или панели задач и навести на него курсор мыши | `string` Имя элемента<br/> `string` Название действия
`26` | Else | Часть условного оператора, Иначе | -
`27` | EndBlock | Конец блока если и других блоков | -
`28` | Comment | Комментарий. Ничего не делает. | `string` Комментарий
`29` | MouseScroll | Прокрутить колесо мыши | <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/MouseScrollType.cs">`MouseScrollType`</a> Тип прокрутки <br/> `int` значение
`30` | TogglePackActivity | Вкл/Выкл коллекцию | `string` Имя коллекции<br/><a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/StateSwitchingAction.cs">`StateSwitchingAction`</a> Вкл/Выкл/Переключить
`31` | RandomActionBlock | Начало блока случайной команды | -
`32` | Loop | Цикл | `int` Количество выполнений
`33` | JetAim | Прицелить курсор | `string` цифры по умолчанию(может быть пустым)
`34` | BatchScript | Выполнить .bat скрипт | `string` скрипт
`35` | VariableReplace | Замена в значении переменной | `string` что заменить<br/>`string` на что
`36` | WaitNextCommand | Подождать следующую команду пользователя | `string` Название переменной, в которую надо записать фразу, сказанную пользователем
`37` | ScheduleEvent | Запланировать событие | <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/NotificationType.cs">`NotificationType`</a> Тип<br/>`string` Текст<br/>`int` Длительность в секундах
`38` | Notify | Показать нотификацию | <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/ScheduleEventType.cs">`ScheduleEventType`</a> В/Через<br/>`string` Дата/Время
`39` | VoiceCommand | Вызвать команду по фразе, как будто ее сказал пользователь | `string` Фраза
`40` | GetUrlSelectorText | Получить строку по url и css селектору | `string` URL<br/>`string` CSS селектор<br/>`string` Имя переменной

* все типы параметров перечислений конвертируются в число, а потом в строку
* остальные типы параметров конвертируются в строку
* список действий будет расширятся в следующих обновлениях Laitis