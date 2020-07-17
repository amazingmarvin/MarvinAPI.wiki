First grab your `databaseUri`, `databaseUser`, and `databasePassword` [here](https://app.amazingmarvin.com/pre?api).

Then use the [couchdb API](https://docs.couchdb.org/en/stable/api/index.html) to get it done.

You'll find all your items in a single database.  All items have `_id` and `_rev` from couchdb which are used to uniquely identify items and handle conflicts (couchdb is a many-master system).

# db attribute

Each item has `db` which tells you what type of item it is.  Here is a list of all possible `db` values, along with a quick description and how stable the API is.  We try as much to be backward and forward compatible as possible since there are no database migrations.  So new fields may be added, but what's there won't change (on purpose) unless it's very necessary.

```
> grep -h 'export const' src/common/collections/* | awk '{ print $5 }' | tr -d ';'
"Categories" # Category and Project data (stable)
"DayItems" # Day notes, etc. (stable)
"Events" # Calendar events and all-day items (somewhat stable)
"Goals" # Upcoming feature (very unstable)
"Habits" # Upcoming feature (very unstable)
"PlannerItems" # time blocks (stable)
"ProfileItems" # user settings (stable)
"RecurringTasks" # (stable)
"Rewards" # Upcoming feature (very unstable)
"SavedItems" # Saved items data (stable)
"SmartLists" # Smart list data (stable)
"Sprints" # (very unstable)
"Tasks" # Task data (stable)
"TimeData" # unused legacy data
```

# Other attributes

For documentation of these item types, see [[Marvin data types]].