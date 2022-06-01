# pompen-backend

Backend built with the [Django](https://www.djangoproject.com/) framework.

## Development setup

1. Create a new virtual environment.
2. Install the packages using `pip install -r requirements.txt`.
3. Create a new `.env` file and put the following inside:
   ```
   # Django secret key used for hashing (do not share!)
   # You can generate it by using the following service: https://djecrety.ir/
   SECRET_KEY=<your Django secret key>
   
   DEBUG=true
   ALLOWED_HOSTS=localhost 127.0.0.1 [::1]
   CORS_ALLOWED_ORIGINS=http://localhost:3000 http://127.0.0.1:3000
   
   DATABASE_ENGINE=django.db.backends.postgresql_psycopg2
   DATABASE_NAME=pompen
   DATABASE_USER=user
   DATABASE_PASSWORD=complexpassword123
   DATABASE_HOST=localhost
   DATABASE_PORT=5432
   
   REDIS_HOST=localhost
   REDIS_PORT=6379
    ```
4. Get a [Redis](https://redis.io/) instance running. You can use Docker:
    ```sh
    $ docker run -p 6379:6379 -d redis:5
    ```
5. Get [PostgreSQL](https://www.postgresql.org/) up and running (either with Docker or by [installing it locally](https://www.postgresql.org/download/)).
    ```sh
    $ docker run --name pompen-postgres -p 5432:5432 \
        -e POSTGRES_USER=user -e POSTGRES_PASSWORD=complexpassword123 \
        -e POSTGRES_DB=pompen -d postgres
    ```
6. Make migrations `python manage.py makemigrations`.
7. Migrate the database using `python manage.py migrate`.
8. Run the server using `python manage.py runserver`.

> If you're running Windows, you'll also have to install `psycopg2` using pip.

## Admin panel

1. Create a superuser `python manage.py createsuperuser`.
2. Run the server `python manage.py runserver`.
3. Navigate to [http://localhost:8000/admin](http://localhost:8000/admin).

## Populating the database

For now, you can populate the database by running:

 ```sh
 (venv)$ python manage.py loaddata location/fixtures/location.json --app location
 (venv)$ python manage.py loaddata pompen/fixtures/pompen.json --app pompen
 ```

## Fetching live data

You can fetch live data and store it to the DB by running:

 ```sh
 (venv)$ python manage.py fetchdata
 ```

> When deployed, setup a cronjob that runs this command every 3s.

## Testing

Before a new release, you should always check if all the tests execute successfully.

To run all the tests:

 ```
$ python manage.py test -v 2
 ```

To run specific tests:

 ```
# Run all the tests in the animals.tests module
$ python ./manage.py test animals.tests -v 2

# Run all the tests found within the 'animals' package
$ python ./manage.py test animals -v 2

# Run just one test case
$ python ./manage.py test animals.tests.AnimalTestCase -v 2

# Run just one test method
$ python ./manage.py test animals.tests.AnimalTestCase.test_animals_can_speak -v 2
 ```

## Coding conventions

Reference to [Clean Code in Python](https://testdriven.io/blog/clean-code-python/).

You should:

- follow PEP8 guidelines
- focus on writing Pythonic code
- use single quotes `''` for everything except user visible strings, this includes dictionary keys, routes, etc.

## API

- Base URL: http://localhost:8000/
- Always add trailing slash to the URLs!
- We are using [LimitOffsetPagination](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination) for lists.

### Authentication

Login:

| Method  	|  URL 	|   Headers	|   Body	|
|---	|---	|---	|---   |
|  POST 	|  /api/auth/login/   	| null | {"username": "miki", "password": "password"} 	|

Example response:

```json
{
    "key": "8b95af35f224faed8b08f1569967c0fbee6df480"
}
```

User:

| Method  	|  URL 	|   Headers	|   Body	|
|---	|---	|---	|---   |
|  GET 	|  /api/auth/user/   	| Authorization: Token X | null |

Example response:

```json
{
    "pk": 1,
    "username": "admin",
    "email": "admin@admin.com",
    "first_name": "",
    "last_name": ""
}
```

## Pompen

List pompen:

| Method  	|  URL 	|   Headers	|   Body	|
|---	|---	|---	|---   |
|  GET 	|  /api/pompen/   	| Authorization: Token X | null	|

Example response:

```json
{
    "count": 3,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "name": "2 MARJETA Diate",
            "gprs_name": "marjeta2",
            "description": "",
            "address": "Marjeta 40 b",
            "location": {
                "name": null,
                "latitude": "15.736137",
                "longitude": "46.452221",
                "created_at": "2022-05-04T10:20:39.745000+02:00",
                "updated_at": "2022-05-04T10:20:39.745000+02:00"
            },
            "phone_number": "070139683",
            "equipment": {
                "ai0": true,
                "ai1": false,
                "ai2": true,
                "ai3": false,
                "di0": true,
                "di1": true,
                "di2": true,
                "di3": false,
                "di4": true,
                "di5": true,
                "di6": true,
                "di7": true,
                "do0": true,
                "do1": true,
                "do2": true,
                "do3": true,
                "do4": true,
                "do5": true,
                "do6": true,
                "do7": true,
                "ln": true,
                "created_at": "2022-05-03T15:44:28.589000+02:00",
                "updated_at": "2022-05-03T16:09:40.959000+02:00"
            },
            "is_active": true,
            "created_at": "2022-05-03T15:25:50.368000+02:00",
            "updated_at": "2022-05-03T16:09:14.192000+02:00"
        },
        {
            "id": 2,
            "name": "E Rosnja kulturni dom",
            "gprs_name": "RosnjaCE",
            "description": "",
            "address": "Rosnja kulturni dom",
            "location": {
                "name": null,
                "latitude": "0.000000",
                "longitude": "0.000000",
                "created_at": "2022-05-04T10:20:42.260058+02:00",
                "updated_at": "2022-05-04T10:20:42.260058+02:00"
            },
            "phone_number": "070149914",
            "equipment": {
                "ai0": true,
                "ai1": false,
                "ai2": true,
                "ai3": false,
                "di0": true,
                "di1": true,
                "di2": true,
                "di3": false,
                "di4": true,
                "di5": true,
                "di6": true,
                "di7": true,
                "do0": true,
                "do1": true,
                "do2": false,
                "do3": false,
                "do4": false,
                "do5": false,
                "do6": false,
                "do7": false,
                "ln": true,
                "created_at": "2022-05-03T16:14:22.844000+02:00",
                "updated_at": "2022-05-03T16:14:22.844000+02:00"
            },
            "is_active": true,
            "created_at": "2022-05-03T16:14:22.843000+02:00",
            "updated_at": "2022-05-03T16:14:22.843000+02:00"
        },
        {
            "id": 3,
            "name": "ZLATOLICJE 10",
            "gprs_name": "zlatol10",
            "description": "",
            "address": "Marjeta 100",
            "location": {
                "name": null,
                "latitude": "0.000000",
                "longitude": "0.000000",
                "created_at": "2022-05-04T10:20:45.022918+02:00",
                "updated_at": "2022-05-04T10:20:45.022918+02:00"
            },
            "phone_number": "070839652",
            "equipment": {
                "ai0": true,
                "ai1": false,
                "ai2": false,
                "ai3": false,
                "di0": true,
                "di1": true,
                "di2": true,
                "di3": true,
                "di4": true,
                "di5": true,
                "di6": true,
                "di7": true,
                "do0": true,
                "do1": true,
                "do2": true,
                "do3": true,
                "do4": true,
                "do5": true,
                "do6": true,
                "do7": true,
                "ln": true,
                "created_at": "2022-05-03T16:15:31.910000+02:00",
                "updated_at": "2022-05-03T16:15:31.910000+02:00"
            },
            "is_active": true,
            "created_at": "2022-05-03T16:15:31.909000+02:00",
            "updated_at": "2022-05-03T16:15:31.909000+02:00"
        }
    ]
}
```

Pompen details:

| Method  	|  URL 	|   Headers	|   Body	|
|---	|---	|---	|---   |
|  GET 	|  /api/pompen/%id%/   	| Authorization: Token X | null	|

Example response:

```json
{
    "id": 1,
    "name": "2 MARJETA Diate",
    "gprs_name": "marjeta2",
    "description": "",
    "address": "Marjeta 40 b",
    "location": {
        "name": null,
        "latitude": "15.736137",
        "longitude": "46.452221",
        "created_at": "2022-05-04T10:20:39.745000+02:00",
        "updated_at": "2022-05-04T10:20:39.745000+02:00"
    },
    "phone_number": "070139683",
    "equipment": {
        "ai0": true,
        "ai1": false,
        "ai2": true,
        "ai3": false,
        "di0": true,
        "di1": true,
        "di2": true,
        "di3": false,
        "di4": true,
        "di5": true,
        "di6": true,
        "di7": true,
        "do0": true,
        "do1": true,
        "do2": true,
        "do3": true,
        "do4": true,
        "do5": true,
        "do6": true,
        "do7": true,
        "ln": true,
        "created_at": "2022-05-03T15:44:28.589000+02:00",
        "updated_at": "2022-05-03T16:09:40.959000+02:00"
    },
    "is_active": true,
    "created_at": "2022-05-03T15:25:50.368000+02:00",
    "updated_at": "2022-05-03T16:09:14.192000+02:00"
}
```

Create pompen:

| Method  	|  URL 	|   Headers	|   Body	|
|---	|---	|---	|---   |
|  POST 	|  /api/pompen/   	| Authorization: Token X | [Example body](https://www.toptal.com/developers/hastebin/ciguciwuta.json) **	|

** fields in the body can be left out

Example response:

Returns serialized newly created pompen with its ID.

Update pompen:

| Method  	|  URL 	|   Headers	|   Body	|
|---	|---	|---	|---   |
|  PATCH 	|  /api/pompen/%id%/   	| Authorization: Token X | [Example body](https://www.toptal.com/developers/hastebin/ciguciwuta.json) **	|

** only provide the fields you want to update

Example response:

Returns updated serialized pompen.