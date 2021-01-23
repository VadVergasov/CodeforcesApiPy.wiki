# Table of Contents

* [api\_requests](#api_requests)
  * [CodeforcesApi](#api_requests.CodeforcesApi)
    * [\_\_init\_\_](#api_requests.CodeforcesApi.__init__)
    * [blog\_entry\_comments](#api_requests.CodeforcesApi.blog_entry_comments)
    * [blog\_entry\_view](#api_requests.CodeforcesApi.blog_entry_view)
    * [contest\_hacks](#api_requests.CodeforcesApi.contest_hacks)
    * [contest\_list](#api_requests.CodeforcesApi.contest_list)
    * [contest\_rating\_changes](#api_requests.CodeforcesApi.contest_rating_changes)
    * [contest\_standings](#api_requests.CodeforcesApi.contest_standings)
    * [contest\_status](#api_requests.CodeforcesApi.contest_status)
    * [problemset\_problems](#api_requests.CodeforcesApi.problemset_problems)
    * [problemset\_recent\_status](#api_requests.CodeforcesApi.problemset_recent_status)
    * [recent\_actions](#api_requests.CodeforcesApi.recent_actions)
    * [user\_blog\_entries](#api_requests.CodeforcesApi.user_blog_entries)
    * [user\_friends](#api_requests.CodeforcesApi.user_friends)
    * [user\_info](#api_requests.CodeforcesApi.user_info)
    * [user\_rated\_list](#api_requests.CodeforcesApi.user_rated_list)
    * [user\_rating](#api_requests.CodeforcesApi.user_rating)
    * [user\_status](#api_requests.CodeforcesApi.user_status)
* [parse\_methods](#parse_methods)
  * [CodeforcesParser](#parse_methods.CodeforcesParser)
    * [\_\_init\_\_](#parse_methods.CodeforcesParser.__init__)
    * [get\_solution](#parse_methods.CodeforcesParser.get_solution)
    * [get\_tags](#parse_methods.CodeforcesParser.get_tags)
* [\_\_init\_\_](#__init__)
* [api\_request\_maker](#api_request_maker)
  * [CodeforcesApiRequestMaker](#api_request_maker.CodeforcesApiRequestMaker)
    * [\_\_init\_\_](#api_request_maker.CodeforcesApiRequestMaker.__init__)
    * [generate\_request](#api_request_maker.CodeforcesApiRequestMaker.generate_request)
    * [check\_return\_code](#api_request_maker.CodeforcesApiRequestMaker.check_return_code)
    * [renew\_rand](#api_request_maker.CodeforcesApiRequestMaker.renew_rand)

<a name="api_requests"></a>
# api\_requests

The main class for the API requests.

<a name="api_requests.CodeforcesApi"></a>
## CodeforcesApi Objects

```python
class CodeforcesApi(CodeforcesApiRequestMaker)
```

Class for using official API requests.

<a name="api_requests.CodeforcesApi.__init__"></a>
#### \_\_init\_\_

```python
 | __init__(api_key=None, secret=None, random_number=1000000, method="POST")
```

Initializing class. All we will need is a session to optimize performance.

<a name="api_requests.CodeforcesApi.blog_entry_comments"></a>
#### blog\_entry\_comments

```python
 | blog_entry_comments(blog_entry_id)
```

Get blogEntry.commnets for blog, blog_entry_id required.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.blog_entry_view"></a>
#### blog\_entry\_view

```python
 | blog_entry_view(blog_entry_id)
```

Get blogEntry.view for blog, blog_entry_id required.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.contest_hacks"></a>
#### contest\_hacks

```python
 | contest_hacks(contest_id)
```

Get contest.hacks for contest, contest_id required.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.contest_list"></a>
#### contest\_list

```python
 | contest_list(gym=False)
```

Get all contests you can get all gym by gym parameter.

Returns parsed response from codeforces.com

<a name="api_requests.CodeforcesApi.contest_rating_changes"></a>
#### contest\_rating\_changes

```python
 | contest_rating_changes(contest_id)
```

Get contest.ratingChanges for the contest, contest_id required.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.contest_standings"></a>
#### contest\_standings

```python
 | contest_standings(contest_id, start=-1, count=-1, handles=[""], room=-1, show_unofficial=False)
```

Get contest.standings for contest, contest_id required.

From is replaced with a start, because from is reserved python word.

count defines how many submits will be returned.

handles should be a list of handles to get (max 10000).

room is the number of the room which is needed.

show_unofficial is used for adding or removing not official participants.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.contest_status"></a>
#### contest\_status

```python
 | contest_status(contest_id, handle="", start=-1, count=-1)
```

Get contest.status for contest, contest_id required.

From is replaced with a start, because from is reserved python word.

count defines how many submits will be returned.

handle is used for specifying a user.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.problemset_problems"></a>
#### problemset\_problems

```python
 | problemset_problems(tags=[""], problemset_name="")
```

Get problemset.problems.

tags is a list of tags for tasks.

problemset_name is a string with an additional archive name. For example 'acmsguru'.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.problemset_recent_status"></a>
#### problemset\_recent\_status

```python
 | problemset_recent_status(count, problemset_name="")
```

Get problemset.recentStatus.

count is the number of returned submits, up to 1000.

problemset_name is a string with an additional archive name.

For example 'acmsguru'.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.recent_actions"></a>
#### recent\_actions

```python
 | recent_actions(max_count=100)
```

Get recentActions.

max_count is the number of returned actions.

max_count should be less or equal to 100.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.user_blog_entries"></a>
#### user\_blog\_entries

```python
 | user_blog_entries(handle)
```

Get user.blogEntries.

handle is required.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.user_friends"></a>
#### user\_friends

```python
 | user_friends(only_online=False)
```

Get user.friends.

Auth is required for this method, so create a class instance with api_key and secret.

only_online should be boolean.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.user_info"></a>
#### user\_info

```python
 | user_info(handles)
```

Get user.info.

handles should be a list of users, up to 10000.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.user_rated_list"></a>
#### user\_rated\_list

```python
 | user_rated_list(active_only=False)
```

Get user.ratedList.

active_only is used to show only users, which participated last month.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.user_rating"></a>
#### user\_rating

```python
 | user_rating(handle)
```

Get user.rating.

handle should be a string.

Returns parsed response from codeforces.com.

<a name="api_requests.CodeforcesApi.user_status"></a>
#### user\_status

```python
 | user_status(handle, start=-1, count=-1)
```

Get user.status.

handle is required.

From was replaced with a start because from is reserved python word.

count is the number of attempts to return.

Returns parsed response from codeforces.com.

<a name="parse_methods"></a>
# parse\_methods

Parse methods from codeforces.com

<a name="parse_methods.CodeforcesParser"></a>
## CodeforcesParser Objects

```python
class CodeforcesParser()
```

<a name="parse_methods.CodeforcesParser.__init__"></a>
#### \_\_init\_\_

```python
 | __init__()
```

Initializing class. All we will need is a session to optimize performance.

<a name="parse_methods.CodeforcesParser.get_solution"></a>
#### get\_solution

```python
 | get_solution(contest_id, submit_id)
```

Returns source code for specified submit.

contest_id is the id of contest.

submit_id is the id of sumbission.

<a name="parse_methods.CodeforcesParser.get_tags"></a>
#### get\_tags

```python
 | get_tags(contest_id, index, include_rating=False)
```

Get tags of the given problem.

contest_id is the number of the contest.

index is the number of the problem, better to be a capital letter. Also could be an integer or lowercase letter.

include_rating is bool which indicates include or not task rating.

<a name="__init__"></a>
# \_\_init\_\_

Importing all classes from modules

<a name="api_request_maker"></a>
# api\_request\_maker

Class for generating request URLs, which includes working with random, unpacking parameters, calculating hashes.

<a name="api_request_maker.CodeforcesApiRequestMaker"></a>
## CodeforcesApiRequestMaker Objects

```python
class CodeforcesApiRequestMaker()
```

<a name="api_request_maker.CodeforcesApiRequestMaker.__init__"></a>
#### \_\_init\_\_

```python
 | __init__(api_key=None, secret=None, random_number=1000000)
```

Initializes main variables: api_key, secret, random (default is between 1
and 1000000 unless specified)

<a name="api_request_maker.CodeforcesApiRequestMaker.generate_request"></a>
#### generate\_request

```python
 | generate_request(method_name, **fields)
```

Generates request URL and data for API.

<a name="api_request_maker.CodeforcesApiRequestMaker.check_return_code"></a>
#### check\_return\_code

```python
 | check_return_code(response)
```

Checks if a returned response is OK.

If not OK Exception will be raised will additional info.

<a name="api_request_maker.CodeforcesApiRequestMaker.renew_rand"></a>
#### renew\_rand

```python
 | renew_rand(random_number=1000000)
```

It's recommended that you renew your apiSig for each request
default is between 100000 and 1000000 unless specified)

