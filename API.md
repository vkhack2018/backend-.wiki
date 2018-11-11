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
	"id": 2,
	"name": "GEARBEST",
	"domain": "gearbest.com",
	"bloggers": [{
		"id": 1,
		"name": "Anik FPV",
		"channel_link": "https://www.youtube.com/channel/UC29J5CXmsnqX7JPAzlU9yCQ",
		"channel_pic_url": "https://yt3.ggpht.com/a-/AN66SAy95LHre8r_QGuLXNzubPSsQKbOBgK25hkg=s800-mo-c-c0xffffffff-rj-k-no",
		"subscribers": 11640,
		"total_links": 1496,
		"sponsor_links": 37,
		"total_clicks": 1039024,
		"sponsor_clicks": 36876
	}, {
		"id": 2,
		"name": "RC School models",
		"channel_link": "https://www.youtube.com/channel/UCrRvbjv5hR1YrRoqIRjH3QA",
		"channel_pic_url": "https://yt3.ggpht.com/a-/AN66SAx8MnkRDKHYgQ6tFKirL5VfMN4K_rd62J9pBw=s800-mo-c-c0xffffffff-rj-k-no",
		"subscribers": 39068,
		"total_links": 1009,
		"sponsor_links": 7,
		"total_clicks": 2884699,
		"sponsor_clicks": 16827
	}]
}
```

### GET /blogger/${bloggerId}/links/sponsor/${sponsorId} 
* resp example:

```
{
	"id": 1,
	"name": "Anik FPV",
	"channel_link": "https://www.youtube.com/channel/UC29J5CXmsnqX7JPAzlU9yCQ",
	"channel_pic_url": "https://yt3.ggpht.com/a-/AN66SAy95LHre8r_QGuLXNzubPSsQKbOBgK25hkg=s800-mo-c-c0xffffffff-rj-k-no",
	"subscribers": 11640,
	"total_clicks": 37927,
	"sponsor_total_clicks": 19288,
	"content": [{
		"id": 73,
		"type": "video",
		"url": "https://www.youtube.com/watch?v=LKeXYbipz_g",
		"picurl": "https://i.ytimg.com/vi/LKeXYbipz_g/hqdefault.jpg",
		"name": "☀ Большой обзор всех компонентов гоночного дрона. ЧТО ВЗЯТЬ? Июнь 2018 [Подкаст]",
		"views": 14349,
		"likes": 903,
		"dislikes": 9,
		"links_count": 118,
		"sponsor_clicks_sum": 19288,
		"clicks_sum": 37927,
		"links": [{
			"id": 521,
			"short": "https://goo.gl/U3C1Gr",
			"long": "https://www.banggood.com/search/puda-frame.html?p=PZ310310245692014125",
			"clicks": 916,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 548,
			"short": "https://goo.gl/drjNQq",
			"long": "http://www.myrcmart.com/rcx-ls2207-1700kv-fpv-racing-motor-economy-version-p-12111.html",
			"clicks": 906,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 522,
			"short": "https://goo.gl/b4gfHp",
			"long": "https://www.banggood.com/Realacc-X210-210mm-3mm4mm-Carbon-Fiber-FPV-Racing-Frame-w-5V-12V-PDB-p-1069204.html?p=PZ310310245692014125",
			"clicks": 804,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 544,
			"short": "https://goo.gl/mWY8wG",
			"long": "http://s.click.aliexpress.com/e/eQVzrzR",
			"clicks": 742,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 517,
			"short": "https://goo.gl/2f4smR",
			"long": "https://www.banggood.com/search/geprc-frame.html?p=PZ310310245692014125",
			"clicks": 723,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 569,
			"short": "https://goo.gl/dcnEQ7",
			"long": "https://www.banggood.com/Matek-Systems-BetaFlight-F405-AIO-Flight-Controller-Built-in-PDB-5V-2A-9V-2A-Dual-BEC-for-RC-FPV-Racing-Drone-p-1165338.html?p=PZ310310245692014125",
			"clicks": 689,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 546,
			"short": "https://goo.gl/mHUim4",
			"long": "https://www.banggood.com/search/dys-samguk.html?p=PZ310310245692014125",
			"clicks": 653,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 516,
			"short": "https://goo.gl/aqL2kf",
			"long": "https://www.uniframes.ru/product-page/revolver-230",
			"clicks": 640,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 527,
			"short": "https://goo.gl/oXfpyE",
			"long": "https://www.banggood.com/Realacc-X4R-X5R-X6R-180mm-220mm-250mm-4mm-Arm-Carbon-Fiber-Frame-Kit-with-BEC-Output-PDB-p-1091647.html?p=PZ310310245692014125",
			"clicks": 634,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 570,
			"short": "https://goo.gl/qfyctz",
			"long": "https://store.myairbot.com/flight-controller/omnibus-f3-f4/omnibusf4v5.html",
			"clicks": 634,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 593,
			"short": "https://goo.gl/xDzmEg",
			"long": "https://www.banggood.com/Foxeer-Predator-Micro-V2-1_8mm-1000TVL-PALNTSC-Super-WDR-FPV-Camera-w-OSD-for-RC-Drone-p-1293277.html?p=PZ310310245692014125",
			"clicks": 617,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 523,
			"short": "https://goo.gl/itNinX",
			"long": "https://www.banggood.com/Realacc-Martian-II-140mm-Wheelbase-3mm-Arm-Carbon-Fiber-FPV-Racing-Frame-Kit-p-1295871.html?p=PZ310310245692014125",
			"clicks": 590,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 525,
			"short": "https://goo.gl/nUkco2",
			"long": "http://spinnerproduction.com/ru/",
			"clicks": 556,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 538,
			"short": "https://goo.gl/RYrgLj",
			"long": "https://www.gearbest.com/motor/pp_1391663.html?wid=1433363&lkid=14440240",
			"clicks": 547,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 545,
			"short": "https://goo.gl/oLiL1J",
			"long": "https://www.banggood.com/search/racerstar-motor.html?p=PZ310310245692014125",
			"clicks": 542,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 511,
			"short": "https://goo.gl/7YkXGD",
			"long": "http://www.armattanquads.com/chameleon/",
			"clicks": 534,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 518,
			"short": "https://goo.gl/UdCxyK",
			"long": "http://s.click.aliexpress.com/e/aaeYbIy",
			"clicks": 509,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 530,
			"short": "https://goo.gl/k5CJpy",
			"long": "http://s.click.aliexpress.com/e/aYbeAub",
			"clicks": 506,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 529,
			"short": "https://goo.gl/i7JkVf",
			"long": "https://www.banggood.com/F2-Mito210-210mm-FPV-Racing-Drone-Freestyle-True-X-Frame-Kit-Carbon-Fiber-4mm-Arm-p-1231144.html?p=PZ310310245692014125",
			"clicks": 482,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 550,
			"short": "https://goo.gl/Ptivtx",
			"long": "https://www.banggood.com/search/racerstar-esc.html?p=PZ310310245692014125",
			"clicks": 481,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 528,
			"short": "https://goo.gl/ohVbxo",
			"long": "https://www.spaceonefpv.com/",
			"clicks": 480,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 520,
			"short": "https://goo.gl/Mc6EdN",
			"long": "http://s.click.aliexpress.com/e/eAmiIUB",
			"clicks": 478,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 549,
			"short": "https://goo.gl/EvPTzX",
			"long": "https://www.banggood.com/XRotor-Micro-40A-2-5S-4-in-1-BLHeli_S-DShot600-Ready-FPV-Racing-Brushless-ESC-Support-DShot300600-p-1161234.html?p=PZ310310245692014125",
			"clicks": 472,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 539,
			"short": "https://goo.gl/pxqgdd",
			"long": "https://www.getfpv.com/xnova-lightning-2206-2450kv-motor.html",
			"clicks": 454,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 531,
			"short": "https://goo.gl/43pXdH",
			"long": "https://www.banggood.com/T-motor-F40-PRO-II-1600KV-2400KV-2600KV-3-4S-Brushless-Motor-for-RC-Multirotor-FPV-Racing-Drone-p-1234520.html?p=PZ310310245692014125",
			"clicks": 446,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 606,
			"short": "https://goo.gl/1UtQBB",
			"long": "https://www.banggood.com/2pcs-Foxeer-Lollipop-5_8G-2_3dBi-RHCP-Super-Mini-FPV-Antenna-Red-SMARP-SMA-For-RC-Drone-p-1265044.html?p=PZ310310245692014125",
			"clicks": 435,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 568,
			"short": "https://goo.gl/3vkusp",
			"long": "https://www.getfpv.com/electronics/electronic-flight-controllers/aio-all-in-one-fc/bardwell-f4-flight-controller-aio-fc-w-osd.html",
			"clicks": 433,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 541,
			"short": "https://goo.gl/FvVTMz",
			"long": "https://www.banggood.com/Hobbywing-XRotor-2405-Sensorless-Brushless-Motor-1800KV-2250KV-2850KV-4S-For-FPV-Racing-p-1140922.html?p=PZ310310245692014125",
			"clicks": 430,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 618,
			"short": "https://goo.gl/HLBaCB",
			"long": "https://www.banggood.com/Eachine-VTX03-Super-Mini-5_8G-72CH-025mW50mw200mW-Switchable-FPV-Transmitter-p-1114206.html?p=PZ310310245692014125",
			"clicks": 426,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 596,
			"short": "https://goo.gl/86FhuV",
			"long": "https://www.banggood.com/RunCam-Micro-Swift-2-600TVL-2_1mm2_3mm-FOV-160145-Degree-13-CCD-FPV-Camera-with-Built-in-OSD-p-1179743.html?p=PZ310310245692014125",
			"clicks": 424,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 594,
			"short": "https://goo.gl/28X9uC",
			"long": "https://www.banggood.com/RunCam-Micro-Eagle-11_8-CMOS-800TVL-Global-WDR-16943-FPV-Camera-Built-in-Remote-Control-Version-p-1305349.html?p=PZ310310245692014125",
			"clicks": 422,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 547,
			"short": "https://goo.gl/KfYf3F",
			"long": "https://www.banggood.com/4X-Racerstar-2207-BR2207S-Fire-Edition-1600KV-3-6S-Brushless-Motor-For-RC-Drone-FPV-Racing-Frame-Kit-p-1284984.html?p=PZ310310245692014125",
			"clicks": 412,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 524,
			"short": "https://goo.gl/5795p9",
			"long": "https://www.banggood.com/Lisam-LS-210-210mm-Carbon-Fiber-Frame-Kit-Mini-Quadcopter-p-1001216.html?p=PZ310310245692014125",
			"clicks": 412,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 560,
			"short": "https://goo.gl/qZJEVk",
			"long": "https://www.banggood.com/search/littlebee.html?p=PZ310310245692014125",
			"clicks": 402,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 526,
			"short": "https://goo.gl/N59WMH",
			"long": "https://www.uniframes.ru/shop",
			"clicks": 402,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 519,
			"short": "https://goo.gl/G3rrQp",
			"long": "http://s.click.aliexpress.com/e/6aEuZzv",
			"clicks": 390,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 572,
			"short": "https://goo.gl/i2ot9D",
			"long": "https://store.myairbot.com/flight-controller/omnibus-f3-f4/omnibusf4prov3.html",
			"clicks": 383,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 551,
			"short": "https://goo.gl/jUiWuk",
			"long": "https://www.banggood.com/Anniversary-Special-Edition-Racerstar-REV35-35A-BLheli_S-3-6S-4-In-1-ESC-Built-in-Current-Sensor-p-1180734.html?p=PZ310310245692014125",
			"clicks": 379,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 619,
			"short": "https://goo.gl/hBmRNV",
			"long": "http://www.team-blacksheep.com/shop/q:unify%20HV",
			"clicks": 374,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 623,
			"short": "https://goo.gl/eGHJeg",
			"long": "https://www.banggood.com/Eachine-TX5258-5_8G-72CH-25200500800mW-Switchable-FPV-Transmitter-Support-OSD-Configuring-p-1248768.html?p=PZ310310245692014125",
			"clicks": 372,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 542,
			"short": "https://goo.gl/NvQggt",
			"long": "https://www.banggood.com/search/sunnysky-motor-racing.html?p=PZ310310245692014125",
			"clicks": 371,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 536,
			"short": "https://goo.gl/khM429",
			"long": "http://www.foxeer.com/motor.html",
			"clicks": 364,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 543,
			"short": "https://goo.gl/EPV1wd",
			"long": "http://team-blacksheep.com/products/prod:masterpilot2400",
			"clicks": 340,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 597,
			"short": "https://goo.gl/X9m7he",
			"long": "https://www.banggood.com/Caddx-Turbo-Micro-F1-13-CMOS-2_1mm-1200TVL-169-NTSCPAL-Low-Latency-FPV-Camera-4_5g-p-1224248.html?p=PZ310310245692014125",
			"clicks": 340,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 604,
			"short": "https://goo.gl/9NVadL",
			"long": "http://www.team-blacksheep.com/shop/q:triumph",
			"clicks": 325,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 577,
			"short": "https://goo.gl/XF53Tz",
			"long": "https://www.banggood.com/Betaflight-F4-Flight-Controller-Built-in-OSD-BEC-PDB-and-Current-Sensor-for-RC-FPV-Racing-Drone-p-1261362.html?p=PZ310310245692014125",
			"clicks": 322,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 514,
			"short": "https://goo.gl/QqrHWQ",
			"long": "https://impulserc.com/products/reverb-fpv-frame",
			"clicks": 317,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 555,
			"short": "https://goo.gl/SNy1RS",
			"long": "https://store.myairbot.com/esc/wraith32.html",
			"clicks": 317,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 624,
			"short": "https://goo.gl/kXg5hr",
			"long": "https://www.akktek.com/akk-x2.html?acc=325",
			"clicks": 315,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 562,
			"short": "https://goo.gl/xmvGhh",
			"long": "https://www.gearbest.com/esc/pp_1094040.html?wid=1433363&lkid=14443698",
			"clicks": 315,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 622,
			"short": "https://goo.gl/AH2cWn",
			"long": "https://www.banggood.com/Eachine-TX801-5_8G-72CH-0_01MW5MW25MW50MW100MW200MW400MW600MW-Switched-AV-VTX-FPV-Transmitter-p-1147691.html?p=PZ310310245692014125",
			"clicks": 312,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 563,
			"short": "https://goo.gl/Yqax6S",
			"long": "https://www.banggood.com/search/racerstar-ms.html?p=PZ310310245692014125",
			"clicks": 308,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 595,
			"short": "https://goo.gl/LTbqLX",
			"long": "https://www.banggood.com/RunCam-Micro-Sparrow-2-Pro-CMOS-1_8mm2_1mm-700TVL-43-Super-WDR-OSD-FPV-Camera-for-RC-Drone-p-1293825.html?p=PZ310310245692014125",
			"clicks": 307,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 540,
			"short": "https://goo.gl/K23JRR",
			"long": "https://www.banggood.com/search/brotherhobby.html?p=PZ310310245692014125",
			"clicks": 306,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 515,
			"short": "https://goo.gl/UjuymP",
			"long": "https://impulserc.com/collections/alien",
			"clicks": 304,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 603,
			"short": "https://goo.gl/DMEpxn",
			"long": "https://www.banggood.com/Runcam-DVR01-Mini-FPV-DVR-Module-Lossless-Video-Output-for-VTX-of-Mini-FPV-Racing-Drone-M2-holes-p-1305350.html?p=PZ310310245692014125",
			"clicks": 300,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 620,
			"short": "https://goo.gl/JZUPUW",
			"long": "https://www.banggood.com/Matek-5-8G-40CH-25200500mW-switchable-Video-Transmitter-VTX-HV-with-5V1A-BEC-Output-for-RC-FPV-Racing-Drone-p-1175514.html?p=PZ310310245692014125",
			"clicks": 299,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 512,
			"short": "https://goo.gl/hKsbW9",
			"long": "http://www.armattanquads.com/chameleon-ti-5-inch/",
			"clicks": 279,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 554,
			"short": "https://goo.gl/eZPcrq",
			"long": "https://www.banggood.com/search/racerstar-tattoo.html?p=PZ310310245692014125",
			"clicks": 278,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 599,
			"short": "https://goo.gl/JqFF2L",
			"long": "https://www.banggood.com/RunCam-Nano-650TVL-2_1mm-FOV-160-Degree-13-CMOS-Sensor-43-FPV-Camera-NTSCPAL-p-1218412.html?p=PZ310310245692014125",
			"clicks": 278,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 579,
			"short": "https://goo.gl/Dq9rC5",
			"long": "http://www.team-blacksheep.com/products/prod:powercube_colibri",
			"clicks": 274,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 557,
			"short": "https://goo.gl/8uH6kx",
			"long": "https://www.fpvmodel.com/-pre-order-betaflight-32bit-35a-2-6s-blheli_32-esc-dshot1200_g1330.html",
			"clicks": 267,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 513,
			"short": "https://goo.gl/c3j7bg",
			"long": "http://www.armattanquads.com/rooster-1/",
			"clicks": 264,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 558,
			"short": "https://goo.gl/1DrtC9",
			"long": "https://www.banggood.com/4-PCS-Racerstar-Tattoo-30A-BLheli_32-2-4S-Brushless-ESC-Dshot1200-for-Racing-Drone-p-1219847.html?p=PZ310310245692014125",
			"clicks": 264,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 556,
			"short": "https://goo.gl/7QN3Gu",
			"long": "https://store.myairbot.com/esc/wraith32v2.html",
			"clicks": 263,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 537,
			"short": "https://goo.gl/S2CRoM",
			"long": "http://x-foot.be/product/x-foot-2207-eco/",
			"clicks": 259,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 578,
			"short": "https://goo.gl/dRsqrN",
			"long": "http://furiousfpv.com/product_info.php?products_id=433",
			"clicks": 255,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 598,
			"short": "https://goo.gl/W2buuu",
			"long": "https://www.banggood.com/Caddx-Turbo-micro-SDR1-2_1mm-1200TVL-NTSCPAL-16943-Switchable-Super-WDR-FPV-Camera-p-1234457.html?p=PZ310310245692014125",
			"clicks": 251,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 573,
			"short": "https://goo.gl/75rJXs",
			"long": "https://store.myairbot.com/flight-controller/omnibus-f7/omninxtf7.html",
			"clicks": 247,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 574,
			"short": "https://goo.gl/YQvSJZ",
			"long": "http://s.click.aliexpress.com/e/rBEqrrb",
			"clicks": 244,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 552,
			"short": "https://goo.gl/nUDpfH",
			"long": "https://store.myairbot.com/esc/typhoon324in1v2.html",
			"clicks": 240,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 532,
			"short": "https://goo.gl/XyhPct",
			"long": "https://silver-drone.com/collections/motors",
			"clicks": 239,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 600,
			"short": "https://goo.gl/C8PHXg",
			"long": "https://www.banggood.com/RunCam-Split-2-FOV-130-Degree-1080P60fps-HD-Recording-Plus-WDR-FPV-Camera-NTSCPAL-Switchable-p-1212031.html?p=PZ310310245692014125",
			"clicks": 232,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 613,
			"short": "https://goo.gl/M7iSPp",
			"long": "https://www.banggood.com/2-PCS-65mm-2dBi-IPEX-IPX-FPV-Omni-Directional-Brass-Antenna-RG178-p-1213263.html?p=PZ310310245692014125",
			"clicks": 232,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 605,
			"short": "https://goo.gl/dGkZd8",
			"long": "https://www.getfpv.com/lumenier-axii-5-8ghz-antenna-rhcp.html",
			"clicks": 231,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 571,
			"short": "https://goo.gl/4iwG1o",
			"long": "https://www.brainfpv.com/product/radix-fc/",
			"clicks": 228,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 615,
			"short": "https://goo.gl/Bbhjdd",
			"long": "https://www.banggood.com/Realacc-TFP-Mini-Triple-Feed-Patch-Dia_-45mm-5_8G-8dBi-FPV-Flat-Panel-Pagoda-Antenna-With-50-Ohm-Terminator-p-1278604.html?p=PZ310310245692014125",
			"clicks": 226,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 608,
			"short": "https://goo.gl/kqSUpe",
			"long": "https://www.banggood.com/Foxeer-Pagoda-Pro-5_8GHz-2dBi-RHCP-FPV-Antenna-68mm-SMARP-SMA-BlackRedOrange-p-1225648.html?p=PZ310310245692014125",
			"clicks": 218,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 621,
			"short": "https://goo.gl/udPBYu",
			"long": "https://www.banggood.com/Eachine-TX526-5_8G-40CH-25MW200MW600MW-Switchable-AV-Wireless-FPV-Transmitter-RP-SMA-Female-p-1083642.html?p=PZ310310245692014125",
			"clicks": 217,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 559,
			"short": "https://goo.gl/rRYdR2",
			"long": "https://www.banggood.com/DYS-BLHeli_32bit-35A-35amp-Brushless-ESC-2-6S-Dshot1200-Ready-For-FPV-Racing-p-1148598.html?p=PZ310310245692014125",
			"clicks": 214,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 567,
			"short": "https://goo.gl/7VXy31",
			"long": "https://store.myairbot.com/esc/wraith32metalv2.html",
			"clicks": 214,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 589,
			"short": "https://goo.gl/ZhqEgL",
			"long": "https://store.myairbot.com/flight-controller/omnibus-f7/omnibusf7v2.html",
			"clicks": 205,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 535,
			"short": "https://goo.gl/CxuyNY",
			"long": "http://www.team-blacksheep.com/products/prod:mrsteele_silkv2",
			"clicks": 202,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 591,
			"short": "https://goo.gl/cqvHuu",
			"long": "https://www.banggood.com/Matek-Systems-F722-STD-STM32F722-Flight-Controller-Built-in-OSD-BMP280-Barometer-Blackbox-for-RC-Drone-p-1225166.html?p=PZ310310245692014125",
			"clicks": 201,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 553,
			"short": "https://goo.gl/XDgFXD",
			"long": "https://store.myairbot.com/ori324in14x25a.html",
			"clicks": 200,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 533,
			"short": "https://goo.gl/v716qs",
			"long": "https://www.getfpv.com/lumenier-popo-mx2206-9-2450kv-motor.html",
			"clicks": 191,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 576,
			"short": "https://goo.gl/YgKjGa",
			"long": "https://www.banggood.com/BETAFLIGHT-F3-Flight-Controller-Built-in-OSD-PDB-SD-Card-BEC-and-Current-Sensor-for-RC-FPV-Racing-Drone-p-1162891.html?p=PZ310310245692014125",
			"clicks": 185,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 564,
			"short": "https://goo.gl/JWnui6",
			"long": "https://www.gearbest.com/esc/pp_616585.html?wid=1433363&lkid=14443717",
			"clicks": 179,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 609,
			"short": "https://goo.gl/nq7hck",
			"long": "https://www.gearbest.com/antenna/pp_627566.html?wid=1433363&lkid=14444143",
			"clicks": 179,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 566,
			"short": "https://goo.gl/HsTAqr",
			"long": "http://s.click.aliexpress.com/e/qFQNNBM",
			"clicks": 172,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 575,
			"short": "https://goo.gl/j61tcb",
			"long": "https://www.banggood.com/Holybro-Kakute-F4-AIO-Flight-Controller-STM32-F405-MCU-Integrated-PDB-OSD-p-1161588.html?p=PZ310310245692014125",
			"clicks": 170,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 607,
			"short": "https://goo.gl/36FrQ5",
			"long": "https://www.banggood.com/Realacc-UXII-5_8G-1_6dBi-MMCX-StraightMMCX-90-Degree-RHCP-FPV-Antenna-p-1256003.html?p=PZ310310245692014125",
			"clicks": 169,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 602,
			"short": "https://goo.gl/tkSxiY",
			"long": "https://www.gearbest.com/automobiles-motorcycle/pp_1057406.html?wid=1433363&lkid=14444103",
			"clicks": 164,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 592,
			"short": "https://goo.gl/cvsMbW",
			"long": "https://www.banggood.com/Radiolink-Mini-PIX-F4-Flight-Controller-MPU6500-w-TS100-M8N-GPS-UBX-M8030-For-RC-Drone-FPV-Racing-p-1240423.html?p=PZ310310245692014125",
			"clicks": 159,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 582,
			"short": "https://goo.gl/mYxzBR",
			"long": "https://www.banggood.com/Emax-F4-Magnum-All-In-One-FPV-Stack-Tower-System-F4-OSD-4-In-1-BLHeli_S-30A-ESC-VTX-FrSky-XM-RX-p-1165809.html?p=PZ310310245692014125",
			"clicks": 158,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 534,
			"short": "https://goo.gl/4Tmpb3",
			"long": "https://store.rotorriot.com/search.php?search_query=hypetrain&section=product",
			"clicks": 158,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 565,
			"short": "https://goo.gl/eVkLGL",
			"long": "https://www.gearbest.com/esc/pp_1647919.html?wid=1433363&lkid=14443727",
			"clicks": 155,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 580,
			"short": "https://goo.gl/wssXuE",
			"long": "https://store.myairbot.com/flight-controller/asgard/asgard.html",
			"clicks": 155,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 612,
			"short": "https://goo.gl/HqqrYq",
			"long": "https://www.truerc.ca/shop/antennas/5-8ghz/x-air-5-8",
			"clicks": 153,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 601,
			"short": "https://goo.gl/w8MfYq",
			"long": "https://www.banggood.com/RunCam-Split-Mini-FOV-130-Degree-1080P60fps-WDR-Low-Latency-FPV-Camera-for-RC-Drone-p-1248767.html?p=PZ310310245692014125",
			"clicks": 152,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 625,
			"short": "https://goo.gl/AhwB5f",
			"long": "https://www.banggood.com/FuriousFPV-Stealth-Long-Range-700mW-40CH-FPV-VTX-Transmitter-Built-in-Microphone-for-RC-Drone-p-1252369.html?p=PZ310310245692014125",
			"clicks": 151,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 627,
			"short": "https://goo.gl/r8ka2q",
			"long": "https://www.banggood.com/search/ewrf.html?p=PZ310310245692014125",
			"clicks": 149,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 581,
			"short": "https://goo.gl/2Jnqox",
			"long": "https://store.myairbot.com/flight-controller/asgard/asgard32.html",
			"clicks": 148,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 628,
			"short": "https://goo.gl/4uZQDs",
			"long": "http://www.team-blacksheep.com/products/prod:FPVision",
			"clicks": 148,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 611,
			"short": "https://goo.gl/kihhcq",
			"long": "http://videoaerialsystems.com/antennas/",
			"clicks": 139,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 610,
			"short": "https://goo.gl/dajVps",
			"long": "https://www.getfpv.com/lumenier-pagoda-2-5-8ghz-antenna-lhcp.html",
			"clicks": 137,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 561,
			"short": "https://goo.gl/A73LMW",
			"long": "https://www.helidirect.com/sunrise-siskin-31a-4-in-1-esc-blheli-32.html",
			"clicks": 135,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 617,
			"short": "https://goo.gl/xj88os",
			"long": "http://www.team-blacksheep.com/shop/q:patc%20h",
			"clicks": 126,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 583,
			"short": "https://goo.gl/m1Q7im",
			"long": "https://www.banggood.com/Racerstar-StarF4S-30A-Blheli_S-Dshot-4-in-1-ESC-AIO-F4-OSD-Flight-Controller-w-BEC-Current-Sensor-p-1165076.html?p=PZ310310245692014125",
			"clicks": 123,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 614,
			"short": "https://goo.gl/p71eoM",
			"long": "https://www.readymaderc.com/products/details/vas-5-8-ghz-3-turn-rhcp-helical-7-dbic",
			"clicks": 122,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 626,
			"short": "https://goo.gl/VSqCdV",
			"long": "https://www.banggood.com/FuriousFPV-STEALTH-5_8G-40CH-VTX-RACE-With-Bluetooth-Module-FPV-VTX-RACEBT-Combo-Support-AndroidiOS-p-1213284.html?p=PZ310310245692014125",
			"clicks": 117,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 590,
			"short": "https://goo.gl/pzDA5J",
			"long": "https://store.myairbot.com/flight-controller/omnibus-f7/omninxtf7.html",
			"clicks": 116,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 616,
			"short": "https://goo.gl/ak9h6R",
			"long": "https://www.banggood.com/Immersion-RC-SpiroNet-8dBi-Mini-RHCP-Right-Hand-Circular-Polarized-Patch-Plate-Antenna-p-999342.html?p=PZ310310245692014125",
			"clicks": 116,
			"description": "from youtube parser",
			"isCurrentSponsor": true
		}, {
			"id": 585,
			"short": "https://goo.gl/6CRict",
			"long": "https://shop.flightone.com/product/flightone-revolt-v3/",
			"clicks": 98,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 584,
			"short": "https://goo.gl/kWG9xV",
			"long": "https://store.myairbot.com/flight-controller/asgard/noxv2.html",
			"clicks": 90,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 588,
			"short": "https://goo.gl/nZtKEu",
			"long": "https://www.flyduino.net/en_US/shop/product/pr2202-kiss-fc-v2-32bit-flight-controller-2964?category=1",
			"clicks": 85,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 586,
			"short": "https://goo.gl/J9X5tD",
			"long": "https://www.heliorc.com/product/spring-imu-f-2/",
			"clicks": 61,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}, {
			"id": 587,
			"short": "https://goo.gl/4pNc4G",
			"long": "https://www.flyduino.net/en_US/shop/product/pr1872-kiss-fc-32bit-flight-controller-v1-03-2686?category=1",
			"clicks": 52,
			"description": "from youtube parser",
			"isCurrentSponsor": false
		}]
	}]
}
```
