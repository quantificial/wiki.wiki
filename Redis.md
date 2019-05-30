## Commands

GET<key>

SET <key> <value>

### increase the count of the key and it's atomic

INCR <key>

### expire after 120 seconds

EXPIRE <key> 120

### check the remaining time of the key

TTL <key>

### push to the list

RPUSH <key> <value>

LPUSH <key> <value>

LRANGE <KEY> start end, example, LRANGE key 0 -1, -1 mean to the end of the list

### add to set and remove from set

SADD <key> <value>

SREM <key> <value>'

## Resources

Redis Usage

https://www.itcodemonkey.com/article/2208.html
