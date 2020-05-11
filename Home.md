# Earthquake Android App

The Earthquake android application uses United States Geological Survey API to get information about earthquakes happened around the whole world.

API Endpoint ---> https://earthquake.usgs.gov/fdsnws/event/1/

REQUEST_URL ---> https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson&orderby=time&minmag=4&limit=10

To make request to this api first make background service, we have used AsyncTask to request to this API The async task contains two main methods

# 1. doInBackground()

this method runs in the background we pass request url to fetchEarthquakeData2() method and try to fetch the data. once the data is fetched completely in json format next step is to parse the json for that purpose JSONArray and JSONObject classes are used. after parsing the json the listview with earthquake information is created and passed to onPostExecute() method.

Code Screenshots

![earthquake1](https://user-images.githubusercontent.com/22380342/81618687-5333c000-9401-11ea-9690-968928c9f289.JPG)
![earthquake2](https://user-images.githubusercontent.com/22380342/81618688-54fd8380-9401-11ea-80bb-ac73f2d32d02.JPG)

# 2. onPostExecute()

this method runs in foreground and present the data in listview format.

once the data is presented in listview you can get more details about earthquake by clicking on list item.

# Code Screenshots

![earthQuake3](https://user-images.githubusercontent.com/22380342/81618858-b7568400-9401-11ea-986b-a529967d44b1.JPG)


# Application Screenshots

![Screenshot_2020-05-12-02-41-23-722](https://user-images.githubusercontent.com/22380342/81618866-b9b8de00-9401-11ea-8354-926c7b81d736.jpeg)

![Screenshot_2020-05-12-02-41-32-254](https://user-images.githubusercontent.com/22380342/81618872-ba517480-9401-11ea-9092-c1ce8a0acda8.jpeg)

