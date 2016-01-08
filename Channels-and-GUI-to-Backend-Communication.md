TODO
# Purpose
The channels abstraction is provided by the [phoenix framework](http://www.phoenixframework.org/docs/channels) are how the GUI reactive code (app.js) can communicate to the elixir service running on the pi (web/channels/\*_channel.ex). 
## Socket

The socket `web/channels/user_socket.ex` registers all the channels to be listened on and pairs them with the appropriate elixir module.

# Uses

## Hardware
The hardware channel `web/channels/hw_channel.ex` is the mechanism by which:

- hardware value changes (sensor updates) are published to listeners such as the webpage GUI
- the webpage gui notifies the hardware genservers that the user wishs to change the type of sensor on a port, which will then do so on the server and notify all other connected clients that the hardware has changed.

## UserCode and System Notifications
The UserCode channel `web/channels/usercode_channel.ex` is the mechanism by which:

- System input such as "upload, run, stop code" are send from client to server
- Compilation and run status is sent from server to client

## Messaging

The Message Channel `web/channels/comms_channel.ex` is the mechanism by which:
- network syncing notifcations for distributed computation are broadcast (unused)
- messages received and said messages(receive_message, say) occuring server side are pushed to the clients gui

