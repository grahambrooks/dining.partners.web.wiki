Dining partners uses geofencing to recognize when a mobile phone user enters an area. Areas can be as large as the area around a restaurant or as small as an individual table (using an iBeacon).

When a phone crosses a fence it connects to the dining.partners service with details of the fence that it has crossed.

Once the location is known the restaurant can be informed of the user's preferences.

Additional flows: Selected disclosure - the user can choose to share and what to share when interacting with a restaurant. They might choose from a number of profiles - casual dining, business meal, romantic evening.

![Dining Partners Architecture](https://github.com/grahambrooks/dining.partners.web/blob/master/app/assets/img/architecture.png)

The mobile application detects entering geofenced zones based on inherent location capabilities enhanced using known iBeacons. The beacons will be provided to restaurants to enhance the experience. The mobile app communicates with the web services to provide updated location and disclosure information that is then sent to the web user.

The web site provides two primary views - one for the restaurant and another for the diner. The restaurant's view includes a 'real-time' web socket connection that allows the server to provide diner notifications.