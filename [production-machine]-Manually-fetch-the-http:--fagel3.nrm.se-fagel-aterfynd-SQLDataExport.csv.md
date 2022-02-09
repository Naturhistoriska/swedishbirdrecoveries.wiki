# Access the machine

## `cd /home/<user>/repos/swedishbirdrecoveries/docker-compose/bin`

```
#!/bin/bash

docker exec shiny \
Rscript /usr/local/lib/R/site-library/swedishbirdrecoveries/exec/update_data.R

docker restart shiny
```




