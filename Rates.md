## Import

```python
from otvetmailru import rates
```

## Rate object

```python
class Rate
```
User level on the project. Lies in `models`.

`name: str`: rate name.

`min_points: int`: number of points required to reach the rate.

`min_kpd: float`: kpd required to reach the rate.

`next: Optional[Rate]`: the following rate by points.

`next_by_kpd: Optional[Rate]` the following rate by kpd.

## Lookup functions

These functions lie in the `rates` module.

```python
by_user_stats(points, kpd)
```
Get a rate from user stats. Returns a rate object.

```python
by_name(name)
```
Get a rate by its name. Returns a rate object.