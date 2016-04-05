jRaspBee is designed to be a lightweight wrapper over the [actual API](https://github.com/dresden-elektronik/deconz-rest-plugin) of RaspBee to control Hue compatibles accessories. It provides some convenience functions and constructs, but in general it just wraps the API calls and responses into nice classes and exceptions, so you don't have to worry about all the gory network and JSON details.

Home Page : [`enterprisecoding.com`](http://enterprisecoding.com)

### Credits
jRaspBee is a fork of [`Jue`](https://github.com/Q42/Jue) library from [`Q42`](https://github.com/Q42).

### Organization

The two most important classes are [`RaspBeeBridge`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/RaspBeeBridge.java) and [`BridgeDiscovery`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/BridgeDiscovery). The [`RaspBeeBridge`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/RaspBeeBridge) class represents a physical Hue bridge and has methods closely resembling API calls, such as <a href="https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/RaspBeeBridge.html#getLights()">`getLights()`</a> and <a href="https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/RaspBeeBridge.html#createGroup(java.util.List)">`createGroup()`</a>. The [`BridgeDiscovery`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/BridgeDiscovery) class gives you two methods of actually finding bridges on the local network. These are useful for developing apps that automatically discover bridges.

Then there're classes representing each entity:

* [`Light`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/Light)
* [`Group`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/Group)
* [`User`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/User)

All of these objects contain data, like the current state (on/off, color, ...) or configuration. All these types of data have their own classes as well.

### Interaction with the bridge

All operations that require interaction with the bridge go through the [`RaspBeeBridge`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/RaspBeeBridge) class. For example, you may find code like this:

```java
bridge.setLightName(kitchenLight, "Kitchen");
```

rather than:

```java
kitchenLight.setName("Kitchen");
```

This is done to make it more obvious to you as developer what methods will result in requests to the bridge, and which methods are free of side-effects.

### Exceptions

All functions that interact with the bridge have the checked exceptions [`IOException`](http://docs.oracle.com/javase/7/docs/api/java/io/IOException.html) and [`ApiException`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/exceptions/ApiException). The former is thrown if something goes wrong on the connection/HTTP protocol level and the latter if the bridge responds with an error through the API. There is a [subclass](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/exceptions/package-summary.html) for every type of API exception that can occur. The documentation for each function tells you exactly which exceptions you can expect.

Additionally, an IllegalArgumentException may be thrown if you don't meet API restrictions when passing  certain parameters. For example, `name` and `description` parameters are often limited in length. The documentation specifies the exact byte length boundaries for each function parameter. Note that with UTF-8 encoding, a single character does not always correspondent to a single byte!

### Getting started

Clone the repository and add the project to your Eclipse workspace. Add it to your project's Java buildpath using the project properties.

It all begins with connecting to your bridge. Construct a new [`RaspBeeBridge`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/RaspBeeBridge) object with the IP address and the Port number of your bridge.

```java
RaspBeeBridge bridge = new RaspBeeBridge("192.168.1.101", "8080");
```

We haven't specified a username yet, so no interaction with the bridge is possible yet. You can call <a href="https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/RaspBeeBridge.html#link(java.lang.String)">`link`</a> to register a new user. It will throw an exception unless the link button on the bridge has been pressed within the last 30 seconds.

```java
String newUser = bridge.link("aValidUser", "myApp");
System.out.println("You can now connect as " + newUser + "!");
```

After you've registered an account, you can either add it to the constructor or call <a href="https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/RaspBeeBridge.html#authenticate(java.lang.String)">`authenticate`</a> on the existing bridge object.

```java
RaspBeeBridge bridge = new RaspBeeBridge("192.168.1.101", "8080");
bridge.authenticate("aValidUser");

// or

RaspBeeBridge bridge = new RaspBeeBridge("192.168.1.101", "8080", aValidUser");
```

If the username you specified is correct, the program should exit successfully, otherwise an [`UnauthorizedException`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/exceptions/UnauthorizedException) will be thrown. Now that we've got access to the bridge, we can start doing things.

### Object and FullObject

Let's start by seeing what lights are connected to the bridge by calling <a href="https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/RaspBeeBridge.html#getLights()">`getLights`</a>.

```java
for (Light light : bridge.getLights()) {
    System.out.println(light.getName());
}
```

You should see something like this printed to the console:

    HueLamp 1
    HueLamp 2
    HueLamp 3

By inspecting the [`Light`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/Light), you will notice that it only has the two methods <a href="https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/Light.html#getId()">`getId`</a> and <a href="https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/Light.html#getName()">`getName`</a>. That's because the API request behind the lights retrieval only returns this much information for each light. If you want to know more about a specific light, you will have to retrieve a [`FullLight`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/FullLight) object.

```java
for (Light light : bridge.getLights()) {
    FullLight fullLight = bridge.getLight(light);
    System.out.println(fullLight.getName() + " (" + fullLight.getState().getBrightness() + ")");
}
```

This class has much more information, like the model ID, software version and the current state of the light. You will see this pattern with other types of objects as well.

> Light -> FullLight<br />
> Group -> FullGroup<br />
> Config -> FullConfig<br />
> Schedule -> FullSchedule<br />

This is an advantage, because it allows you to save bandwidth when you just need to list the names of the lights or groups that you have in your app. In general, try to design your app so that it only retrieves the data it needs.

If you need to synchronise state with the bridge, it is desirable to retrieve all information in one simple request, however. This can be accomplished by retrieving a [`FullConfig`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/FullConfig) by calling <a href="https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/RaspBeeBridge.html#getFullConfig()">`getFullConfig`</a> on the bridge. This will return all data the bridge has to offer, but it's a fairly resource intensive operation and shouldn't be used too often.

### Changing state

Now that we've seen how to retrieve state, let's try to change it. Most objects have many different kinds of properties that can be changed, like brightness, hue, effects, on/off, etc. The Hue API allows you to bundle these updates in single requests. It would be a bit of a waste if we were to throw this ability away by exposing functions like `setLightBrightness`, `setLightHue` and `setLightEffect` that each send a separate request.

Instead, there's a mechanism that allows you to set a few properties and then send it off as a single request. Let's see what that looks like by turning all lights on and setting their colour to red.

```java
Group all = bridge.getAllGroup();
StateUpdate update = new StateUpdate().turnOn().setHue(0);
bridge.setGroupState(all, update);
```

It's fairly simple to understand what's going on here. A [`StateUpdate`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/StateUpdate) object allows you to build a list of things you want to change. In this case, we first want to turn lights on and then set their hue to 0 (red). To actually apply these changes, you pass this object to `setGroupState` and it will turn the collection of changes into a single request.

You can combine these in a single line to reduce verbosity:

```java
bridge.setGroupState(bridge.getAllGroup(), new StateUpdate().turnOn().setHue(0));
```

This [`StateUpdate`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/StateUpdate) object can be used both groups and individual lights. For other types of objects, there are other types of state objects with different setters.

> Light/Group -> StateUpdate<br />
> Schedule -> ScheduleUpdate<br />
> Config -> ConfigUpdate<br />

Some objects have so few different properties that they don't really need this system. They have separate functions that work just as you expect them to:

```java
bridge.setLightName(light, "Awesome New Name");
```

You may be a bit confused here, because lights do actually have many types of state, but properties like `name` are usually not counted as state and can unfortunately not be updated together with things like colour in a single request.

### Scheduling

The bridge allows you to schedule actions that change things on the bridge at a certain date and time. Just like changing state, it may be a bit confusing how this works when you see it for the first time.

For a change, let's just look at some code first.

```java
RaspBeeBridge bridge = new RaspBeeBridge("192.168.1.101", "8080", "aValidUser");

// Get the config to retrieve the current bridge time
AuthenticatedConfig cfg = (AuthenticatedConfig) bridge.getConfig();

// Calculate the time 5 seconds after the current bridge time
Calendar cal = Calendar.getInstance();
cal.setTime(cfg.getUTCTime());
cal.add(Calendar.SECOND, 5);

// Schedule turning off all lights at that time
bridge.createSchedule(cal.getTime(), new ScheduleCallback() {
    @Override
    public void onScheduleCommand(RaspBeeBridge bridge) throws IOException, ApiException {
                // Will throw an exception in this callback, because it's not actually executed right now
                // and cannot return a response. Getters like getAllGroup() will still work normally, however!
        bridge.setGroupState(bridge.getAllGroup(), new StateUpdate().turnOff());
    }
});
```

There are a couple of new things here. We've used the <a href="https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/RaspBeeBridge.html#getConfig()">`getConfig`</a> function again, but this time we cast the result to an [`AuthenticatedConfig`](https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/AuthenticatedConfig). If you look at the documentation for this function, you will see that it returns more extensive information if you're whitelisted on the bridge. To access this extra information, a cast is required.

Using Java's date and time functions, we add 5 seconds to the local time of the bridge and then create a scheduled action. jRaspBee chooses to make things as simple as possible by allowing you to schedule any of the regular functions by simply calling them in a special callback.

This looks simple to understand, but what is actually happening here? The `createSchedule` function runs the callback to see which command should be scheduled and then puts this into a schedule creation API request. It does this by temporarily changing the bridge class internals to not send requests, but simply save them. After the callback finishes, it puts the saved request into the schedule creation request and sends it off to be scheduled.

The exception to this are `GET` requests, i.e. requests that solely retrieve information, like <a href="https://github.com/fatihboy/jRaspBee/blob/master/src/com/enterprisecoding/jraspbee/RaspBeeBridge.html#getLights()">`getLights`</a>. That means that you can still safely use those, because they're still executed and return a result directly. It wouldn't make sense to schedule those anyway!

Right after running a command that changes something on the bridge in the scheduling callback, it will throw an exception, because the command doesn't actually run at that point and can't return any data. Do not try to catch this exception, because it's simultaneously a safeguard against accidentally trying to put multiple commands into a single schedule.

### Finding bridges on the local network

In all of the previous examples, we've assumed that the IP address and the port of the bridge is known in advance. jRaspBee offers two methods of finding bridges if you don't know the IP address and the port number in advance.

The most reliable method is [UPnP](http://en.wikipedia.org/wiki/Universal_Plug_and_Play), which broadcasts a request to the local network asking devices to identify themselves. Using it is simple:

```java
try {
    BridgeDiscovery.searchUPnP(10000, new BridgeDiscoveryCallback() {
        @Override
        public void onBridgeDiscovered(RaspBeeBridge bridge) {
            System.out.println("Ip : " + bridge.getIPAddress());
            System.out.println("Port : " + bridge.getPort());
        }
    });
} catch (IOException e) {
    e.printStackTrace();
}
```

It takes time for devices to respond to a request like this, so you need to specify how long you want to wait on them. After this time has passed, the function will return a list with all the bridges it found. For a normal application, it is more desirable to show bridges in the UI as they're being discovered, so the function also offers a callback that is called right after a new bridge has been discovered. The function is of course blocking, so make sure you run it in a separate thread.

The API also offers a way of discovering bridges much faster, but may not always return results whereas UPnP *does* always work. It has the advantage of instantly returning results, so it's definitely worth trying before falling back to UPnP.

```java
try {
    List<RaspBeeBridge> bridges = BridgeDiscovery.searchPortal();

    for (RaspBeeBridge bridge : bridges) {
        System.out.println("==================");
        System.out.println("Ip : " + bridge.getIPAddress());
        System.out.println("Port : " + bridge.getPort());
    }
} catch (IOException e) {
    e.printStackTrace();
}
        
```

It's a regular web request, so it is much more convenient to use. See [API documentation](https://github.com/dresden-elektronik/deconz-rest-plugin) for more information.