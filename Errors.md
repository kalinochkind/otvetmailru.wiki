## Import

```python
from otvetmailru import errors
```

## Exceptions

```python
class OtvetError(Exception)
```
Base class for all exceptions in the library.

```python
class OtvetAuthError(OtvetError)
```
Authentication failure.

`login: str`: login of the account that failed authentication.

```python
class OtvetAPIError(OtvetError)
```
Application-level error returned from the API.

`response: dict`: original API response.

`localized_message: str`: localized HTML error message.

```python
class OtvetArgumentError(OtvetError)
```
Client-side argument error in an API method.