Schema

# Users 

| Column Name | Date Type | Detail | 
|-|-|-|
|id|integer|not null, primary key|
|email|string|not null, indexed, unique|
|first_name|string|not null|
|last_name|string|not null|
|Date_of_birth|string|not null|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|