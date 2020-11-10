
# Postgres Database Schema 

## Users

|Column Name|Data Type|Details
------------|---------|--------
id|integer|primary key
username|string|not null, indexed, unique
email|string|not null, indexed, unique
password_digest|string|not null
session_token|string|not null, indexed, unique
create_at|datetime|not null
update_at|datetime|not null

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Comments/Reviews

|Column Name|Data Type|Details
------------|---------|--------
id|integer|primary key
comment|string|not null
rating|integer|not null
author_id|integer|not null, indexed, unique
product_id|integer|not null, indexed, unique
create_at|datetime|not null
update_at|datetime|not null

* author_id references to `users`

## Product

|Column Name|Data Type|Details
------------|---------|--------
id|integer|primary key
product_name|string|not null
description|string|not null
price|integer|not null
image_url|string| not null
seller_id|integer|not null, indexed, unique
create_at|datetime|not null
update_at|datetime|not null

* seller_id references to `users`

## Cart
|Column Name|Data Type|Details
------------|---------|--------
id|integer|primary key
product_id|integer|not null, indexed, unique
buyer_id|integer|not null, indexed, unique
total_cost|integer|not null
quantity|integer| not null
create_at|datetime|not null
update_at|datetime|not null

* buyer_id references to `users`
* product_id references to `product`