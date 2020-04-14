# Troubleshoot the service

2020-04-14: Machine OS = Ubuntu 18.04.4 LTS (Codename = bionic)

1. /home/ingierli/repo/swedishbirdrecoveries/docker-compose


## Is the service up and running ?

Running `make ps` should give the following
```
docker-compose -f docker-compose.prod.yml ps
    Name                   Command               State                    Ports                  
-------------------------------------------------------------------------------------------------
jwilder-proxy   /app/docker-entrypoint.sh  ...   Up      0.0.0.0:443->443/tcp, 0.0.0.0:80->80/tcp
shiny           /usr/bin/shiny-server.sh         Up      3838/tcp
```

**That says that both services have the 'State' 'Up'**

## Check the logs for the service

### for Shiny
`make logs`

### for proxy
`make logs proxy`