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
## Articles and Comments
* get  '/post/:id/non_parsed'

Страница в виде джсон
```
{
  id,
  header,
  disclaimer,
  content,
  likes,
  dislikes,
  authorId
}
```
* post '/post/:id/update'

на вход
```
{
  header,
  disclaimer,
  content
}
```
* post '/post/:id/delete'

на вход
```
{
  header,
  disclaimer,
  content
}
```
* post '/top'

на вход
```
{
  begin,
  count,
  type,
  minDate
}
```
вариации типов:
1. 'rating'
1. 'date'
1. 'interested'
1. 'author'
* post '/createArticle'
на вход
```
{
  header,
  disclaimer,
  content
}
```
