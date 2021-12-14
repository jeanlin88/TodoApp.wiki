# TodoApp API

## URL : `/api/v1/todo/items/`
* ### Create New Item
> method  :`POST`  
> Success :`201 Created`	資料新增成功  
> Error   :`400 Bad Request`	item為空  
* ### Read All Items  
> method  :`GET`  
> Success :`200	Ok`		成功  

## URL : `/api/v1/todo/items/{id}`  
* ### Read Item  
> method  :`GET`  
> Success :`200	Ok`		成功  
> Error   :`404	Not Found`	請求的資源不存在  
* ### Update Item  
> method  :`PATCH`  
> Success :`204 No Content`   	請求成功，沒有返回內容  
> Error   :`400	Bad Request`	item為空  
> Error	  :`404	Not Found`	請求的資源不存在  
* ### Delete Item
> method  :`Delete`
> Success :`204 No Content`	請求成功，沒有返回內容  
> Error   :`404	Not Found`	請求的資源不存在  