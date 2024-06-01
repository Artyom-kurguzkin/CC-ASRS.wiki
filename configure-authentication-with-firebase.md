Note, this is NOT secure solution, we area planning to rebuild this using Custom Claims in the future. 

# Setup users in Identity Platform

Google Cloud console -> Identity Platform -> Providers -> add a provider -> email & password

Then, add users

![image](https://github.com/Artyom-kurguzkin/CC-ASRS/assets/10873919/4c9c293f-5802-472d-a39c-5fff9c06c55a)

<br>

In the Firebase console, login with the same google account. You should now see your existing GKE project. Select it and add web application. Note the configs for connecting firebase to your code. 

Install nodejs, then navigate to you project folder

```
$ npm install firebase-tools -g
$ firebase init hosting
```

```
$ firebase serve
```

* spins web app locally



```
$ firebase deploy
```

* returns HTTPS URL accessible through the Internet. 

