# Configure API

In Google Cloud console, go to `IAM and admin` -> `service accounts` -> `create service account`.

Save the email of the service account for later. For demo purposes we give Owner role.

Then, go back to `service accounts` -> select the account you just created -> `keys` -> create new key -> JSON.

<br>

# Configure google sheets

Create a google sheet. Share it with the service account email. Copy sheet ID:

![image](https://github.com/Artyom-kurguzkin/CC-ASRS/assets/10873919/2c841835-7b9d-444c-8ee3-5894cc83276b)


In nodered, install `node-red-contrib-google-sheets` module. 

add the GSheet node and open its config. Identify the cell range, operator, and sheet id. Go to creds section and paste the JSON file. 

Setup like this will work now:

![image](https://github.com/Artyom-kurguzkin/CC-ASRS/assets/10873919/56f36966-760d-4706-b8bf-8d24d93560a4)
