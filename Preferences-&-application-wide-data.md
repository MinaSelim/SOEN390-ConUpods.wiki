As we know, the application will provide users with preferences and potentially other data that need to be accessible throughout the whole application.

For the sake of preferences (which will be modifiable on the settings page), the application will make use of a SharedPreferences object allowing to read and write key-value data accessible throughout the whole app.

To create an object to read preference data, just declare:

SharedPreferences preferences = getApplicationContext().getSharedPreferences("**Preferences**", Context.MODE_PRIVATE);

The key "Preferences" is important because that is the name of the file where the preferences key-value pairs will be stored.

The keys to access the Key-value pairs for preferences are shown below, and their return values are Boolean.

Returning true would mean that the user has checked the box related to the keyword.

* String.valueOf(R.id.metro)
* String.valueOf(R.id.train)
* String.valueOf(R.id.bus)
* String.valueOf(R.id.concordiaShuttle)
* String.valueOf(R.id.elevators)
* String.valueOf(R.id.escalators)
* String.valueOf(R.id.stairs)
* String.valueOf(R.id.accessibilityInfo)  
* String.valueOf(R.id.stepFreeTrips)  

An example for read data is as follows:
preferences.getBoolean(String.valueOf(R.id.stepFreeTrips), false)