Basically, there are 2 ways to communicate between clients and both the ways uses Pub/Sub System.
* The first way does not require any server coding (all your logic is saved in front-end application). You `subscribe`, `watch` and `publish` from the front-end application.
```java
socket.setClusterWSListener(new IClusterWSListener() {
    @Override
    public void onConnected() {
        // Subscribe to the channel (can be any channels you want)
        channel = socket.subscribe("any-channel-name");

        // Listen on messages in that channel
        channel.watch(new Channel.IChannelListener() {
            @Override
            public void onDataReceived(String channelName, Object data) {
                // Execute code when receive any messages on the channel
            }
        });

        // Publish any message you want
        channel.publish("any-data-you-want");

        // Unsubscribe from the channel
        channel.unsubscribe();
    }

    @Override
    public void onError(Exception exception) {

    }

    @Override
    public void onDisconnected(int code, String reason) {

    }
});
```
* The second way is to publish messages from the server, and not from the front-end application, this does not require user to be subscribed to the channel.
```java
// Client
socket.setClusterWSListener(new IClusterWSListener() {
    @Override
    public void onConnected() {
        socket.send("event-name","any data");
    }

    @Override
    public void onError(Exception exception) {

    }

    @Override
    public void onDisconnected(int code, String reason) {

    }
});
```
```js
// Server
socketServer.on('connection', (socket) => {
   socket.on('event-name', (message) => {
       socketServer.publish('any channel you want to publish', message)
   })
})
```
as you can see in second example all logic of `publish` moved to the server, also the second method gives you the ability to publish messages even if the client is not subscribed to the channel, plus client does not have to know the name of the channel.


The last part I wanted to mention about is specific client communication, like what if you want to send a message to a specific client, and not to the group. As you may notice across all documentation we talk that you can communicate with users only trough Pub/Sub System. So there you go you just have to create a unique channel (can be user_id, name, or email) for each client and use `onsubscribe` middleware (check server documentation for that) on the server to allow only this particular client to subscribe to this unique channel (it is important that no one will be able to receive any messages which are addressed to this particular client).

Then you can use second method to send message to the client from another client.
```java
// Client which receives message
// note that 'xyz' should be unique id for each user
socket.setClusterWSListener(new IClusterWSListener() {
    @Override
    public void onConnected() {
        socket.subscribe("xyz").watch(new Channel.IChannelListener() {
            @Override
            public void onDataReceived(String channelName, Object data) {
                System.out.println(data);
            }
        });
    }

    @Override
    public void onError(Exception exception) {

    }

    @Override
    public void onDisconnected(int code, String reason) {

    }
});

// Client which sends message
socket.setClusterWSListener(new IClusterWSListener() {
    @Override
    public void onConnected() {
        socket.send("send-to-friend","{receiverId: 'xyz', message: 'any-data-you-want'}");
    }

    @Override
    public void onError(Exception exception) {

    }

    @Override
    public void onDisconnected(int code, String reason) {

    }
});
```
```js
// Server
// onsubscribe middleware implementation (find in server documnetation)
socketServer.on('connection', (socket) => {
   socket.on('send-to-friend', (message) => {
       socketServer.publish(message.receiverId, message.message)
   })
})
```
How you get `receiverId` on front-end you have to figure that out by your self as there many different ways of doing it.
There are also ways to implement this logic differently by making sure that you publish message trough Pub/Sub System another vise user may not receive the messages.

Note that above code is just an example which shows you how everything works.