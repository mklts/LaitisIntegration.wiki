#### Базовые понятия
* Расширения общаются с Laitis через Named Pipes (<a href="https://msdn.microsoft.com/ru-ru/library/windows/desktop/aa365590(v=vs.85).aspx">подробнее</a>). 
* Сообщения отправляются в формате контракта <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/ApiRequest.cs">`ApiRequest`</a>. 
* Сериализация выполняется в формате JSON.


&nbsp;


#### Расширения могут отправлять в Laitis запросы следующих типов из перечисления <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/ApiRequestType.cs">`ApiRequestType`</a>:

№  | Название | Описание
-- | -------- | --------
`0` | SendVoiceCommand | Отправить голосовую команду в Laitis, как будто ее сказал пользователь в микрофон. Может активировать любые команды или действия в лаитис.
`1` | SendActions | Отправить массив действий в Laitis на последовательное выполнение.

* список возможностей будет расширятся в следующих обновлениях


&nbsp;


#### Действия, которые можно отправить в Laitis и их параметры, из перечисления <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/ActionType.cs">`ActionType`</a>:

№  | Название | Описание | Параметры
-- | -------- | -------- | ---------
`0`  | OpenFile | Открыть файл или программу | `string` Путь к файлу<br/> `string` Параметры запуска
`1`  | CloseApp | Завершить процесс | `string` Имя процесса<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/CloseAppBehaviour.cs">`CloseAppBehaviour`</a> Тип закрытия процесса
`2`  | Hotkeys | Нажать сочетание клавиш | `string` Сочетания клавиш (<a href="https://msdn.microsoft.com/ru-ru/library/system.windows.forms.keys(v=vs.110).aspx">подробнее</a>)<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/ButtonAction.cs">`ButtonAction`</a> Тип нажатия
`3`  | MouseMove | Переместить курсор | `int` X<br/> `int` Y<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/MouseMoveKind.cs">`MouseMoveKind`</a> Тип передвижения
`4`  | Say | Произнести/Сказать | `string` Строка, которую надо произнести
`5`  | Type | Напечатать | `string` Строка, которую надо ввести
`6`  | PlayAudio | Проиграть аудио/звук | `string` путь к аудио файлу
`7`  | OpenURL | Открыть ссылку | `string` Ссылка
`8`  | WebPageScript | Запустить JS скрипт | `string` JS script
`9`  | Pause | Подождать между действиями, мс | `int` кол-во миллисекунд
`10` | IfProcessSelected | Условие, Если активен процесс | `string` Имя процесса
`11` | IfProcessExists | Условие, Если запущен процесс | `string` Имя процесса
`12` | IfWebsiteSelected | Условие, Если открыт веб-сайт | `string` Часть ссылки
`13` | MouseButton | Нажать кнопку мыши | <a href="https://msdn.microsoft.com/ru-ru/library/system.windows.input.mousebutton(v=vs.110).aspx">`System.Windows.Input.MouseButton`</a> Кнопка мыши<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/ButtonAction.cs">`ButtonAction`</a> Тип нажатия кнопки
`14` | HttpWebRequest | Отправить HTTP запрос | <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/HttpWebRequestMethod.cs">`HttpWebRequestMethod`</a> Тип HTTP запроса<br/> `string` Ссылка
`15` | SetUserVariable | Задать значение пользовательской переменной | `string` Имя переменной<br/> `string` значение
`16` | IfVariableValue | Условие, Если значение переменной равно | `string` Имя переменной<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/VariableOperator.cs">`VariableOperator`</a> Тип сравнения<br/> `string` значение
`17` | IfWebsiteNavValue | Условие, Если навигация на веб-сайта сфокусирована на элементе с селектором | `string` CSS селектор
`18` | ShowWindow | Показать/Спрятать/Свернуть/Развернуть главное окно процесса | `string` Имя процесса<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/ShowWindowCommandType.cs">`ShowWindowCommandType`</a> Тип состояния окна
`19` | WebPageFocus | Переместить фокус на элемент на веб-странице | `string` CSS селектор
`20` | WebPageClick | Кликнуть на элемент на веб-странице | `string` CSS селектор
`21` | WebPageRead | Прочитать текстовое значение элемента на веб-странице | `string` CSS селектор
`22` | WebPageNavigate | Навигация по элементам на странице или выбор элемента на странице | `string` CSS селектор<br/> <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/WebPageNavigateAction.cs">`WebPageNavigateAction`</a> Тип навигации<br/> `int` номер элементы
`23` | WebPageNavClick | Кликнуть на выбранный навигацией элемент на странице | `string` CSS селектор внутреннего элемента, относительно элемента, на котором навигация
`24` | WebPagePopupOpen | Открыть маленькое окошко в углу экрана с урезанным контентом веб-сайта | `string` Ссылка<br/> `string` CSS селектор
`25` | MouseMoveOn | Найти элемент в активном окне приложения или панели задач и навести на него курсор мыши | `string` Имя элемента<br/> `string` Название действия
`26` | Else | Часть условного оператора, Иначе | -
`27` | EndIf | Часть условного оператора, Конец Если | -

* все типы параметров перечислений конвертируются в число, а потом в строку
* остальные типы параметров конвертируются в строку
* список действий будет расширятся в следующих обновлениях


&nbsp;


#### Laitis поддерживает два типа расширений:

Внешние расширения | Внутренние расширения
------------------ | ---------------------
Могут быть написаны почти на любом языке программирования | Должны быть написаны на C# для .Net Framework 4.5
Компилируются в исполняемый файл, например .exe | Компилируются в .dll
Могут находиться где угодно на компьютере и состоять из нескольких файлов | Будут находится в папке AppData/Local/Laitis/Extensions и должны состоять из одного .dll файла
Запускаются вручную пользователем | Laitis запускает их самостоятельно, каждый в отдельном процессе Laitis.exe, как это делает Сhromium
Могут иметь закрытый код | Должны быть с открытым исходным кодом на gitHub в этом репозитории, в отдельной папке с названием расширения, отправлено pull реквестом
Распространяются самостоятельно создателем | Laitis их распространяет(будет распространять) через внутренний магазин расширений
Создатель Laitis не несет ответственности за расширение и его работоспособность | Создатель Laitis лично проверяет расширения перед одобрением их в магазин на добросовестность и работоспособность и несет репутационную ответственность
Требуют усилий на подключение/перенос контрактов, сериализацию и интеграцию | Требуют минимальных усилий на разработку
Пример в проекте Laitis.ExternalExtensionExample | Пример в проекте Laitis.InternalExtensionExample


