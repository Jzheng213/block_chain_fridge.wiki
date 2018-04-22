#Main Tables

## Users:


| *type* | *label* | *conditions* |
|---------------|---------------|---------------|
| t.integer |  id  | null: false |
| t.string | email | null: false |
| t.string | first_name | null: false |
| t.string | last_name | null: false |
| t.string | password_digest | null: false |
| t.string | session_token | null: false |
| t.string | location | null: false |

## Ingredients:

| *type* | *label* | *conditions* |
|---------------|---------------|---------------|
| t.integer |  id  | null: false |
| t.string | name | null: false |
| t.string | description |         |
| t.string | "image_file_name" |
| t.string | "image_content_type" |
| t.integer | "image_file_size" |


## Recipe:

| *type* | *label* | *conditions* |
|---------------|---------------|---------------|
| t.integer |  id  | null: false |
| t.integer | author_id | ok to be null |
| t.string| name | null: false|
| t.string | directions | null: false |

## Pantry:

| *type* | *label* | *conditions* |
|---------------|---------------|---------------|
| t.integer |  id  | null: false |
| t.integer | user_id | null: false |
| t.string | name | null: false |




## GroceryList:

| *type* | *label* | *conditions* |
|---------------|---------------|---------------|
| t.integer |  id  | null: false |
| t.integer | user_id | null: false |

## Ingredient-list

| *type* | *label* | *conditions* |
|---------------|---------------|---------------|
| t.integer | id | null: false |
| t.integer | ingredient_id | null: false |
| t.integer | list_id | polymorphic: true, null: false |
| t.char | list_type | polymorphic: true, null: false, only in: [G, P, R] |

-----------------------------------

# Join Tables

## Saved Recipes:

| *type* | *label* | *conditions* |
|---------------|---------------|---------------|
| t.integer |  id  | null: false |
| t.integer | user_id | null: false |
| t.integer | recipe_id | null: false |
