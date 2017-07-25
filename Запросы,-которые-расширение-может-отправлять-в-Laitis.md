#### запросы из перечисления <a href="https://github.com/Mikolaytis/LaitisIntegration/blob/master/Laitis.Contracts/Enums/ApiRequestType.cs">`ApiRequestType`</a>:

№  | Название | Описание
-- | -------- | --------
`0` | SendVoiceCommand | Отправить голосовую команду в Laitis, как будто ее сказал пользователь в микрофон. Может активировать любые команды или действия в лаитис.
`1` | SendActions | Отправить массив действий в Laitis на последовательное выполнение.

* список возможностей будет расширятся в следующих обновлениях