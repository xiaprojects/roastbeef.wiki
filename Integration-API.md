# Capabilities
* Add your custom Alarms
* Integrate your own EMS system
* Add your own Camera system
* Translations i18n and Audio TTS
## Endpoints
* http://localhost
* https://localhost with SSL
## API
### REST API
| Capability | Method | Authentication | API | Payload | Response |Notes |
|  --- |  --- |  --- |  --- |  --- | --- |--- |
| EMS |  POST  |   |  setEMS |  {"key":1.234,...}| | it is a JSON map string:int/float  |
| Alarms |  PUT  |   |  alarm/{enum} |  | | [ENUM](https://github.com/xiaprojects/roastbeef/blob/master/main/alerts.go#L29)  |


### Web Socket API
Inside source code, to be documented
### Unix Socket API
Inside source code, to be documented

