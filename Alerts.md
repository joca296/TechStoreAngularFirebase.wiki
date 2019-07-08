Alerts are used to display information to the user if there are any errors. The AlertModule only contains a single component, which is the Alert itself. It's called by adding app-alert tag to the html of another component with the following arguments:

* The alert object ( [alert] )
> ![](https://i.imgur.com/m5aqWvW.png)

* OR create an alert object inside the component html with the next arguments: 
  * Alert type ( [type] ) 
  * Heading ( [heading] ) (Optional) 
  * A single message ( [message] )

The alert class can hold multiple messages and it automatically creates an unordered list if there is more than one message in the array.