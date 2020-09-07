## Category object

```python
class Category
```
Question category. Lies in `models`.

`id: int`: category id.

`urlname: str`: category url name.

`name: str`: human-readable category name.

`position: int`: category position as returned by the API.

`is_readonly: bool`: whether the category is read-only.

`parent: Optional[Category]`: parent category.

`children: List[Category]`: child categories.

`url: str`: category url on the website.

## Category repository

Categories can be obtained from the `categories` field of an `OtvetClient`. This object supports iteration and has the following methods.

```python
by_id(category_id)
```
Get a category by its integer id.

```python
by_urlname(urlname)
```
Get a category by its urlname.

```python
by_name(name)
```
Get a category by its name.