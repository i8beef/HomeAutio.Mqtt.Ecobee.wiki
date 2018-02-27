In order to use this, you have to register the application with Ecobee.

1. Go to the Ecobee site and login to your account.
2. Click on the menu in the upper right hand corner and go to "Developer". 
3. Click on "Create new".
4. For application name, choose a unique value. <username>-homeautio works good. Enter some description.
5. Set Authorization mode to "ecobee Pin".
6. Click save and note the API key that is provided. Copy this value in the configuration file value "ecobeeAppKey".
7. Run the command `HomeAutio.Mqtt.Ecobee.exe auth`. This will provide you with a four character code. Copy this code and go back to the Ecobee site.
8. Click on the menu in the upper right hand corner and go to "My Apps".
9. Click on "Add application", put in the four character code, and click validate.
10. Go back to the command prompt where `HomeAutio.Mqtt.Ecobee.exe auth` is still running and hit enter. This will write out a cached authorization token to the file system, and you can now install the service and run it.

To install the service, run `HomeAutio.Mqtt.Ecobee.exe install`. It should now be visible in the Windows Services list as 'HomeAutio.Mqtt.Ecobee'.