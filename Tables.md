```
create table public.bloggers (
	id SERIAL PRIMARY KEY,
	pass VARCHAR(32) default null,
	name VARCHAR(128) default null,
	channel_link TEXT not null,
	channel_pic_url TEXT default null,
	subscribers INT default 0
)

create table public.links (
	id SERIAL primary key,
	description TEXT default null,
	content_id INT not null,
	blogger_id INT not null,
	sponsor_id INT not null,
	short TEXT not null,
	long TEXT not null,
	long_domain VARCHAR(128) not null,
	clicks INT default 0,
	status VARCHAR(32) default null
)


create table public.content (
	id SERIAL primary key,
	type VARCHAR(64) default null,
	url text not null,
	picurl text default null,
    name text default null,
	blogger_id INT not null,
	views INT default 0,
	likes INT default 0,
	dislikes INT default 0
)

create table public.sponsor (
	id SERIAL primary key,
	name VARCHAR(128) default null,
	domain VARCHAR(256) not null,
	about TEXT default null
)


create table public.clicks (
	id SERIAL primary key,
	link_id INT not null,
	time bigint not null
)
```