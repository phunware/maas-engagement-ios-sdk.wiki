# Requirements
iOS 10 or greater

Xcode 8 or greater

# Step 1: Installation
The recommended way to use PWEngagement is via [CocoaPods](https://cocoapods.org/).

Add the following pod to your Podfile: `pod 'PWEngagement', '4.0.0'`.

Make your project workspace by executing `pod install` from Terminal.

NOTE: **It's required to enable CoreData in your project**.

# Step 2: p12 Push Notification Certificate
Follow Step 2 at [developer.phunware.com](https://developer.phunware.com/pages/viewpage.action?pageId=3409591)

# Step 3: Application Setup
Follow Step 3 at [developer.phunware.com](https://developer.phunware.com/pages/viewpage.action?pageId=3409591)

# Step 3: Application Initialization
1. Import Engagement framework into your application delegate file by adding `import PWEngagement`.

2. Configure it by adding the following code snippet in the **application(_: willFinishLaunchingWithOptions:)** method.

3. Update ANPS token by adding `PWEngagement.apnsToken = deviceToken` in the **application(_:didRegisterForRemoteNotificationsWithDeviceToken:)** method

4. Handle remote notification by adding the following code snippet in the **application(_: didReceiveRemoteNotification: fetchCompletionHandler)** method.

````
PWEngagement.retrieveMessage(with: userInfo) { (message, error) in
    // You may add code here to do what you want

    completionHandler(.newData)
}
````