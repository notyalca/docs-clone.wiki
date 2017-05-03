## DNS
All Unity APIs live under the same DNS entry for each environment.  
Dev: unityapi.dev.shuttercorp.net  
QA: unityapi.qa.shuttercorp.net  
Prod: unityapi.shuttercorp.net

## Naming Constraints
URLs must conform to the [Unity naming rules for URL segments and parameters](https://github.shuttercorp.net/api-team/unity-docs/wiki/Naming#url-segments-url-parameters-query-parameters).

## Hierarchy
URL segments further to the right should be logically _contained_ or _owned_ by the URL segments to the left. 

For example, `/apartments/{apartment_id}/cats` is correct, because apartments can contain cats. `/cats/{cat_id}/apartments` is incorrect, because cats (probably) do not contain or own apartments.

## Pre-existing Routes
New routes must take pre-existing routes into consideration.

For example, `/users/{user_id}/phones` should not be created if `/users/{user_id}/telephone_numbers` already exists. And `/images/{image_id}` should not be created if `/photos/{photo_id}` exists.
