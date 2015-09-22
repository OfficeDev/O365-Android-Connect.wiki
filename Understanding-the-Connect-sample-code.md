The Connect sample uses three classes, [`AuthenticationManager`](https://github.com/OfficeDev/O365-Android-Connect/blob/master/app/src/main/java/com/microsoft/office365/connect/AuthenticationManager.java), [`DiscoveryManager`](https://github.com/OfficeDev/O365-Android-Connect/blob/master/app/src/main/java/com/microsoft/office365/connect/DiscoveryManager.java), and [`MailManager`](https://github.com/OfficeDev/O365-Android-Connect/blob/master/app/src/main/java/com/microsoft/office365/connect/MailManager.java) to manage interactions with Office 365. Look at the [`AuthenticationManager.connect`](https://github.com/OfficeDev/O365-Android-Connect/blob/master/app/src/main/java/com/microsoft/office365/connect/AuthenticationManager.java#L142), [`DiscoveryManager.getServiceInfo`](https://github.com/OfficeDev/O365-Android-Connect/blob/master/app/src/main/java/com/microsoft/office365/connect/DiscoveryManager.java#L45), and [`MailManager.sendMail`](https://github.com/OfficeDev/O365-Android-Connect/blob/master/app/src/main/java/com/microsoft/office365/connect/MailManager.java#L77) methods to see how the SDK objects are used.

The Connect sample tasks include:

**Connect to Office 365**

The sample provides the code required to display the Office 365 sign in page if there are no tokens available already in the local cache. The sample uses the Azure Active Directory Library for Android to manage the tokens required for the app to use Office 365 services.

For more details, check the [AuthenticationManager class](https://github.com/OfficeDev/O365-Android-Connect/blob/master/app/src/main/java/com/microsoft/office365/connect/AuthenticationManager.java).

**Discover service**
 
Once your app has connected to Office 365, it's time to get service endpoints. The sample uses the Discovery Service to get the Mail Service endpoint.

For more details, check the [DiscoveryManager class](https://github.com/OfficeDev/O365-Android-Connect/blob/master/O365-Android-Connect/app/src/main/java/com/microsoft/office365/connect/DiscoveryManager.java).

**Send email**

With the service endpoints, your app can use Office 365 services, such as Mail. The sample uses the Mail Service to send an email from your Office 365 account to the address of your choice.

For more details, check the [MailManager class](https://github.com/OfficeDev/O365-Android-Connect/blob/master/O365-Android-Connect/app/src/main/java/com/microsoft/office365/connect/MailManager.java).

> Note: The Connect sample declares the required dependencies in the build.gradle file. The dependencies are:
>
> * The [Azure Active Directory Authentication Library for Android](http://aka.ms/o365-android-connect-adal).
> * The [Office 365 SDK for Android](http://aka.ms/o365-android-connect-sdk).