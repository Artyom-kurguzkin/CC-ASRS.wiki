![image](https://github.com/user-attachments/assets/c8e66dfb-f0ea-4cd9-a627-254213a8ad12)


# Pharmacy
* ESP32 SoC is wired to 4 stepper motors through drivers. Motors will move when controller receives a signal from subscribed MQTT channel. The wired photoresistor sensor is not used at this point. 
* The controller is equipped with built-in Wifi. Wokwi provides bridge letting our controller to be accessible through the internet using their router. Established MQTT session (We manually programmed regular keep alive messages every 30 seconds) is initiated from the inside network, so Wokwi firewall doesn't interrupt MQTT updates. 
* The controller has TLS certificate loaded into its codebase to keep MQTT communication with HiveMQ more secure. 


# HiveMQ
* acts as MQTT broker accessible from the internet
* stores complimentary TLS keys for communication with Pharmacy and Nodred.
* Hosts a test MQTT Client that is also subscribed to receive and send coms between Pharmacy and Nodred. Used for troubleshooting. 


# Google Cloud
* Hosts Australia-wide accessible CDN URLs, one of which we linked to our own load balancer.
* The load balancer forwards traffic (MQTT, HTTPS) to Firebase cloud functions, which returns a sign in page to whoever accessed the url.
* User signs in. Firebase function contacts Identity Platform and based on the user role routes session to Pharmacist or Staff GUIs.
* We also have a service account that is used as a connection point for shared log file (Google sheet)

# Nodered
* hosted as a pod on Google Kubernetes Cluster.
* GUIs are implemented as linked dashboard. Each transition is triggered with relevant flow progression. 
* Function layer implements business logic of the application. It consists mostly of custom Java Script function nodes.
* Resource layer are imported nodes that support communication with services of interest (MQTT over TLS, g suite API, MongoDB commands)

# Database
* Hosted on MongoDB Atlas. Contains information about location of the medication package, its access privileges, and name. 
* Separate user credentials were created in MongoDB Atlas, with API key shared to Nodered connection node.

# Logging
* Stores information about time and type of operations
* Uses google sheets shared with service account. 
* At the moment, some delay and information loss is evident. 