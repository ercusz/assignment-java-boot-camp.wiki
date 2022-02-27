# E-Commerce System
Author: contact@wachirawitch.works
***
### Commands (UNIX)
```
$ mvnw clean 
$ mvnw compile 
$ mvnw test 
$ mvnw package 
$ mvnw spring-boot:run 
```
### Commands (Windows)
```
> ./mvnw.cmd clean
> ./mvnw.cmd compile
> ./mvnw.cmd test
> ./mvnw.cmd package
> ./mvnw.cmd spring-boot:run
```
### APIs Design

| METHOD | URI | DESCRIPTION | VALID REQUEST BODY | VALID RESPONSE BODY |
| :---: | :---: | :---: | --- | --- |
| GET | `/api/products` | Get all products | - | <pre> [ <br>    {  <br>        "id": 1,  <br>        "name": "adidas ORIGINALS NMD R1 Shoes",  <br>        "price": 4999.99,  <br>        "qty": 1000,  <br>        "size": [ <br>            "Black 6 UK",  <br>            "Black 8 UK",  <br>            "Black 10 UK",  <br>            "Black 11 UK",  <br>            "Black 12 UK",  <br>            "Black 13 UK" <br>        ],  <br>        "desc": "cool sneaker",  <br>        "brand": "adidas"  <br>    }  <br> ], <br>..., </pre> |
| GET | `/api/product/{name}` | Get products by keyword name (%LIKE% with ignore cases) | - | <pre> [ <br>    {  <br>        "id": 1,  <br>        "name": "adidas ORIGINALS NMD R1 Shoes",  <br>        "price": 4999.99,  <br>        "qty": 1000,  <br>        "size": [ <br>            "Black 6 UK",  <br>            "Black 8 UK",  <br>            "Black 10 UK",  <br>            "Black 11 UK",  <br>            "Black 12 UK",  <br>            "Black 13 UK" <br>        ],  <br>        "desc": "cool sneaker",  <br>        "brand": "adidas"  <br>    }  <br> ] </pre> |
| GET | `/api/users` | Get all users | - | - |
| POST | `/api/basket/add/{id}?qty=1234` | Add products to basket | <pre>{<br>    "id": 0,<br>    "email": "hello@world.xyz",<br>    "tel": "+66812345679",<br>    "address": {<br>        "address_data": "123/4 ABC DEFG",<br>        "province": "Krung Thep Maha Nakhon",<br>        "state": "Anywhere",<br>        "zip_code": "12345"<br>    },<br>    "basket": {<br>        "id": 0,<br>        "product_item": [],<br>        "total_amount": 0.0,<br>    }<br>} </pre> | <pre> [<br>    {<br>        "id": 0, <br>        "product": {<br>            "id": 1, <br>            "name": "adidas ORIGINALS NMD R1 Shoes", <br>            "price": 4999.99<br>            "qty": 1000,<br>            "size":<br>                [<br>                    "Black 6 UK", <br>                    "Black 8 UK", <br>                    "Black 10 UK", <br>                    "Black 11 UK", <br>                    "Black 12 UK", <br>                    "Black 13 UK"<br>                ], <br>            "desc": "cool sneaker",<br>            "brand": "adidas"<br>        }, <br>        "qty": 20,<br>        "amount": 99999.79999999999<br>    }, <br>    {<br>        "id": 0,<br>        "product": {<br>            "id": 2, <br>            "name": "adidas Ultraboost Shoes",<br>            "price": 6999.99,<br>            "qty": 100,<br>            "size": ["Black 10 UK", "Black 11 UK"],<br>            "desc": "100% genuine", <br>            "brand": "adidas"<br>        }, <br>        "qty": 60,<br>        "amount": 419999.39999999997<br>    }<br>]<br> </pre> |