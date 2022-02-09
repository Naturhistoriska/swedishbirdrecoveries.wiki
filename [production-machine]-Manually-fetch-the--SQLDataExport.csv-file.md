# Access the machine

## Run the command

`cd /home/<user>/repos/swedishbirdrecoveries/docker-compose/bin`

```
#!/bin/bash

docker exec shiny \
Rscript /usr/local/lib/R/site-library/swedishbirdrecoveries/exec/update_data.R

docker restart shiny
```

## Verify, check if the updated content is in place
- https://birdrecoveries.nrm.se/
- check the `Table`-tab -> Check the column `recovery date` which should be close the date you ran the command above



