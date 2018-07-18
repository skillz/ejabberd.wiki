# Ejabberd DB config
* Go to https://github.com/skillz/puppet-skillz/blob/qa/hieradata/role/ejabberd.json in the corresponding environment (qa, staging, prod) to get the host, user, and password

# Queries to Run
* To get the timestamp, user_id, game_id for chat messages for all chat messages (private messages don't have game ids)

`select created_at as timestamp, bare_peer as user_id, '' as game_id from archive where username LIKE '%-%' UNION
select created_at as timestamp, bare_peer as user_id, username as game_id from archive where username NOT LIKE '%-%';`

* To get the timestamp, user_id, room, and message for all chat messages that are public 

`select created_at as timestamp, bare_peer as user_id, username as game_id, txt as message from archive where username NOT LIKE '%-%';`

# Export as CSV
On Sequel Pro, click the gear icon under the result of the query to export the results