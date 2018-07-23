---
|![green](https://placehold.it/55x30/0fa54a/ffffff?text=ADD)![green](https://placehold.it/55x30/0f6ab4/ffffff?text=GET)![green](https://placehold.it/55x30/a41e23/ffffff?text=DELETE)| Tracking |
:----------------------------------------------------------:|:---------:

#### POST метод - getTracking
Параметры:
* `token` - токен авторизации пользователя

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
    data: [{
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
    }]
}
```
#### POST метод - addTracking
Параметры: 
* `token` - токен авторизации пользователя,
* `id` - трек номер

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
#### POST метод - removeTracking
Параметры:
* `token` - токен авторизации пользователя,
* `id` - трек номер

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

#### POST метод - getFavorite
Параметры:
* `token` - токен авторизации пользователя
* `currency` - текущая валюта пользователя

Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/getFavorite<br>
##### body:<br>
```javascript
{
    token: "7fcc5a0aab2a942ca0d44295509d6d8a",
    currency: "RUB"
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: [{
        {
            base_price: "1296.91",
            follow: "20.06.2018",
            image: "https://ae01.alicdn.com/kf/HTB1v74yPVXXXXbIXXXXq6xXFXXX4/Tangpin-Bamboo.jpg_50x50.jpg",
            item_id: 32797263051,
            name: "Tangpin Bamboo чаем чайная доска аксессуары кунг-фу столик поднос с чаем",
            notExist: false,
            prices: [{
    	        price: 1322.87,
    	        datetime: "2018-03-10T15:37:07.780Z"
            },
            {...},
            {...}],
            _id: "5b29eb7e1b14f400106020c1"
        },
        {...},
        {...}
    }]
}
```
#### POST метод - addFavorite
Параметры:
* `base_currency` - валюта товара
* `base_price` - текущая цена на товар
* `token` - токен авторизации пользователя
* `id` - id товара магазина aliexpress
* `item_name` - наименование товара
* `currency` - текущая валюта пользователя
* `img` - картинка товара

Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/addFavorite<br>
##### body:<br>
```javascript
{
    base_currency: "USD",
    base_price: 22.11,
    currency: "RUB",
    id: "32819150109",
    img: "https://ae01.alicdn.com/kf/HTB1XixJSXXXXXbrXpXXq6xXFXXXY/Bamboo.jpg_50x50.jpg",
    item_name: "Керамика Bamboo Чай поддон дренаж воды хранения кунг-фу Чай набор номера доска стол китайский Чай Кубка церемонии инструменты Чай комплект",
    token: "70562cc00e7a61fe9334c920f7d31fa1"
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: {
        base_price: "1435.17",
        follow: "19.07.2018",
        image: "https://ae01.alicdn.com/kf/HTB1XixJSXXXXXbrXpXXq6xXFXXXY/Bamboo.jpg_50x50.jpg",
        item_id: 32819150109,
        name: "Керамика Bamboo Чай поддон дренаж воды хранения кунг-фу Чай набор номера доска стол китайский Чай Кубка церемонии инструменты Чай комплект",
        notExist: false,
        prices: [{
            price: 1509.81,
            datetime: "2018-03-24T15:46:40.333Z"
        },
        {...},
        {...}],
        _id: "5b50749aa6dffd001b8b21ee"
    }
}
```

Ошибки:

##### Товар уже добавлен
```javascript
{
    status: 200,
    data: 
        {
            exception: 'favoriteCount'
        }
    }
}
```

#### POST метод - removeFavorite
Параметры:
* `token` - токен авторизации пользователя
* `id` - id товара магазина aliexpress
Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/removeFavorite<br>
##### body:<br>
```javascript
{
    token: "70562cc00e7a61fe9334c920f7d31fa1",
    id: "5b4f16ce346ccf001191e078"
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: "5b4f16ce346ccf001191e078"
}
```

Исключения:
##### Товар уже удален
```javascript
{
    status: 200,
    data: {
        exception: 'favoriteAlreadyRemove'
    }
}
```

#### POST метод - getFavoriteExtended
Параметры:
* `hash` - id товара в базе favorites
* `currency` - тип валюты
Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/getFavoriteExtended<br>
##### body:<br>
```javascript
{
    hash: "70562cc00e7a61fe9334c920f7d31fa1",
    currency: "RUB"
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: {
        "upper": [],
        "mid": [{
            "_id": "5b24fd464196e000100e1613",
            "notExist": false,
            "follow": "16.06.2018",
            "prices": [],
            "name": "Керамика Bamboo Чай поддон дренаж воды хранения кунг-фу Чай набор номера доска стол китайский Чай Кубка церемонии инструменты Чай комплект",
            "base_price": "1079.29",
            "image": "https://ae01.alicdn.com/kf/HTB1mx_.qnJYBeNjy1zeq6yhzVXaE/-.jpg_50x50.jpg",
            "item_id": 32858102695
        }, {
            "_id": "5b29eb7e1b14f400106020c1",
            "notExist": false,
            "follow": "20.06.2018",
            "prices": [{
                "price": 1258.41,
                "datetime": "2018-03-29T07:55:47.304Z"
            }],
            "name": "Керамика Bamboo Чай поддон дренаж воды хранения кунг-фу Чай набор номера доска стол китайский Чай Кубка церемонии инструменты Чай комплект",
            "base_price": "1310.89",
            "image": "https://ae01.alicdn.com/kf/HTB1v74yPVXXXXbIXXXXq6xXFXXX4/Tangpin-Bamboo.jpg_50x50.jpg",
            "item_id": 32797263051
        }, {
            "_id": "5b50749aa6dffd001b8b21ee",
            "notExist": false,
            "follow": "19.07.2018",
            "prices": [{
                "price": 1526.1,
                "datetime": "2018-03-24T15:46:40.333Z"
            }],
            "name": "Керамика Bamboo Чай поддон дренаж воды хранения кунг-фу Чай набор номера доска стол китайский Чай Кубка церемонии инструменты Чай комплект",
            "base_price": 1450.64,
            "image": "https://ae01.alicdn.com/kf/HTB1XixJSXXXXXbrXpXXq6xXFXXXY/Bamboo.jpg_50x50.jpg",
            "item_id": 32819150109
        }],
        "lower": [],
        "removed": [{
            "_id": "5af02a4a2a448874fc8acc21",
            "notExist": true,
            "follow": "07.05.2018",
            "prices": [],
            "name": "Unknown product",
            "base_price": "NaN",
            "image": "imageNotFound",
            "item_id": 32327041917
        }],
        "notify": [{
            "_id": "5b24fd424196e000100e1610",
            "notExist": false,
            "follow": "15.06.2018",
            "prices": [{
                "price": 2350.16,
                "datetime": "2018-03-29T10:35:20.525Z"
            }],
            "name": "Керамика Bamboo Чай поддон дренаж воды хранения кунг-фу Чай набор номера доска стол китайский Чай Кубка церемонии инструменты Чай комплект",
            "base_price": 2480.72,
            "image": "https://ae01.alicdn.com/kf/HTB1u6j3ocjI8KJjSsppq6xbyVXaf/-.jpg_50x50.jpg",
            "item_id": 32791914960,
            "high_price": true
        }],
        "icon": ""
    }
}
```
---
|![green](https://placehold.it/55x30/0f6ab4/ffffff?text=GET)| Price History |
:----------------------------------------------------------:|:-------------:

#### POST метод - getPriceHistory
Параметры:
* `id` - id товара магазина aliexpress
* `token` - токен авторизации пользователя
* `currency` - текущая валюта пользователя
* `rate` -  курс валюты
* `basePrice` - текущая цена товара
Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/getPriceHistory<br>
##### body:<br>
```javascript
{
    id: "32819150109",
    currency: "RUB",
    rate: "64.9101",
    token: "",
    basePrice: 22.11
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: [{
        "price": 1490.99,
	        "datetime": "2018-04-24T03:30:35.886Z"
        },
		{...},
		{...}]
	}
}
```
---
|![green](https://placehold.it/40x30/c6852b/ffffff?text=PUT)| Currency |
:---------------------------------------------------------:|:---------:

#### POST метод - saveCurrency
Параметры:
* `token` - токен авторизации пользователя
* `currency` - текущая валюта пользователя
Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/saveCurrency<br>
##### body:<br>
```javascript
{
    token: "f9fe2bff1e11188730403de91619785a",
    currency: "RUB"
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: "RUB"
}
```
---
|![green](https://placehold.it/40x30/c6852b/ffffff?text=PUT)| PushNotification |
:---------------------------------------------------------:|:-----------------:

#### POST метод - savePushNotification
Параметры:
* `token` - токен авторизации пользователя
* `state` - флаг для включения и отключения
Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/savePushNotification<br>
##### body:<br>
```javascript
{
    token: "21902f1aa7b02b38f3c7eb8e24255f73",
    state: false
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: false
}
```
---
|![green](https://placehold.it/40x30/c6852b/ffffff?text=PUT)| EmailNotification |
:---------------------------------------------------------:|:------------------:

#### POST метод - saveEmailNotification
Параметры:
* `token` - токен авторизации пользователя
* `state` - флаг для включения и отключения
Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/savePushNotification<br>
##### body:<br>
```javascript
{
    token: "21902f1aa7b02b38f3c7eb8e24255f73",
    state: false
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: false
}
```
---
|![green](https://placehold.it/40x30/c6852b/ffffff?text=PUT)| Language |
:---------------------------------------------------------:|:----------:

#### POST метод - saveEmailNotification
Параметры:
* `token` - токен авторизации пользователя
* `language` - язык интерфейса расширения
Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/saveLanguage<br>
##### body:<br>
```javascript
{
    token: "21902f1aa7b02b38f3c7eb8e24255f73",
    language: "en"
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: "en"
}
```
---
|![green](https://placehold.it/40x30/0fa54a/ffffff?text=POST)| auth |
:----------------------------------------------------------:|:------:

#### POST метод - signin
Параметры:
* `email` - адрес электронный почты пользователя
* `password` - пароль пользователя
Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/signin<br>
##### body:<br>
```javascript
{
    email: "maximchuprik@gmail.com",
    password: "123"
}
```

Ответ от сервера:
```javascript
{
    status:200,
    data: {
        auth: "success",
        user: {
            token: "83bb31cce7a5d9ed0e680109663b7175",
            name: "maximchuprik@gmail.com",
            currency: "RUB",
            language: "en",
            email: "maximchuprik@gmail.com",
            pushDelivery: true,
            emailPushDelivery: true,
            emailPushPrice: true,
            pushPrice: true,
            pushNotification: true,
            emailNotification: true
        }
    }
}
```

Исключения:

##### Пользователь не найден
```javascript
{
    status: 400,
    error: {
        login: 'signinUserNotFound'
    }
}
```
##### Неверный пароль 
```javascript
{
    status: 400,
    error: {
        login: 'signupEmptyEmail',
        password: 'signupEmptyPassword'
    }
}
```
##### Пустые поля
```javascript
{
    status: 400,
    error: {
        login: 'signinEmptyEmail',
        password: 'signinEmptyPassword'
    }
}
```
##### Неверный формат email
```javascript
{
    status: 400,
    error: {
        login: 'signinEmailFormat'
    }
}
```
#### POST метод - signup
Параметры:
* `email` - адрес электронный почты пользователя
* `password` - пароль пользователя
Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/signup<br>
##### body:<br>
```javascript
{
    email: "123@test.ru",
    password: "123"
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: {
        auth: "success",
        user: {
            token: "0e44f5033df38f4a684532a05b859102",
            currency: "123@test.ru",
            language: "",
            email: "123@test.ru",
            pushDelivery: true,
            emailPushDelivery: true,
            emailPushPrice: true,
            pushPrice: true,
            pushNotification: true,
            emailNotification: true
        }
    }
}
```

Исключения:

##### Пользователь не найден
```javascript
{
    status: 400,
    error: {
        login: 'signinUserNotFound'
    }
}
```
##### Неверный пароль 
```javascript
{
    status: 400,
    error: {
        login: 'signupEmptyEmail',
        password: 'signupEmptyPassword'
    }
}
```
##### Пустые поля
```javascript
{
    status: 400,
    error: {
        login: 'signinEmptyEmail',
        password: 'signinEmptyPassword'
    }
}
```
##### Неверный формат email
```javascript
{
    status: 400,
    error: {
        login: 'signinEmailFormat'
    }
}
```
#### POST метод - logout
* `token` - токен авторизации пользователя
Пример запроса:<br>
##### Reques: https://alihelper.net/api/v1.3/logout<br>
##### body:<br>
```javascript
{
    token: "0e44f5033df38f4a684532a05b859102"
}
```

Ответ от сервера:
```javascript
{
    status: 200,
    data: "success"
}
```
---