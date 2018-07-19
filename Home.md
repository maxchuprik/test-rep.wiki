---
|![green](https://placehold.it/65x30/0fa54a/ffffff.gif?text=ADD)![green](https://placehold.it/65x30/0f6ab4/ffffff.gif?text=GET)![green](https://placehold.it/65x30/a41e23/ffffff.gif?text=DELETE)| Tracking |
:----------------------------------------------------------:|:---------:

#### POST метод getTracking
Параметры: `token` - токен авторизации пользователя

Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/getTracking<br>
##### body:<br>
```javascript
{
    token: "473e09d984cf30def93c39d062589ee3"
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: {
        {
            active: true,
            client_id: "5b488320e707680011462bbb",
            complete: 0,
            created: "2018-07-18T10:14:37.344Z",
            last_point_date: "2017-12-28T08:16:05.000Z",
            last_point_message: "Электронная регистрация почтового отправления",
            tracking_id: "RG714964128CN",
            user_id: "5b22014628fca800112c9fff",
            valid: true,
            _id: "5b33c0b881eb9ab774c4e3be"
        },
        {...},
        {...}
    }
}
```
#### POST метод addTracking
Параметры: `token` - токен авторизации пользователя, `id` - трек номер

Пример запроса:<br>
##### request: https://alihelper.net/api/v1.3/addTracking<br>
##### body:<br>
```javascript
{
    id: "RG714964128CN",
    token: "473e09d984cf30def93c39d062589ee3"
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: {
        active: true,
        client_id: "5b488320e707680011462bbb",
        complete: 0,
        created: "2018-07-18T10:14:37.344Z",
        last_point_date: "2017-12-28T08:16:05.000Z",
        last_point_message: "Электронная регистрация почтового отправления",
        tracking_id: "RG714964128CN",
        user_id: "5b22014628fca800112c9fff",
        valid: true,
        id: "5b33c0b881eb9ab774c4e3be"
    }
}
```

Исключения:

##### Трек номер уже добавлен
```javascript
{
    status: 200,
    data: { 
        exception: 'trackingCount'
    }
}
```
##### Превышен месячный лимит
```javascript
{
    status: 200,
    data: { 
        exception: 'trackingMonthLimit'
    }
}
```
##### Превышен дневной лимит
```javascript
{
    status: 200,
    data: { 
        exception: 'trackingDayLimit'
    }
}
```
##### Не валидный трек код (на стороне track24)
```javascript
{
    status: 200,
    data: { 
        exception: 'trackingNotValid'
    }
}
```
##### Пустой трек код
```javascript
{
    status: 200,
    data: { 
        exception: 'trackingEmpty'
    }
}
```
##### Неправильный формат(на стороне Ali Helper)
```javascript
{
    status: 200,
    data: { 
        exception: 'notRegexp'
    }
}
```
#### Метод removeTracking - работает через POST
Параметры: `token` - токен авторизации пользователя, `id` - трек номер

Пример запроса:<br>
##### request: https://alihelper.net/api/v1.3/removeTracking<br>
##### body:<br>
```javascript
{
    id: "RG714964128CN",
    token: "473e09d984cf30def93c39d062589ee3",
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: "5b33c0b881eb9ab774c4e3be"
}
```
---
|![green](https://placehold.it/55x30/0fa54a/ffffff?text=ADD)![green](https://placehold.it/55x30/0f6ab4/ffffff?text=GET)![green](https://placehold.it/55x30/a41e23/ffffff?text=DELETE)| Favorite |
:----------------------------------------------------------:|:--------:

#### Метод getFavorite
Параметры:

Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/getFavorite<br>
##### body:<br>
```javascript
{

}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: {

    }
}
```
#### Метод addFavorite
Параметры:

Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/addFavorite<br>
##### body:<br>
```javascript
{

}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: {

    }
}
```
#### Метод removeFavorite
Параметры:

Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/removeFavorite<br>
##### body:<br>
```javascript
{

}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: {

    }
}
```
---
|![green](https://placehold.it/55x30/0f6ab4/ffffff?text=GET)| Price History |
:----------------------------------------------------------:|:-------------:

#### Метод getPriceHistory

---
|![green](https://placehold.it/40x30/c6852b/ffffff?text=PUT)| Currency |
:---------------------------------------------------------:|:---------:

#### Метод saveCurrency

---
|![green](https://placehold.it/40x30/c6852b/ffffff?text=PUT)| PushNotification |
:---------------------------------------------------------:|:-----------------:

#### Метод savePushNotification

---
|![green](https://placehold.it/40x30/c6852b/ffffff?text=PUT)| EmailNotification |
:---------------------------------------------------------:|:------------------:

#### Метод saveEmailNotification

---
|![green](https://placehold.it/40x30/0fa54a/ffffff?text=POST)| auth |
:----------------------------------------------------------:|:------:

#### Метод singin

#### Метод signup

#### Метод vk

#### Метод od

#### Метод fb

#### Метод google

---