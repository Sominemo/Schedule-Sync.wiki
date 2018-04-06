# Requirements
- PHP 7.0+
- MySQL server

# SQL
Execute SQL queries from [sql folder][1], it will create 3 tables: 
- **api_report**: saves all API in/out data, time, speed of running. This feature activates via `$report_enabled` variable in [api.php][2];
- **tokens**: saves access tokens for API;
- **users**: saves basic user data.

# Connect to DB
You can easily set up DB connection in [db.php][3]. Just insert your credentials into `define()` functions. 


[1]: https://github.com/Sominemo/Schedule-Sync/tree/master/sql
[2]: https://github.com/Sominemo/Schedule-Sync/blob/master/method/inc/api.php
[3]: https://github.com/Sominemo/Schedule-Sync/blob/master/method/inc/classes/db.php