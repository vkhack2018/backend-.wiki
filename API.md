## endpoint: 172.20.39.62:8080

1. POST /blogger
  req: name, channel_link
  resp: id
1. POST /content
  req: type, url, blogger_id, views, likes, dislikes
  resp: id 
1). POST /links
  req: description, content_id, blogger_id, long, short(optional), clicks
  resp: id, short
1). POST /links/batch
  req: [description, content_id, blogger_id, long, short(optional), clicks]
  resp: [id, short]