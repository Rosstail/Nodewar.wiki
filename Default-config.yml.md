```yaml
mysql:
  connector: mysql #can be mariadb / mysql / none
  host: localhost
  port: 3306
  database: steelroad
  username: root
  password: ""

general:
  lang: fr_FR
  delay-between-database-updates: 300
  use-action-bar-on-actions: true
  debug-messages: true
  use-calendar: true

empires:
  none-display: "&7Sans faction"
  
calendar:
  wednesday-bf:
    start:
        day-name: wednesday
        system-time: "18:00"
        vulnerable: true
        empire: neutral
        worlds:
            conquer:
                territories:
                - "the-bastion"
    end:
        day-name: wednesday
        system-time: "21:00"
        vulnerable: false
        worlds:
            conquer:
                territories:
                - "the-bastion"
  friday-bf:
    start:
        day-name: friday
        system-time: "20:00"
        vulnerable: true
        empire: neutral
        worlds:
            conquer:
                territories:
                - "the-bastion"
    end:
        day-name: friday
        system-time: "22:00"
        vulnerable: false
        worlds:
            conquer:
                territories:
                - "the-bastion"
  sunday-bf:
    start:
        day-name: sunday
        system-time: "16:00"
        vulnerable: true
        empire: neutral
        worlds:
            conquer:
                territories:
                - "the-bastion"
    end:
        day-name: sunday
        system-time: "20:00"
        vulnerable: false
        worlds:
            conquer:
                territories:
                - "the-bastion"
```