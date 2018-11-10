## endpoint: 172.20.39.62:8080

* POST /blogger 
1. req: name, channel_link
1. resp: id
* POST /content
1. req: type, url, blogger_id, views, likes, dislikes
1. resp: id 
* POST /links
1. req: description, content_id, blogger_id, long, short(optional), clicks
1. resp: id, short
* POST /links/batch
1. req: [description, content_id, blogger_id, long, short(optional), clicks]
1. resp: [id, short]