The SurfSage application's source code is being monitored by Jenkins.
As such, Jenkins runs two jobs:
* LES1718_SurfSage
* Serve LES1718_SurfSage

[[images/continuousDeployment/jenkins.PNG]]

### Job: LES1718_SurfSage
This job is executed every day at 09:00. First, it runs the application's unit tests. If all unit tests are successful, Jenkins builds the app into an APK, signs it with a signing key, and allows anyone to download it through the link: http://10.227.243.23/SurfSage.apk

The link is only accessible using FEUP's VPN.


Finally, this job will then start another job, "Serve LES1718_SurfSage".

### Job: Serve LES1718_SurfSage
This job deploys the SurfSage app into a Heroku hosting cloud. Through this, we can check the current status of the app without needing to download the APK. Effectively, we are able to easily access the application and its hosting platform anywhere, using any device.

[[images/continuousDeployment/heroku.PNG]]

The app can be accessed publicly through the link: https://surf-sage.herokuapp.com/

[[images/continuousDeployment/app.PNG]]