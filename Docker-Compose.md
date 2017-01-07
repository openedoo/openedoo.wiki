## Docker Compose

### Setup
```bash
$ docker-compose up -d
$ curl
```

### Stop Services
```bash
$ docker-compose stop
```

### Run And Play
```bash
$ docker-compose start
```

### Openedoo CLI
```bash
$ docker-compose exec od bash
[from_od]$ openedoo --help
```

### Manage Module
```bash
$ docker-compose exec od bash
[from_od]$ openedoo module create "test"
[from_od]$ openedoo module remove test
[from_od]$ openedoo module install https://github.com/openedoo/module_hello
[from_od]$ exit
$ docker-compose restart od
```