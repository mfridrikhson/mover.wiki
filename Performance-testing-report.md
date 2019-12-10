## Test 1 (5 min)
Artillery config:
* Duration: 5min
* Ramp to: 200

Loadimpact config:
* Duration: 5min
* Up to 100 virtual users

Start point of latency growth: _~200 req/s_ 

Max latency: _~34000ms_

![Performance data](https://i.imgur.com/Iahmc2d.png)
![CPU load](https://i.imgur.com/LN6DRMs.jpg)
![Artillery report](https://i.imgur.com/gbI7x69.png)

## Test 2 (10 min)
Artillery config:
* Duration: 10min
* Up to 400 virtual users

Loadimpact config:

* Duration: 10min
* Up to 100 virtual users

Start point of latency growth: _~200 req/s_ 

Max latency: _~129000ms_ 

![Performance data](https://i.imgur.com/t84E949.png)
![CPU load](https://i.imgur.com/Ack2fj2.png)
![Artillery report](https://i.imgur.com/SqcQcgr.png)