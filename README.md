# User data and authentication

Four Python exercises on protecting personal data and signing users in. Authentication is written by hand on top of Flask, without an authentication library, to show how each method works.

Built for the ALX backend specialisation.

| Folder | Topic | Built with |
| --- | --- | --- |
| [`0x00-personal_data`](0x00-personal_data) | Hiding personal data in logs, and hashing passwords | `logging`, bcrypt, MySQL |
| [`0x01-Basic_authentication`](0x01-Basic_authentication) | Basic authentication for a REST API | Flask |
| [`0x02-Session_authentication`](0x02-Session_authentication) | Sessions with cookies, and sessions that expire | Flask |
| [`0x03-user_authentication_service`](0x03-user_authentication_service) | Sign-up, sign-in, profile and password reset | Flask, SQLAlchemy, SQLite, bcrypt |

## Install

```bash
git clone https://github.com/Marwan-Mostafa/alx-backend-user-data.git
cd alx-backend-user-data
python3 -m venv .venv
source .venv/bin/activate
pip install flask flask-cors requests bcrypt sqlalchemy mysql-connector-python
```

Tested with Python 3.9 and Flask 3.1. Do not use the `requirements.txt` files: they pin Flask 1.1.2, which no longer starts with the versions of its dependencies that pip installs today.

## Personal data

`filter_datum` replaces the values of chosen fields, and `RedactingFormatter` applies it to every log line:

```text
Logged:  name=Bob;email=b@c.d;ip=1.2.3.4;
Printed: name=***;email=***;ip=1.2.3.4;
```

`encrypt_password.py` hashes and checks passwords with bcrypt. Running `filtered_logger.py` itself needs a MySQL database with a `users` table, set through the `PERSONAL_DATA_DB_*` environment variables.

## Basic and session authentication

Both folders hold the same users API. Create a user, then start the server:

```bash
cd 0x02-Session_authentication
python3 -c "
from models.user import User
User.load_from_file()
user = User()
user.email = 'test@example.com'
user.password = 'secret'
user.save()"
AUTH_TYPE=session_auth SESSION_NAME=_my_session_id python3 -m api.v1.app
```

In a second terminal, sign in and use the cookie:

```bash
curl -c cookies.txt -d "email=test@example.com&password=secret" http://localhost:5000/api/v1/auth_session/login
curl -b cookies.txt http://localhost:5000/api/v1/users/me
curl -b cookies.txt -X DELETE http://localhost:5000/api/v1/auth_session/logout
```

`AUTH_TYPE` selects the method:

| Value | Folder | Method |
| --- | --- | --- |
| `basic_auth` | `0x01`, `0x02` | Email and password in the `Authorization` header |
| `session_auth` | `0x02` | Session ID in a cookie, kept in memory |
| `session_exp_auth` | `0x02` | The same, expiring after `SESSION_DURATION` seconds |

| Method | Path under `/api/v1` | Does |
| --- | --- | --- |
| `GET` | `/status/` | Reports that the API is running, without signing in |
| `GET` | `/stats/` | Counts the users |
| `GET` `POST` | `/users` | Lists users, or creates one |
| `GET` `PUT` `DELETE` | `/users/<id>` | Reads, updates or deletes a user |
| `GET` | `/users/me` | Returns the signed-in user (`0x02`) |
| `POST` | `/auth_session/login` | Signs in and sets the cookie (`0x02`) |
| `DELETE` | `/auth_session/logout` | Ends the session (`0x02`) |

A request with no credentials gets `401`, and one with wrong credentials gets `403`.

## User authentication service

```bash
cd 0x03-user_authentication_service
python3 app.py
```

| Method | Path | Does |
| --- | --- | --- |
| `POST` | `/users` | Registers a user |
| `POST` `DELETE` | `/sessions` | Signs in, or signs out |
| `GET` | `/profile` | Returns the signed-in user's email |
| `POST` | `/reset_password` | Creates a reset token |
| `PUT` | `/reset_password` | Sets a new password with the token |

With the server running, `python3 main.py` in a second terminal tests the whole flow, from sign-up to password reset. It prints nothing when every check passes. The server empties its database each time it starts.

## Known limits

These are learning exercises, not production code.

- `AUTH_TYPE=session_db_auth`, which should keep sessions in a file, answers every request with an error.
- `0x01` and `0x02` store passwords as unsalted SHA-256. `0x00` and `0x03` use bcrypt, which is the right choice.
- `POST /reset_password` returns the token in the response, where a real service would email it.

## Author

[Marwan Mostafa](https://github.com/Marwan-Mostafa)

`0x03-user_authentication_service` includes an MIT licence, copyright (c) 2023 Chere Lemma.
