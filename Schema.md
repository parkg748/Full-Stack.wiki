# users
Column Name     |  Data Type   |  Details
----------------|--------------|-----------
id              |integer       |not null, primary key
username        |string        |not null, indexed, unique
password        |string        |not null
password_digest |string        |not null
session_token   |string        |not null, indexed, unique
created_at      |datetime      |not null
updated_at      |datetime      |not null

# projects

Column Name     |  Data Type   |  Details
----------------|--------------|-----------
id              |integer       |not null, primary key
title           |string        |not null
category        |string        |not null
location        |string        |not null
user_id         |integer       |not null, indexed
created_at      |datetime      |not null
updated_at      |datetime      |not null
* `user_id` references `users`

# rewards

Column Name     |  Date Type   |  Details
----------------|--------------|-----------
id              |integer       |not null, primary key
title           |string        |not null
project_id      |integer       |not null, indexed
created_at      |datetime      |not null
updated_at      |datetime      |not null
* `project_id` references `projects`

# comments

Column Name     |  Date Type   |  Details
----------------|--------------|-----------
id              |integer       |not null, primary key
body            |string        |not null
user_id         |integer       |not null, indexed
project_id      |integer       |not null, indexed
update_id       |integer       |not null, indexed
created_at      |datetime      |not null
updated_at      |datetime      |not null
* `user_id` references `users`
* `project_id` references `projects`

# updates

Column Name     |  Date Type   |  Details
----------------|--------------|-----------
id              |integer       |not null, primary key
title           |string        |not null
body            |string        |not null
user_id         |integer       |not null, indexed
project_id      |integer       |not null, indexed
created_at      |datetime      |not null
updated_at      |datetime      |not null
* `user_id` references `users`
* `project_id` references `projects`