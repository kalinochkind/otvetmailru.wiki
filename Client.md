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

```python
check_authentication()
```

Check if the current authentication data is valid and accepted by mail.ru.
Returns true if everything is ok, false if `authenticate` should be called.
May renew authentication cookies (`auth_info` property).

## Fields and properties

`user_id`: authenticated user id, or None if the client is not authenticated.

`is_adult`: is the `is_adult` flag set (None if not authenticated). Setting this flag with `set_is_adult_flag` method gives access to questions in the adult categories.

`categories`: the `otvetmailru.categories.Categories` object providing an interface to browse categories. Initialized lazily on first access. See [Categories](Categories) for details.

`brand_list`: all available brand urlnames. Initialized lazily on first access.

`auth_info`: current authentication info of the client. Can be saved and passed to `__init__` later to reuse the authentication.

## About method arguments

### Enums
Several methods accept enums (`QuestionState`, `CommentType`, `RatingType` from `otvetmailru.models`) as argument. 
You can pass either a enum object or a string equal to its value there. For example, `client.iterate_questions(models.QuestionState.open)` is equivalent to `client.iterate_questions('A')`.

### Categories
If a method accepts categories, then you can pass a category object, its urlname, or its human-readable name. The following calls are equivalent:
* `client.iterate_questions(category=client.categories.by_id(1328))`
* `client.iterate_questions(category='internet')`
* `client.iterate_questions(category='Интернет')`

### Users
A user can be passed to a method as a user object itself (anything that inherits from `BaseUser`), as its id (int), or as None (then the authenticated user will be used, or an `OtvetArgumentError` will be raised if the client is not authenticated).## 

### Other API objects
* Poll option can be passed as a `PollOption` object or its id.
* Question can be passed as a `BaseQuestion` object or anything that inherits from it or its id.
* Answer can be passed as a `BaseAnswer` object or anything that inherits from it or its id.
* Comment can be passed as a `Comment` object or its id.
* Brand can be passed as a `BaseBrand` object or anything that inherits from it or its urlname.

### `step`

Iterations methods accept the `step` argument. They all yield lists of things, and `step` is a size of one list. The default value for it is a number used on the website itself.

## Read-only methods

### Questions

```python
iterate_questions([state=QuestionState.open, category, *, category_exclude, step=20, only_leaders=False])
```
Lists of questions, from new to old. Equivalent to scrolling down the main page or a category page. Yields lists of `QuestionPreview`.

`state`: state of the questions to fetch. 

`category`: category of the questions, all categories by default.

`category_exclude`: a string with comma-separated category ids that should be excluded, empty by default. This is passed directly to the API.

`only leaders`: whether to return only leader questions. 

```python
iterate_best_questions([category, *, step=20])
```
Lists of best questions, from new to old. Yields lists of `BestQuestionPreview`.

`category`: category of the questions, all categories by default.

```python
iterate_new_questions([state=QuestionState.open, category, *, category_exclude, step=20, delay=10, include_first_batch=True])
```
Yields lists of new questions (`QuestionPreview`) as they appear, works by polling the most recent questions every few seconds. Can skip some questions if they appear too fast.

`state`: state of the questions to fetch. 

`category`: category of the questions, all categories by default.

`category_exclude`: a string with comma-separated category ids that should be excluded, empty by default. This is passed directly to the API.

`delay`: number of seconds between API calls.

`include_first_batch`: if true, yields the first batch of questions that was fetched. If false, yields only questions that appear after the call.

```python
get_question(question[, answer_count=20])
```
Fetch a question. Equivalent to opening the question page. Returns `Question`.

`question`: question to fetch.

`answer_count`: number of answers to prefetch. Other answers can be iterated using the `iterate_answers` method.

```python
get_question_by_answer(answer)
```
Fetch a question by an answer to this question. Equivalent to opening the answer page. Returns `IncompleteQuestion` with `answers` field having only one answer.

`answer`: answer to the question to fetch.

```python
get_promoted_leader_questions([category])
```
Fetch the most recent promoted questions of the whole site or of a category. Returns a list of `QuestionPreview`.

`category`: category of the questions, all categories by default.

### Answers, votes, comments

```python
iterate_answers(question[, *, step=20, infinite=False, delay=10])
```
Yield lists of answers to a question (`Answer`). If a `Question` object containing some prefetched answers is given, then these answers are yielded as the first batch. 

`question`: the question.

`infinite`: yield new answers as they appear.

`delay`: interval between requests for infinite polling in seconds.

```python
iterate_votes(option[, *, step=20])
```
Yields lists of users (`PollUserPreview`) who voted for the  given poll option. 

`option`: the option.

```python
get_comments(reference[, reference_type])
```
Returns a list of all comments (`Comment`) to an answer or a poll.

`reference`: question or answer object or its id.

`reference_type`: type of the object, 'Q' or 'A', if an integer id is given.

### Likes

```python
iterate_question_likes(question[, *, step=20])
```
Yields lists of users (`SmallUserPreview`) who liked the question. 

`question`: question. 

```python
iterate_answer_likes(answer[, *, step=20])
```
Yields lists of users (`SmallUserPreview`) who liked the answer.

`answer`: answer.

### Search and similar questions

```python
get_similar_questions(query)
```
Returns a list of questions (`SimilarQuestionSearchResult`) similar to the query given. These questions are displayed on the question page on the website.

`query`: question text.

```python
get_search_suggestions(query)
```
Returns a list of search autocomplete suggestions for the given prefix as strings.

`query`: suggestion prefix.

```python
iterate_search(query[, sort_by_date=False, *, step=20, state, category, last_days, questions_only=False])
```
Yields lists of question search results (`QuestionSearchResult`).

`query`: search query.

`sort_by_date`: sort by date instead of relevance.

`state`: search only questions with this state.

`category`: search only in this category.

`last_days`: only return questions not older than this number of days.

`questions_only`: search only in question text.

### User rating

```python
iterate_all_time_user_rating([*, step=20])
```
Yields lists of users in the all-time user rating by points, from top to bottom.

```python
iterate_user_rating_by_answers([*, step=20])
```
Yields lists of users in the weekly user rating by the number of answers, from top to bottom.

```python
iterate_user_rating_by_best_answers([*, step=20])
```
Yields lists of users in the weekly user rating by the number of best answers, from top to bottom.

```python
iterate_user_rating_by_points(category[, *, step=20])
```
Yields lists of users in the weekly user rating by points, from top to bottom.

`category`: show the rating of the category instead of the global one, if given.

### User profile

```python
get_user([user])
```
Returns a `UserProfile` object for the user. Equivalent to opening the user's profile.

`user`: user to fetch, the authenticated user by default.

```python
iterate_user_questions([user, state, *, only_hidden=False, step=20])
```
Yields lists of questions (`UserQuestionPreview`) asked by the user, from new to old.

`user`: author of the questions, the authenticated user by default.

`state`: state of the questions, all by default.

`only_hidden`: show only hidden questions. Works only for getting your own questions.

```python
iterate_user_answers([user, only_best=False, *, step=20])
```
Yields lists of answers (`AnswerPreview`) given by the user, from new to old.

`user`: author of the answers, the authenticated user by default.

`only_best`: show only the answers marked as best.

```python
iterate_watching_questions([user, *, step])
```
Yields lists of questions (`MinimalQuestionPreview`) that the user has subscribed to.

`user`: user, the authenticated user by default.

```python
iterate_following([user, *, step])
```
Yields lists of users (`SmallUserPreview`) whom the given user follows.

`user`: user, the authenticated user by default.

```python
iterate_followers([user, *, step])
```
Yields lists of users (`FollowerPreview`) following the given user.

`user`: user, the authenticated user by default.

```python
iterate_blacklist([*, step])
```
Yields lists of blacklisted users. This method requires authentication.

### Brands

```python
get_brand(brand)
```
Returns a `BrandProfile` object.

`brand`: brand to fetch.

```python
get_brand_experts(brand)
```
Returns list of experts (`BrandUser`) of this brand.

```python
iterate_brand_questions(brand[, state, *, step=20])
```
Yields lists of questions (`UserQuestionPreview`) asked by the brand experts, from new to old.

`brand`: brand of authors of the questions.

`state`: state of the questions, all by default.

```python
iterate_brand_answers(brand[, only_best=False, *, step=20])
```
Yields lists of answers (`AnswerPreview`) given by the brand experts, from new to old.

`brand`: brand of authors of the answers.

`only_best`: show only the answers marked as best.

```python
iterate_brand_followers(brand[, *, step=20])
```
Yields lists of users (`FollowerPreview`) following the given brand.

### Other

```python
get_limits()
```
Returns daily limits as a `Limits` object. This method requires authentication.

```python
get_settings()
```
Returns current user settings as a `Settings` object. This method requires authentication.

## Write methods

All methods in this section require authentication.

### Questions

```python
add_question(category, title[, text, *, allow_comments=True, watch=True])
```
Ask a question. Returns an id of the newly asked question.

`category`: a category where the question will be placed. Cannot be a read-only category or a category with subcategories.

`title`: question title.

`text`: question text, empty by default.

`allow_comments`: allow comments to answers.

`watch`: receive notifications about new answers.

```python
add_poll(category, title, poll_options[, text, allow_multiple=False, *, allow_comments=True, watch=True])
```
Create a poll. Returns an id of the newly asked question.

`category`: a category where the question will be placed. Cannot be a read-only category or a category with subcategories.

`title`: poll title.

`poll_options`: list of poll options (strings).

`text`: poll text, empty by default.

`allow_multiple`: allow multiple choice.

`allow_comments`: allow comments to answers.

`watch`: receive notifications about new answers.

```python
edit_question(question[, category, title, text, poll_options])
```
Edit a question or a poll. All arguments besides the first one are optional and are not changed if not given. Returns an edited `Question` object.

`question`: question to edit. If it is not a `Question` instance, additional request will be made to fetch its current state.

`category`: a new category for the question.

`title`: new question title.

`text`: new question text. 

`poll_options`: new poll options (list of strings). Should have the same length as the existing option list.

```python
add_question_addition(question, text)
```
Make an addition to a question. Returns an id of the created addition.

`question`: your question.

`text`: addition text.

```python
watch_question(question[, drop=False])
```
Receive notifications when new answers to a question are given.

`question`: question.

`drop`: remove the question from the watchlist instead of adding to it.

```python
recommend_to_golden(question)
```
Recommend a question to the golden questions category.

`question`: question.

```python
report_question(question, reason)
```
Report abuse.

`question`: question.

`reason`: report reason, string (from `models.AbuseReason` or custom).

### Answers

```python
add_answer(question, text)
```
Answer a question. Returns newly created answer id.

`question`: question to answer.

`text`: answer text.

```python
edit_answer(question, answer, text)
```
Edit an answer. 

`question`: question where the answer belongs.

`answer`: answer to edit.

`text`: new answer text.

```python
vote_for_best_answer(question, answer)
```
Vote for the best answer in a question in 'voting' state.

`question`: question.

`answer`: answer to vote for.

```python
choose_best_answer(answer)
```
Choose the best answer in your question.

`answer`: answer to mark as best.

```python
thank_answer(answer)
```
Like an answer to your question to give its author some points. This action cannot be undone.

`answer`: answer to like.

```python
hide_answer(answer[, revert=False])
```
Mark an answer to your question as useless.

`answer`: answer to hide.

`revert`: unhide a previously hidden answer.

```python
report_answer(answer, reason)
```
Report abuse.

`answer`: answer.

`reason`: report reason, string (from `models.AbuseReason` or custom).

### Votes, comments

```python
add_answer_comment(answer, text[, reply_comment])
```
Comment an answer. Returns newly added comment id.

`answer`: answer to comment.

`text`: comment text.

`reply_comment`: comment to reply to, if given.

```python
add_poll_comment(question, text[, reply_comment])
```
Comment a poll. Returns newly added comment id.

`question`: question with a poll to comment.

`text`: comment text.

`reply_comment`: comment to reply to, if given.

```python
vote_in_poll(question, options)
```
Vote in a poll.

`question`: question with a poll.

`options`: list of selected options. Must have length 1 if the poll doesn't allow multiple choice.

```python
report_comment(comment, reason)
```
Report abuse.

`comment`: comment (not id, only `models.Comment` is accepted).

`reason`: report reason, string (from `models.AbuseReason` or custom).

### Likes

```python
like_question(question[, remove=False])
```
Like a question.

`question`: question to like.

`remove`: remove an old like.

```python
like_answer(answer[, remove=False])
```
Like an answer. Doesn't work well with answers to your questions, use `thank_answer` for them instead.

`answer`: answer to like.

`remove`: remove an old like.

### Users

```python
follow_user(user[, unfollow=False])
```
Follow a user to receive notifications about their actions.

`user`: user to follow.

`unfollow`: unfollow the user instead of following.

```python
remove_follower(user)
```
Remove a user from your followers.

`user`: follower to remove.

```python
blacklist_user(user[, remove=False])
```
Add a follower to blacklist.

`user`: follower to blacklist.

`remove`: remove the user from blacklist instead.

### Other

```python
set_is_adult_flag()
```
Set is_adult profile flag to access adult categories.

## Low-level paging methods

Methods in this section fetch one page of different paginated lists. They are used by iteration methods described later. You can also call them by yourself if you want.

```python
get_questions_page([state=QuestionState.open, category, step=20, offset, lastid, category_exclude, only_leaders=False])
```
Questions from the main page or a category page. Returns a list of `QuestionPreview`.

```python
get_best_questions_page([category, step=20, offset, lastid])
```
Best questions from the main page or a category page. Returns a list of `BestQuestionPreview`.

```python
get_user_questions_page([user, state, only_hidden=False, step=20, offset=0])
```
Questions of a user. Returns a list of `UserQuestionPreview`

```python
get_brand_questions_page(brand[, state, step=20, offset=0])
```
Questions of brand experts. Returns a list of `UserQuestionPreview`

```python
get_votes_page(option[, step=20, offset])
```
Votes for an option in a poll. Returns a list of `PollUserPreview`.

```python
get_more_answers_page(question[, step=20, offset, sort=1])
```
Question answers. Returns a list of `Answer`.

```python
get_user_answers_page([user, only_best=False, step=20, offset])
```
Answers of a user. Returns a list of `AnswerPreview`.

```python
get_brand_answers_page(brand[, only_best=False, step=20, offset])
```
Answers of brand experts. Returns a list of `AnswerPreview`.

```python
get_watching_questions_page([user, step=20, offset])
```
Questions watched by a user. Returns a list of `MinimalQuestionPreview`.

```python
get_likes_page(id, is_answer[, step, offset])
```
Users who liked a question or an answer. Returns a list of `SmallUserPreview`.

```python
get_user_rating_page([rating_type='points', category, all_time=False, step=20, offset])
```
User rating. Returns a list of `User`.

```python
get_search_page(query[, sort_by_date=False, step=20, offset, state, category, last_days, questions_only=False])
```
Question search. Returns a list of `QuestionSearchResult`.

```python
get_followers_page([user, reverse=False, step=20, offset])
```
Followers of a user or those whom a user follows. Returns a list of `SmallUserPreview` if `reverse` is true, a list of `FollowerPreview` otherwise.

```python
get_brand_followers_page(brand[, reverse=False, step=20, offset])
```
Followers of a brand. Returns a list of `FollowerPreview`.

```python
get_blacklist_page([step=20, offset])
```
Blacklisted users. Authentication is required to call this method. Returns a list of `SmallUserPreview`.