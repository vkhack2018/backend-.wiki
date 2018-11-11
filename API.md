## endpoint: 172.20.39.62:8080

### POST /blogger 
* req: name, channel_link, channel_pic_url(optional), subscribers(optional)
* resp: id
### POST /content
* req: type, url, picurl(optional), blogger_id, views(optional), likes(optional), dislikes(optional), name(optional)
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
### POST /click/batch
* req: [link_id, time]
* resp: [id]

***

***

### GET /blogger/${bloggerId}/content 
* resp example: 
```
{
	"id": 45,
	"name": "RC School models",
	"channel_link": "https://www.youtube.com/channel/UCrRvbjv5hR1YrRoqIRjH3QA",
	"content": [{
		"id": 484,
		"type": "video",
		"url": "https://www.youtube.com/watch?v=OJ__UCTw5fs",
		"views": 12342,
		"likes": 446,
		"dislikes": 11,
		"links": [{
			"id": 2516,
			"short": "https://goo.gl/RWyPpN",
			"long": "https://www.banggood.com/ru/Caddx-Turtle-FOV-145-Degree-Super-WDR-Mini-FPV-Camera-1080P-60fps-DVR-HD-Recording-OSD-for-RC-Drone-p-1320281.html?utm_source=Youtube&utm_medium=cussku&utm_campaign=436908_1205053&utm_content=10344&p=6Q0405436908201402OK",
			"clicks": 1972
		}, {
			"id": 2517,
			"short": "https://goo.gl/TLM55a",
			"long": "https://www.banggood.com/RunCam-Split-Mini-FOV-130-Degree-1080P60fps-WDR-Low-Latency-FPV-Camera-for-RC-Drone-p-1248767.html?utm_source=Youtube&utm_medium=cussku&utm_campaign=436908_1205053&utm_content=10344&p=6Q0405436908201402OK",
			"clicks": 759
		}, {
			"id": 2518,
			"short": "https://goo.gl/rLqxbR",
			"long": "https://www.banggood.com/RunCam-Split-2-FOV-130-Degree-1080P60fps-HD-Recording-Plus-WDR-FPV-Camera-NTSCPAL-Switchable-p-1212031.html?utm_source=Youtube&utm_medium=cussku&utm_campaign=436908_1205053&utm_content=10344&p=6Q0405436908201402OK",
			"clicks": 429
		}]
	}, {
		"id": 485,
		"type": "video",
		"url": "https://www.youtube.com/watch?v=x3Sk0TEoeGA",
		"views": 4773,
		"likes": 269,
		"dislikes": 7,
		"links": [{
			"id": 2519,
			"short": "https://goo.gl/xgDQP1",
			"long": "https://www.banggood.com/FrSky-Taranis-X-LITE-2_4GHz-ACCST-16CH-RC-Transmitter-Red-Black-for-RC-Racing-Drone-p-1257443.html?utm_source=Youtube&utm_medium=cussku&utm_campaign=436908_1205053&utm_content=10344&p=6Q0405436908201402OK",
			"clicks": 79
		}, {
			"id": 2520,
			"short": "https://goo.gl/eNw75P",
			"long": "https://www.banggood.com/FrSky-ACCST-Taranis-Q-X7-Transmitter-2_4G-16CH-White-Black-International-Version-p-1196246.html?utm_source=Youtube&utm_medium=cussku&utm_campaign=436908_1205053&utm_content=10344&p=6Q0405436908201402OK",
			"clicks": 63
		}, {
			"id": 2521,
			"short": "https://goo.gl/AdThdh",
			"long": "https://www.banggood.com/Original-FrSky-2_4G-16CH-ACCST-Taranis-X9D-Plus-Transmitter-Carton-Package-p-1121799.html?utm_source=Youtube&utm_medium=cussku&utm_campaign=436908_1205053&utm_content=10344&p=6Q0405436908201402OK",
			"clicks": 48
		}, {
			"id": 2522,
			"short": "https://goo.gl/rZGEBM",
			"long": "https://www.banggood.com/FrSky-R-XSR-Ultra-SBUS-CPPM-D16-16CH-Mini-Redundancy-Receiver-1-5g-for-RC-Multirotor-FPV-Racing-Drone-p-1186057.html?utm_source=Youtube&utm_medium=cussku&utm_campaign=436908_1205053&utm_content=10344&p=6Q0405436908201402OK",
			"clicks": 68
		}]
	}]
}
```
### GET /content/${contentId} 
* resp example: 
```
{
	"id": 179,
	"type": "video",
	"url": "https://www.youtube.com/watch?v=mx43f3TjLGk",
	"views": 4986,
	"likes": 215,
	"dislikes": 18,
	"clicks_sum": 1240,
	"links_count": 4,
	"links": [{
		"id": 606,
		"short": "https://goo.gl/AHfrZZ",
		"long": "https://www.banggood.com/Realacc-UXII-5_8G-1_6dBi-RHCPLHCP-TXRX-FPV-Antenna-SMARP-SMA-Male-p-1221550.html?p=6Q0405436908201402OK",
		"clicks": 460
	}, {
		"id": 607,
		"short": "https://goo.gl/JbCg5t",
		"long": "https://www.banggood.com/Realacc-RHCP-Super-mini-AXII-Stubby-5_8GHz-1_6dBi-Antenna-For-TX-RX-Fatshark-Goggles-p-1221877.html?p=6Q0405436908201402OK",
		"clicks": 324
	}, {
		"id": 608,
		"short": "https://goo.gl/8jx6Jo",
		"long": "https://www.banggood.com/Realacc-UXII-Stubby-RHCP-U_FLIPEX-IPX-5_8GHz-1_6dBi-Super-Mini-Antenna-For-TX-RX-Fatshark-Goggles-R-p-1256043.html?p=6Q0405436908201402OK",
		"clicks": 237
	}, {
		"id": 609,
		"short": "https://goo.gl/zfZDeg",
		"long": "https://www.banggood.com/Realacc-UXII-5_8G-1_6dBi-MMCX-StraightMMCX-90-Degree-RHCP-FPV-Antenna-p-1256003.html?p=6Q0405436908201402OK",
		"clicks": 219
	}]
}
```
### GET /sponsor/${sponsorId}/top 
* resp example:
```
{
	"id": 95,
	"name": "ALIEXPRESS",
	"domain": "aliexpress.com",
	"bloggers": [{
		"id": 9,
		"name": "Anik FPV",
		"channel_link": "https://www.youtube.com/channel/UC29J5CXmsnqX7JPAzlU9yCQ",
		"channel_pic_url": "https://yt3.ggpht.com/a-/AN66SAy95LHre8r_QGuLXNzubPSsQKbOBgK25hkg=s800-mo-c-c0xffffffff-rj-k-no",
		"subscribers": 11639,
		"total_clicks": 128689
	}, {
		"id": 10,
		"name": "RC School models",
		"channel_link": "https://www.youtube.com/channel/UCrRvbjv5hR1YrRoqIRjH3QA",
		"channel_pic_url": "https://yt3.ggpht.com/a-/AN66SAx8MnkRDKHYgQ6tFKirL5VfMN4K_rd62J9pBw=s800-mo-c-c0xffffffff-rj-k-no",
		"subscribers": 39065,
		"total_clicks": 33503
	}]
}
```
