# Database Schema

## Users
* id::serial
* username::text
* email::text
* password::text
* default_location::point
* join_date::timestamp

## Pages
* id::serial
* title::text
* slug::text
* category_id::int
* description::text
* user_id::int
* date_created::timestamp
* location::point
* address::text

## Categories
* id::serial
* name::text

## Posts
* id::serial
* user_id::int
* page_id::int
* body::text

## Communities
* id::serial
* name::text

## Community_membership
* user_id::int
* community_id::int