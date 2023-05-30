# Users-Service Dokumentation

**Users-service** håndterer brugere i `Users\user` Database\collection.
<br>Man kan tilgå servicen igennem Nginx-servicen som ruter den igennem port 4000: `localhost:4000/users/`

## API Endpoints

### [POST] /users/[addUser](https://github.com/GitPushers-Auktionshus/Users-Service/blob/develop/UsersServiceAPI/Controllers/UsersController.cs#L55)

Opretter en ny bruger i databasen.
Modtager et JSON-dokument med denne format:
```
{
	"FirstName": "string",
	"LastName": "string",
	"Address": "string",
	"Phone": "string",
	"Email": "string",
	"Password": "string",
	"Verified": bool,
	"Rating": double,
	"Username": "string"
}
```
Password som oprettes, får et salt og bliver hashet med hjælp fra **BCrypt.net** pakken, inden den gemmes i databasen.

### [GET] /users/[getUser/{userId}](https://github.com/GitPushers-Auktionshus/Users-Service/blob/develop/UsersServiceAPI/Controllers/UsersController.cs#L41)

Henter en specifik bruger fra databasen ud fra deres UserId.
<br>Returnerer alt information om brugeren med det tilhørende UserId.

### [GET] /users/[getAllUsers](https://github.com/GitPushers-Auktionshus/Users-Service/blob/develop/UsersServiceAPI/Controllers/UsersController.cs#L48)
Henter alle brugere fra databasen og returnere dem i en liste med User.

### [DELETE] /users/[deleteUser/{userId}](https://github.com/GitPushers-Auktionshus/Users-Service/blob/develop/UsersServiceAPI/Controllers/UsersController.cs#L51)
Sletter en bruger fra databasen med samme userId som sendes med i stien.

### [PUT] /users/[updateUser/{userId}](https://github.com/GitPushers-Auktionshus/Users-Service/blob/develop/UsersServiceAPI/Controllers/UsersController.cs#L60)
Opdaterer en bruger i databasen. Kan ikke opdatere password eller brugerId.
<br>Modtager et JSON-dokument med denne format:
```
{
	"FirstName": "string",
	"LastName": "string",
	"Address": "string",
	"Phone": "string",
	"Email": "string",
	"Verified": bool,
	"Rating": double,
	"Username": "string"
        "Password": "string"
}
```

### [PUT] /users/[updatePassword/{userId}](https://github.com/GitPushers-Auktionshus/Users-Service/blob/develop/UsersServiceAPI/Controllers/UsersController.cs#L70)
Opdaterer en brugers password i databasen.
<br>Modtager et JSON-dokument med denne format:
```
{
	"FirstName": "string",
	"LastName": "string",
	"Address": "string",
	"Phone": "string",
	"Email": "string",
	"Verified": bool,
	"Rating": double,
	"Username": "string"
        "Password": "string"
}
```

### [POST] /users/[addAuctionhouse](https://github.com/GitPushers-Auktionshus/Users-Service/blob/d5aeac253b828a1042e1192f3992b27a80dc8a64/UsersServiceAPI/Controllers/UsersController.cs#LL113C1-L113C1)

Opretter et nyt auktionshus i databasen.

Modtager et JSON-dokument med denne format:
```
{
	"Name": "string",
	"Address": "string",
	"CvrNumber": "string"
}
```

## Dependencies & Packages
* BCrypt.net
* MongoDB.driver
* NLog
* NLog.Web.AspNetCore
* NLog.Targets.Loki