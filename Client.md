## Import

```python
from otvetmailru import OtvetClient
```

## Initialization

```python
OtvetClient(*, [session, auth_info, auto_renew_token=True, api_retry_attempts=3])
```

`session`: `requests.Session` object that will be used. A new session is created by default.

`auth_info`: string previously returned by `auth_info` property. Can be used to preserve mail.ru authentication between the runs.

`auto_renew_token`: whether to renew the otvet.mail.ru token automatically when the API returns an authentication error. If false, `OtvetAPIError` will be raised by that API call instead.

`api_retry_attempts`: how many times API calls will be retried in case of connection errors. If you want to customize the retry policy more precisely, you can pass 0 here and do it through the requests session object.

## Authentication

```python
authenticate(login, password)
```

mail.ru authentication. `login` is a mail.ru email. Raises `OtvetAuthError` on authentication failure.

## Fields and properties

`user_id`: authenticated user id, or None if the client is not authenticated.

`is_adult`: is the `is_adult` flag set (None if not authenticated). Setting this flag with `set_is_adult_flag` method gives access to questions in the adult categories.

`categories`: the `otvetmailru.categories.Categories` object providing an interface to browse categories. Initialized lazily on first access.

`auth_info`: current authentication info of the client. Can be saved and passed to `__init__` later to reuse the authentication.