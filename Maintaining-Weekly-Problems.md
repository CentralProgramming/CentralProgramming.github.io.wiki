# Using phpMyAdmin

After accessing cPanel, scroll down to the Databases subsection.

[[images/sql/finding-phpmyadmin.png|Finding phpMyAdmin]]


Once you've been redirected, you can select the database `cpc_db` through the sidebar or the database tab.

[[images/sql/phpmyadmin-home.png|phpMyAdmin Main Page]]


To execute commands, you'll need to go to the SQL tab.

[[images/sql/phpmyadmin-database.png|phpMyAdmin Database Page]]

[[images/sql/sql-queries-page.png|SQL Queries Page]]


___
# Leaderboard
## Adding User
Copy and paste the following, replacing the \*text\* with the corresponding values:
```
INSERT INTO leaderboard
VALUES ("*username*", *points (int)*);
```

**Example**:

[[images/sql/add-user-query.png|Adding a User Example]]

## Updating Points
Copy and paste the following, replacing the \*text\* with the corresponding values:
```
UPDATE leaderboard
SET score = *points (int)*
WHERE user = "*username you're updating*";
```

**Example**:

[[images/sql/update-leaderboard-query.png|Updating Leaderboard Example]]


___
# Weekly Problems
## Adding a Problem
Copy and paste the following, replacing the \*text\* with the corresponding values:
```
INSERT INTO past_probs (Prob_Date, Name, URL, Points, Time_Limit, Author, Description)
VALUES ('year-month-day', "*name*", "*end of url*", *points (int)*, *time limit (int)*, "*author*", "*description*”);
```

> \*end of url\* is whatever is after *dmoj.ca/problem/*

> To escape characters like quotes, use a back slash

**Example**:

[[images/sql/add-problem-query.png|Adding a Problem Example]]