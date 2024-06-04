Note, this is NOT secure solution, we area planning to rebuild this using Custom Claims in the future. 

# Setup users in Identity Platform

Google Cloud console -> Identity Platform -> Providers -> add a provider -> email & password

Then, add users

![image](https://github.com/Artyom-kurguzkin/CC-ASRS/assets/10873919/4c9c293f-5802-472d-a39c-5fff9c06c55a)

<br>

---

# Prepare firebase hosting and cloud functions

In the Firebase console, login with the same google account. You should now see your existing GKE project. Select it and add web application. Note the configs for connecting firebase to your code. In the same console, double check that functions and authentication features are enabled.

Install nodejs, then navigate to you project folder

```
$ npm install firebase-tools -g
$ firebase init
```

* choose hosting and cloud functions. You should have `index.html` in `public` folder and `index.js` in in `functions` folder

<br>

```
$ firebase serve
```

* spins web app locally


```
$ firebase deploy
```

* returns HTTPS URL accessible through the Internet. 

<br>

At this stage you can run the d8d258a0ed454ff557bac38ff67408ce3115a43a commit with no problem. The following section covers the step that have been done to address security the [security issue](https://github.com/Artyom-kurguzkin/CC-ASRS/issues/1) (not solved yet).

<br>

---

# setting up dynamic backend

One solution is to make role-decisions in the back end and send back urls afterwards. Firebase cloud function supports Express integration. This attempt is kept in the `better-login-page` branch. 

```
$ npm install
```

* will load dependencies speciofied in `package.json` 

Currently, the express routes seem to work and they even asynchronously send log data back to nodered, but front has broken. 








---










