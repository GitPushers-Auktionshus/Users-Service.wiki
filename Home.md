# Users-Service Dokumentation

**Users-service** håndterer brugere i `Users\user` Database\collection.
Man kan tilgå servicen igennem Nginx-servicen som ruter den igennem port 4000: `localhost:4000/user/`

## API Endpoints

### [POST] /user/[addUser](https://github.com/GitPushers-Auktionshus/Users-Service/blob/develop/UserServiceAPI/Controllers/UsersController.cs#L49)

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