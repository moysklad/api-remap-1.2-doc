## Изображение
### Изображения
Средствами JSON API можно создавать и обновлять сведения по Изображениям для Товаров, Услуг, Комплектов, Модификаций и Карточек контента, запрашивать списки Изображений, 
а также сведения по отдельным Изображениям.
Кодом сущности для Изображения в составе JSON API является ключевое слово **image**.

Товары, Услуги, Комплекты, Модификации и Карточки контента могут содержать множество одинаковых Изображений. Изображения считаются одинаковыми, если при добавлении Изображений 
у них совпадало `filename` и `content`. У одинаковых Изображений одинаковое значение параметра `id`. 
У Товара, Услуги, Комплекта, Модификации может быть не более 10 Изображений. 
У Карточки контента не более 15 Изображений.

#### Атрибуты сущности
| Название      | Тип                                                       | Описание                                                          |
| ------------- | :-------------------------------------------------------- | :---------------------------------------------------------------- |
| **filename**  | String(255)                                               | Имя файла<br>`+Обязательное при ответе`                           |
| **meta**      | [Meta](#/general#3-metadannye) | Метаданные объекта<br>`+Обязательное при ответе`                  |
| **miniature** | [Meta](#/general#3-metadannye) | Метаданные миниатюры изображения<br>`+Обязательное при ответе`    |
| **size**      | Int                                                       | Размер файла в байтах<br>`+Обязательное при ответе`               |
| **tiny**      | [Meta](#/general#3-metadannye) | Метаданные уменьшенного изображения<br>`+Обязательное при ответе` |
| **title**     | String(255)                                               | Название Изображения<br>`+Обязательное при ответе`                |
| **updated**   | DateTime                                                  | Время загрузки файла на сервер<br>`+Обязательное при ответе`      |

### Получить список Изображений Товара, Услуги, Комплекта, Модификации или Карточки контента
Запрос на получение всех Изображений Товара, Услуги, Комплекта, Модификации или Карточки контента для данной учетной записи.
Результат: Объект JSON, включающий в себя поля:

| Название    | Тип                                                       | Описание                                                                                            |
| ----------- | :-------------------------------------------------------- | :-------------------------------------------------------------------------------------------------- |
| **meta**    | [Meta](#/general#3-metadannye) | Метаданные о выдаче,                                                                                |
| **context** | [Meta](#/general#3-metadannye) | Метаданные о сотруднике, выполнившем запрос.                                                        |
| **rows**    | Array(Object)                                             | Массив JSON объектов, представляющих собой [Изображения](#/dictionaries/images#2-izobrazhenie). |

**Параметры**

| Параметр                       | Описание                                                                                                                               |
| ------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------- |
| **id**                         | `string` (required) *Example: 7944ef04-f831-11e5-7a69-971500188b19* id Товара c Изображениями.                                         |

Аналогично [товару](#/dictionaries/product#3-poluchit-tovar): при указании UUID из интерфейса (или из `meta.uuidHref`) вместо API ID (поле `id` в ответе) сервер вернёт редирект **308** с заголовком `Location` на URL `.../entity/product/{id}/images`.

> Получить список Изображений для Товара

```shell
curl --compressed -X GET \
  "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images" \
  -H "Authorization: Basic <Credentials>" \
  -H "Accept-Encoding: gzip"
```
> Response 200 (application/json)
Успешный запрос. Результат - массив всех Изображений Товара.

```json
{
    "context": {
        "employee": {
            "meta": {
                "href": "https://api.moysklad.ru/api/remap/1.2/context/employee",
                "metadataHref": "https://api.moysklad.ru/api/remap/1.2/entity/employee/metadata",
                "type": "employee",
                "mediaType": "application/json"
            }
        }
    },
    "meta": {
        "href": "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images",
        "type": "image",
        "mediaType": "application/json",
        "size": 2,
        "limit": 1000,
        "offset": 0
    },
    "rows": [
        {
            "meta": {
                "href": "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/f2728180-6afd-4d37-8a13-f3b48069bbb6",
                "type": "image",
                "mediaType": "application/json",
                "downloadHref": "https://api.moysklad.ru/api/remap/1.2/download/f2728180-6afd-4d37-8a13-f3b48069bbb6"
            },
            "title": "birdimage",
            "filename": "birdimage.png",
            "size": 14052,
            "updated": "2019-01-24 16:55:24.567",
            "miniature": {
                "href": "https://api.moysklad.ru/api/remap/1.2/download/f2728180-6afd-4d37-8a13-f3b48069bbb6?miniature=true",
                "type": "image",
                "mediaType": "image/png",
                "downloadHref": "https://miniature-prod.moysklad.ru/miniature/79b17fec-2f08-11eb-0a80-052200009a8a/documentminiature/7129822c-2409-417c-977f-31a1e889039a"
            },
            "tiny": {
                "href": "https://online.moysklad.ru/static/tinyimage/f2aab4d2-1fd3-11e9-ac12-000800000001/tinyimage/ebb10350-0272-45db-9d33-ca5a01fd5543/t.png",
                "type": "image",
                "mediaType": "image/png"
            }
        },
        {
            "meta": {
                "href": "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/933e41ac-1946-4bf0-9b21-51f2051f3e9f",
                "type": "image",
                "mediaType": "application/json",
                "downloadHref": "https://api.moysklad.ru/api/remap/1.2/download/933e41ac-1946-4bf0-9b21-51f2051f3e9f"
            },
            "title": "birdimage1",
            "filename": "birdimage1.png",
            "size": 14052,
            "updated": "2019-01-24 16:55:25.047",
            "miniature": {
                "href": "https://api.moysklad.ru/api/remap/1.2/download/933e41ac-1946-4bf0-9b21-51f2051f3e9f?miniature=true",
                "type": "image",
                "mediaType": "image/png",
                "downloadHref": "https://miniature-prod.moysklad.ru/miniature/79b17fec-2f08-11eb-0a80-052200009a8a/documentminiature/7129822c-2409-417c-977f-31a1e889039a"
            },
            "tiny": {
                "href": "https://online.moysklad.ru/static/tinyimage/f2aab4d2-1fd3-11e9-ac12-000800000001/tinyimage/c960c879-8128-4511-addf-b933f37dc0d4/t.png",
                "type": "image",
                "mediaType": "image/png"
            }
        }
    ]
}
```

#### Получить постоянную ссылку на Изображение Товара, Услуги, Комплекта, Модификации или Карточки контента
На платных тарифах есть возможность получить постоянную ссылку для скачивания изображения. Для этого необходимо указать дополнительный параметр `fields=downloadPermanentHref`. Параметр влияет
на вывод поля meta у Изображения, поэтому его можно применять вместе с параметром `expand=images`. [Подробнее о параметре fields](#/general#3-chto-takoe-fields).

> Скачать изображение по ссылке можно без авторизации.

```shell
curl --compressed -X GET \
  "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images?fields=downloadPermanentHref" \
  -H "Authorization: Basic <Credentials>" \
  -H "Accept-Encoding: gzip"
```
> Response 200 (application/json)
Успешный запрос. Результат - постоянная ссылка downloadPermanentHref в meta Изображения.

```json
{
    "context": {
        "employee": {
            "meta": {
                "href": "https://api.moysklad.ru/api/remap/1.2/context/employee",
                "metadataHref": "https://api.moysklad.ru/api/remap/1.2/entity/employee/metadata",
                "type": "employee",
                "mediaType": "application/json"
            }
        }
    },
    "meta": {
        "href": "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images",
        "type": "image",
        "mediaType": "application/json",
        "size": 1,
        "limit": 1000,
        "offset": 0
    },
    "rows": [
        {
            "meta": {
                "href": "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/f2728180-6afd-4d37-8a13-f3b48069bbb6",
                "type": "image",
                "mediaType": "application/json",
                "downloadHref": "https://api.moysklad.ru/api/remap/1.2/download/f2728180-6afd-4d37-8a13-f3b48069bbb6",
                "downloadPermanentHref": "https://cdn.moysklad.ru/5ae5567f-f62d-4127-a899-ee955ebfe993/image/e492d7db-a1f0-4e2e-9c73-7e87f57d6a8e"
            },
            "title": "birdimage",
            "filename": "birdimage.png",
            "size": 14052,
            "updated": "2019-01-24 16:55:24.567",
            "miniature": {
                "href": "https://api.moysklad.ru/api/remap/1.2/download/f2728180-6afd-4d37-8a13-f3b48069bbb6?miniature=true",
                "type": "image",
                "mediaType": "image/png",
                "downloadHref": "https://miniature-prod.moysklad.ru/miniature/79b17fec-2f08-11eb-0a80-052200009a8a/documentminiature/7129822c-2409-417c-977f-31a1e889039a"
            },
            "tiny": {
                "href": "https://online.moysklad.ru/static/tinyimage/f2aab4d2-1fd3-11e9-ac12-000800000001/tinyimage/ebb10350-0272-45db-9d33-ca5a01fd5543/t.png",
                "type": "image",
                "mediaType": "image/png"
            }
        }
    ]
}
```

### Получить временную ссылку на Изображение Товара, Услуги, Комплекта, Модификации или Карточки контента
Получить ссылку на скачивание изображения можно обратившись по адресу указанному в поле `downloadHref` у меты изображения.

> Получить ссылку на Изображение Товара

```shell
curl --compressed -X GET \
  "https://api.moysklad.ru/api/remap/1.2/download/f2728180-6afd-4d37-8a13-f3b48069bbb6" \
  -H "Authorization: Basic <Credentials>" \
  -H "Accept-Encoding: gzip"
```
> Response 302 (application/json)
Успешный запрос. Результат - пустой JSON

```json
```

Ссылка на скачивание изображения находится в заголовке `location`. Получить изображение по ссылке можно без авторизации.
Время активности ссылки составляет 1 минуту.

### Добавить Изображение к Товару, Услуге, Комплекту, Модификации или Карточке контента
Добавить новое Изображение к Товару, Услуге, Комплекту, Модификации или Карточке контента.

#### Описание
Изображение загружается и добавляется к Изображениям на основе переданного объекта JSON, 
который содержит представление нового Изображения.
Результат - JSON представление обновленного списка Изображений. Для создания и добавления нового Изображения к Товару, Услуге, Комплекту, Модификации или Карточке контента, 
необходимо и достаточно указать в url запросе `id` сущности, к которой добавляется Изображение, и указать не пустые поля 
`filename` и `content` в переданном объекте.

В поле `content` нужно указать изображение, закодированное в Base64, в поле `filename` - имя файла с расширением.

**Параметры**

| Параметр                       | Описание                                                                                       |
| ------------------------------ | :--------------------------------------------------------------------------------------------- |
| **id**                         | `string` (required) *Example: 7944ef04-f831-11e5-7a69-971500188b19* id Товара c Изображениями. |

Аналогично [товару](#/dictionaries/product#3-poluchit-tovar): при указании UUID из интерфейса (или из `meta.uuidHref`) вместо API ID (поле `id` в ответе) сервер вернёт редирект **308** с заголовком `Location` на URL `.../entity/product/{id}/images`.

> Пример добавления Изображения к Товару
  
```shell
  curl --compressed -X POST \
    "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images" \
    -H "Authorization: Basic <Credentials>" \
    -H "Accept-Encoding: gzip" \
    -H "Content-Type: application/json" \
    -d '{  
  "filename": "birdimageNew.png",
  "content": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAIAAACQd1PeAAAAA3NCSVQICAjb4U/gAAAAEHRFWHRTb2Z0d2FyZQBTaHV0dGVyY4LQCQAAAAxJREFUCNdj+PePAQAE+gH90KA5ZAAAAABJRU5ErkJggg=="
}'
```

> Response 200 (application/json)
Успешный запрос. Результат - массив всех Изображений Товара.

```json
[
  {
      "meta": {
          "href": "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/f2728180-6afd-4d37-8a13-f3b48069bbb6",
          "type": "image",
          "mediaType": "application/json",
          "downloadHref": "https://api.moysklad.ru/api/remap/1.2/download/f2728180-6afd-4d37-8a13-f3b48069bbb6"
      },
      "title": "birdimage",
      "filename": "birdimage.png",
      "size": 14052,
      "updated": "2019-01-24 16:55:24.567",
      "miniature": {
          "href": "https://api.moysklad.ru/api/remap/1.2/download/f2728180-6afd-4d37-8a13-f3b48069bbb6?miniature=true",
          "type": "image",
          "mediaType": "image/png",
          "downloadHref": "https://miniature-prod.moysklad.ru/miniature/79b17fec-2f08-11eb-0a80-052200009a8a/documentminiature/7129822c-2409-417c-977f-31a1e889039a"
      },
      "tiny": {
          "href": "https://online.moysklad.ru/static/tinyimage/f2aab4d2-1fd3-11e9-ac12-000800000001/tinyimage/ebb10350-0272-45db-9d33-ca5a01fd5543/t.png",
          "type": "image",
          "mediaType": "image/png"
      }
  },
  {
      "meta": {
          "href": "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/933e41ac-1946-4bf0-9b21-51f2051f3e9f",
          "type": "image",
          "mediaType": "application/json",
          "downloadHref": "https://api.moysklad.ru/api/remap/1.2/download/933e41ac-1946-4bf0-9b21-51f2051f3e9f"
      },
      "title": "birdimageNew",
      "filename": "birdimageNew.png",
      "size": 16,
      "updated": "2019-01-24 16:55:25.047",
      "miniature": {
          "href": "https://api.moysklad.ru/api/remap/1.2/download/933e41ac-1946-4bf0-9b21-51f2051f3e9f?miniature=true",
          "type": "image",
          "mediaType": "image/png",
          "downloadHref": "https://miniature-prod.moysklad.ru/miniature/79b17fec-2f08-11eb-0a80-052200009a8a/documentminiature/7129822c-2409-417c-977f-31a1e889039a"
      },
      "tiny": {
          "href": "https://online.moysklad.ru/static/tinyimage/f2aab4d2-1fd3-11e9-ac12-000800000001/tinyimage/c960c879-8128-4511-addf-b933f37dc0d4/t.png",
          "type": "image",
          "mediaType": "image/png"
      }
  }
]
```

### Изменение списка Изображений у Товара, Услуги, Комплекта, Модификации или Карточки контента

В теле запроса нужно передать массив, содержащий JSON представления Изображений, которые вы хотите установить для Товара, Услуги, Комплекта, Модификации или Карточки контента.
Если необходимо оставить некоторые Изображения у Товара, Услуги, Комплекта, Модификации или Карточки контента, то тело запроса должно содержать их идентификаторы в виде метаданных.

**Параметры**

| Параметр                       | Описание                                                                                       |
| ------------------------------ | :--------------------------------------------------------------------------------------------- |
| **id**                         | `string` (required) *Example: 7944ef04-f831-11e5-7a69-971500188b19* id Товара c Изображениями. |

> Пример изменения списка Изображений у Товара

```shell
curl --compressed -X POST \
    "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/batch" \
    -H "Authorization: Basic <Credentials>" \
    -H "Accept-Encoding: gzip" \
    -H "Content-Type: application/json" \
    -d '[  
  {  
    "meta":{  
      "href":"https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/f2728180-6afd-4d37-8a13-f3b48069bbb6",
      "type":"image",
      "mediaType":"application/json",
      "downloadHref":"https://api.moysklad.ru/api/remap/1.2/download/f2728180-6afd-4d37-8a13-f3b48069bbb6"
    }
  },
  {  
    "filename":"birdimageNew.png",
    "content":"iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAIAAACQd1PeAAAAA3NCSVQICAjb4U/gAAAAEHRFWHRTb2Z0d2FyZQBTaHV0dGVyY4LQCQAAAAxJREFUCNdj+PePAQAE+gH90KA5ZAAAAABJRU5ErkJggg=="
  }
]'
```

> Response 200 (application/json)
Успешный запрос. Результат - измененный массив всех Изображений Товара.

```json
[
  {
      "meta": {
          "href": "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/f2728180-6afd-4d37-8a13-f3b48069bbb6",
          "type": "image",
          "mediaType": "application/json",
          "downloadHref": "https://api.moysklad.ru/api/remap/1.2/download/f2728180-6afd-4d37-8a13-f3b48069bbb6"
      },
      "title": "birdimage",
      "filename": "birdimage.png",
      "size": 14052,
      "updated": "2019-01-24 16:55:24.567",
      "miniature": {
          "href": "https://api.moysklad.ru/api/remap/1.2/download/f2728180-6afd-4d37-8a13-f3b48069bbb6?miniature=true",
          "type": "image",
          "mediaType": "image/png",
          "downloadHref": "https://miniature-prod.moysklad.ru/miniature/79b17fec-2f08-11eb-0a80-052200009a8a/documentminiature/7129822c-2409-417c-977f-31a1e889039a"
      },
      "tiny": {
          "href": "https://online.moysklad.ru/static/tinyimage/f2aab4d2-1fd3-11e9-ac12-000800000001/tinyimage/ebb10350-0272-45db-9d33-ca5a01fd5543/t.png",
          "type": "image",
          "mediaType": "image/png"
      }
  },
  {
      "meta": {
          "href": "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/933e41ac-1946-4bf0-9b21-51f2051f3e9f",
          "type": "image",
          "mediaType": "application/json",
          "downloadHref": "https://api.moysklad.ru/api/remap/1.2/download/933e41ac-1946-4bf0-9b21-51f2051f3e9f"
      },
      "title": "birdimageNew",
      "filename": "birdimageNew.png",
      "size": 16,
      "updated": "2019-01-24 16:55:25.047",
      "miniature": {
          "href": "https://api.moysklad.ru/api/remap/1.2/download/933e41ac-1946-4bf0-9b21-51f2051f3e9f?miniature=true",
          "type": "image",
          "mediaType": "image/png",
          "downloadHref": "https://miniature-prod.moysklad.ru/miniature/79b17fec-2f08-11eb-0a80-052200009a8a/documentminiature/7129822c-2409-417c-977f-31a1e889039a"
      },
      "tiny": {
          "href": "https://online.moysklad.ru/static/tinyimage/f2aab4d2-1fd3-11e9-ac12-000800000001/tinyimage/c960c879-8128-4511-addf-b933f37dc0d4/t.png",
          "type": "image",
          "mediaType": "image/png"
      }
  }
]
```

### Удалить Изображение

При удалении изображения удаляется первое найденное с данным идентификатором изображение у Товара, Услуги, Комплекта, Модификации или Карточки контента.

**Параметры**

| Параметр                       | Описание                                                                                       |
| ------------------------------ | :--------------------------------------------------------------------------------------------- |
| **id**                         | `string` (required) *Example: 7944ef04-f831-11e5-7a69-971500188b19* id Товара c Изображениями. |
| **idImage**                    | `string` (required) *Example: 19f1edc0-fc42-4001-94cb-c9ec9c62ec10* id Изображениями.          |

> Запрос на удаление Изображения у Товара.

```shell
curl --compressed -X DELETE \
  "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/19f1edc0-fc42-4001-94cb-c9ec9c62ec10" \
  -H "Authorization: Basic <Credentials>" \
  -H "Accept-Encoding: gzip"
```
> Response 200 (application/json) Успешное удаление Изображения.
```json
<Response body is empty>
```

### Удалить группу Изображений

При удалении нескольких изображений у Товара, Услуги, Комплекта, Модификации или Карточки контента, удаляются первые найденые по `id` изображения, указанные в теле запроса.

**Параметры**

| Параметр                       | Описание                                                                                       |
| ------------------------------ | :--------------------------------------------------------------------------------------------- |
| **id**                         | `string` (required) *Example: 7944ef04-f831-11e5-7a69-971500188b19* id Товара c Изображениями. |

> Запрос на удаление нескольких Изображений

```shell
curl --compressed -X POST \
  "https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/delete" \
  -H "Authorization: Basic <Credentials>" \
  -H "Accept-Encoding: gzip" \
  -H "Content-Type: application/json" \
        -d '[  
  {  
    "meta":{  
      "href":"https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/1aadd77f-90f9-4be6-bede-373f350b0e03",
      "type":"image",
      "mediaType":"application/json",
      "downloadHref":"https://api.moysklad.ru/api/remap/1.2/download/1aadd77f-90f9-4be6-bede-373f350b0e03"
    }
  },
  {  
    "meta":{  
      "href":"https://api.moysklad.ru/api/remap/1.2/entity/product/7944ef04-f831-11e5-7a69-971500188b19/images/f6aaab17-65a0-4425-841b-277aeef5b089",
      "type":"image",
      "mediaType":"application/json",
      "downloadHref":"https://api.moysklad.ru/api/remap/1.2/download/f6aaab17-65a0-4425-841b-277aeef5b089"
    }
  }
]'
```
> Response 200 (application/json) Успешное удаление Изображений.
```json
<Response body is empty>
```
