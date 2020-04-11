Nikita Goyal  

Class ID-10

> **TASK**
> ***

### Earthquake Info App: 

Create a mobile application with the following requirements

The main activity should be a list of earthquakes with information as shown below:

1) On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser. 

2) Follow all the three TODO instructions in the QueryUtils.javafile and two more TODO instructions in the EarthquakeActivity.javafile and AndroidManifest.xmlto complete the functionality

**Given API:** [Earthquake API](https://earthquake.usgs.gov/fdsnws/event/1/)


> **CODE:**

> ***

**Android Manifest.xml**

* In this file, we are adding internet permissions.

![AndroidManifest](https://user-images.githubusercontent.com/47010164/79053551-e069d600-7c03-11ea-9bf0-05c7377a6788.PNG)

**Queryutils.java**

* Create the URL GEt Request.
* Open the connection

![Queryutils](https://user-images.githubusercontent.com/47010164/79053553-e495f380-7c03-11ea-86fb-f80fc2d72886.PNG)

* Parsing the json string 
* Fetched the values of msg,time,place and url

![Queryutils1](https://user-images.githubusercontent.com/47010164/79053554-e65fb700-7c03-11ea-8a77-75822ddad7b6.PNG)

* API URL to fetch the request from USGS

![EarthquakeActivity](https://user-images.githubusercontent.com/47010164/79053557-ec559800-7c03-11ea-9cfe-c2e4bb3e8852.PNG)

* Create a new intent to view the earthquake API

![EarthquakeActivity1](https://user-images.githubusercontent.com/47010164/79053558-eeb7f200-7c03-11ea-88b5-75c7b6eda346.PNG)

> **OUTPUT**
> ***

**Earthquake APP**

**1. Showing list of earthquakes**

![earthquake-1](https://user-images.githubusercontent.com/47010164/79053560-f1b2e280-7c03-11ea-8f30-9634aebddc42.PNG)

**2. Redirecting to USGS website**

![earthquake-2](https://user-images.githubusercontent.com/47010164/79053561-f4add300-7c03-11ea-8423-ab0b98469cf0.PNG)

**3. USGS website for more information**

![earthquake-3](https://user-images.githubusercontent.com/47010164/79053564-faa3b400-7c03-11ea-9c2b-76235fddccfb.PNG)

