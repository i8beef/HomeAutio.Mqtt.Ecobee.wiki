In order to use this, you have to register the application with Ecobee.

1. Go to the Ecobee site and login to your account.
2. Click on the menu in the upper right hand corner and go to "Developer". 
3. Click on "Create new".
4. For application name, choose a unique value. <username>-homeautio works good. Enter some description.
5. Set Authorization mode to "ecobee Pin".
6. Click save and note the API key that is provided. Copy this value in the configuration file value "ecobeeAppKey".

Now you must start the application
1. Run the command `HomeAutio.Mqtt.Ecobee.exe` (Or start the Docker container in interactive mode). This will provide you with a four character code. Copy this code and go back to the Ecobee site.
2. Click on the menu in the upper right hand corner and go to "My Apps".
3. Click on "Add application", put in the four character code, and click validate.
4. Go back to the command prompt where `HomeAutio.Mqtt.Ecobee.exe` is still running and hit enter. This will write out a cached authorization token to the file system.

If doing this with the Docker instance, you can mount an *empty* `token.txt` file into the container to trigger the above interactive mode prompts. Without a token, the container will just continuously crash, so you will have to startup initially in an "interactive mode" with the container so that you can follow the prompts to complete this step. The command below will do that, and once started up you can just use "Ctrl + p, Ctrl + q" to detach from the instance. 

# Docker command

The command below will run a container with the following configuration:

1. Allow Docker to manage restarting the container on exit.
2. Run container as user with ID 1000.
3. Run in interactive mode (-it).
4. Mount override config file appsettings.Production.json in readonly mode. Note, you can copy the appsettings.json file from this repo to start with this.
5. Mount a token.txt file for Logitech token caching.
6. Mount a directory for log files.
7. Pass the local timezone as an environment variable

`docker run --restart=always --name homeautio.mqtt.ecobee--user=1000 -it -v /srv/homeautio.mqtt.ecobee/appsettings.Production.json:/app/appsettings.Production.json:ro -v /srv/homeautio.mqtt.ecobee/token.txt:/app/token.txt -v /srv/homeautio.mqtt.ecobee/logs:/app/logs -e TZ=America/New_York i8beef/homeautio.mqtt.ecobee:latest`