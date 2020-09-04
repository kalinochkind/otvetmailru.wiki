## Import

```python
from otvetmailru import models
```

Everything described in this document lies in `models`.

## Enums

```python
class QuestionState(Enum)
```
State of a question.

`open = 'A'`: the question was asked recently.

`vote = 'V'`: the author hadn't picked the best answer for some time, and now voting for the best answer is open.

`resolved = 'R'`: the best answer has been picked.

```python
class PollType(Enum)
```
Type of a poll.

`none = ''`: question without a poll. Casts to bool as false.

`single = 'S'`: poll with single choice.

`multiple = 'm'`: poll with multiple choice.

```python
class ThankStatus(Enum)
```
How the question author marked an answer to it.

`none = 0`: no reaction. Casts to bool as false.

`liked = 1`: the answer was thanked.

`hidden = -1`: the answer was marked as useless.

```python
class CommentType(Enum)
```
Type of a comment.

`question = 'Q'`: comment to a poll.

`answer = 'A'`: comment to an answer.

```python
class RatingType(Enum)
```
Type of user rating.

`points = 'points'`: rating by points.

`answer_count = 'anscnt'`: rating by answer count.

`best_answer_count = 'bestanscnt'`: rating by best answer count.

## Dataclasses

### Questions

```python
class BaseQuestion
```
Base class for all question representations. Compares with other questions (`==` and `!=`) by question id.

`id: int`: question id.

`title: str`: question title.

`category: Category`: question category.

`url: str`: question url on the website.

```python
class SimpleQuestion(BaseQuestion)
```
Used only as base class.

`state: QuestionState`: state of the question.

`age_seconds: int`: how many seconds ago the question was asked.

`is_leader: bool`: whether this is a leader question.

`poll_type: PollType`: type of a poll in the question.

`answer_count: int`: number of answers.

```python
class QuestionPreview(SimpleQuestion)
```
Question card on the main page or a category page.

`author: UserPreview`: question author.

```python
class BestQuestionPreview(QuestionPreview)
```
Question card on the best question list.

`can_like: bool`: if the question can be liked by the authenticated user.

`like_count: int`: current number of likes.

```python
class UserQuestionPreview(SimpleQuestion)
```
Question card on a user page.

`is_hidden: bool`: whether the question was hidden. A user can see only their own hidden questions.

