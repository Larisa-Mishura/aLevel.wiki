## Користувач хоче створити машину з полями - марка, колір, ціна. У відповідь отримує інформацію про створену машину.
Тип запиту – POST

URL – http://auto.ua/create

body :

{

“manufacturer” : “Hyundai”,

“color” : “RED”,

“price” : 20000000

}

response	

{

“id” : “12345”

“manufacturer” : “Hyundai”,

“color” : “RED”,

“price” : 20000000

}
Код відповіді	– 201 : Created

## Користувач хоче побачити інформацію про конкретну машину в конкретному магазині
Тип запиту	 – GET
URL	 	– http://auto.ua/auto-salon/cars/12345
response	
{
“id” : “12345”
“manufacturer” : “Hyundai”,

“engine” : 
{
      "type": " V6",
      "power": "2,7 "
}
“color” : “BLACK”,
“count” : 1,
“price” : 20000000	
"passengerCount": "5"

}
код відповіді	– 200 : OK або  404

## Користувач хоче оновити інформацію про свій профіль 
Тип запиту	 – PUT
URL	 	– http://auto.ua/users/12345
body :
{
“name” : “Xxx”,
“phone” : “+3806688888888”,
“email” : “somebody@gmail.com”
}
response	
{
“id” : “12345”,
“name” : “Xxx”,
“phone” : “+3806688888888”,
“email” : “somebody@gmail.com”
}
код відповіді	– 200 
## Користувач хоче видалити конкретну машину з конкретного замовлення 
Тип запиту	 – DELETE
URL	 	– http://auto.ua/auto-salon/orders/cars/12345
код відповіді	– 204 : No content

## Користувач хоче подивитися всі машини, але отримує помилку сервера 
Тип запиту	 – POST
URL	 	– http://auto.ua/cars
response	
{
“id” : “12345”
“manufacturer” : “Hyundai”,
“color” : “RED”,
“price” : 20000000
}
код відповіді	– 500 : Internal Server Error

## Користувач хоче змінити свій профіль але отримує помилку відсутності прав
Тип запиту	 – PUT
URL	 	– http://auto.ua/users/12345
body :
{
“id” : “12345”,
“name” : “Xxx”,
“phone” : “+3806688888888”,
“email” : “somebody@gmail.com”
}
response	
{
“message” : “ ”
}
код відповіді	– 401 : Unauthorized


