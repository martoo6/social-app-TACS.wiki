# Welcome to the social-app-TACS wiki!

## Endpoints

Users

GET _users_  
GET _users/{userId}_  

POST _users_  
```javascript
{
"username":"username",
"password":"password",
"email":"email@email.c
}
```


---

###Friends
(HEADER userId) GET _friends_  
(HEADER userId) POST _friends/{friendId}_  
(HEADER userId) DELETE _friends/{friendId}_  

---

###Recommendations
(HEADER userId) GET _recommendations_  
(HEADER userId) PUT  _recommendations/{recommendationId}_  
(HEADER userId) DELETE _recommendations/{recommendationId}_  
(HEADER userId) POST _recommendations_  

```javascript
{
"toUserId":2,
"flightId":5
}
```

---

###Airports
GET _airports?latitude={latitude}&longitude={longitude}_  

GET _airports/{airportCode}_

---

###Flights

GET flights?origin=EZE&destiny=MIA&departure=YYYY-MM-dd&arrival=YYYY-MM-dd  

POST flights  

```javascript
{
        "wayTicket":
                {
                "origin":"EZE, Buenos Aires, Argentina",
                "destiny":"MNT, Montevideo, Uruguay",
                "company":"American Airlines",
                "flightNum":"B34A5",
                "departureTime":"20-04-2015 18:30",
                "duration":"1h 20m",
                "price":"532"
                },
        "returnTicket":
                {
                "origin":"MNT, Montevideo, Uruguay",
                "destiny":"EZE, Buenos Aires, Argentina",
                "company":"American Airlines",
                "flightNum":"A98P5",
                "departureTime":"09-06-2015 06:10",
                "duration":"50m",
                "price":"532"
                },
        "totalPrice":"532"
}
```