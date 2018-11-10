## endpoint: 172.20.39.62:8080

### POST /blogger 
* req: name, channel_link
* resp: id
### POST /content
* req: type, url, blogger_id, views(optional), likes(optional), dislikes(optional)
* resp: id 
### POST /links
* req: description, content_id, blogger_id, long, short(optional), clicks(optional)
* resp: id, description, sponsor_id, short
### POST /links/batch
* req: [description, content_id, blogger_id, long, short(optional), clicks(optional)]
* resp: [id, description, sponsor_id, short]
### POST /click
* req: link_id, time
* resp: id
