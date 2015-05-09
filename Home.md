# Welcome to the social-app-TACS wiki!

## Endpoints

Users

GET _users_  
GET _users/{userId}_  
(HEADER userId) GET _users/friends_  
(HEADER userId) GET _users/flights_  
(HEADER userId) GET _users/recommendations_  

POST users
```javascript
{
"username":"username",
"password":"password",
"email":"email@email.c
}
```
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