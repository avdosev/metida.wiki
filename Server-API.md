## Get Page
на данный момент отправляются отрендеренный хтмл
* / - сервер отправляет: index
* /register - сервер отправляет: register
* /sign_In - сервер отправляет: signin
* /home сервер - отправляет: home
* /createArticle - сервер отправляет: createArticle
* /logout - сервер отправляет: logout
* /post/:id/ - сервер отправляет: article
* /author/:login - сервер отправляет: authorProfile
## Авторизация и регистрация пользователя

* post '/sign_In'
```
{
  email : string,
  password : string
}
```

* post '/register'
```
{
  email : string,
  login :  : string,
  password : string
}
```

## Articles and Comments
* get  '/post/:id/non_parsed'

Страница в виде джсон
```
{
  id : int,
  header : string,
  disclaimer : string,
  content : string,
  likes : int,
  dislikes : int,
  authorId : int
}
```

* post '/post/:id/delete'
необходимо быть авторизованным
на вход
```
{
  ничего
}
```
* post '/top'

на вход
```
{
  begin : int [0, ...),
  count : int (0, ...),
  type : вариация типов представлена ниже,
  minDate : дата в виде строки (хз что тут можно кидать, 
            я не уверен, можно нул кинуть тогда она будет выставленная как 1999 год)
}
```
вариации типов:
1. 'rating'
1. 'date'
1. 'interested'
1. 'author'

* post '/createArticle'
необходимо быть авторизованным
на вход
```
{
  header,
  disclaimer,
  content
}
```

* post '/post/:id/update'
необходимо быть авторизованным
на вход
```
{
  header : string (max length 255),
  disclaimer  : string (max length 2k),
  content : string (max length 65k)
}
```
