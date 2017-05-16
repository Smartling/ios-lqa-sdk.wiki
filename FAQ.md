## SDK integration

#### My app won't build, symbols are missing.

The SDK's categories are not being linked. Please make sure your `Other linker flags` project parameter includes the `-ObjC` flag. If that doesn't solve it, try the `-all_load` or `-force_load` flags.

#### My app crashes with the error `[__NSCFString sl_stringWithCues]: unrecognized selector sent to instance`

The SDK's categories are not being linked. Please make sure your `Other linker flags` project parameter includes the `-ObjC` flag. If that doesn't solve it, try the `-all_load` or `-force_load` flags.

## Mobile Delivery Network (Over the air translation updates)

#### I get the error `MDN disabled for this project` at launch.

Please contact a team member at Smartling to enable MDN for your project and provide you with an OTA key. 

#### I get the error `Failed to start Smartling: OTA key missing. Please include the OTA key in the options dictionary as SLOTAKey.` at launch.

Your OTA key was given to you by your contact at Smartling when enabling MDN for your project. Please contact us and we will send it to you again.

## Context Capture

#### I get the error `Failed to start Smartling: API User ID or Secret missing for Context Capture mode. Please include the API User ID and Secret in the options dictionary as SLAPIUserId and SLAPIUserSecret.` at launch.

You need to generate an API key to enable Context Capture in your project. Log into your Smartling dashboard and go to the _API_ section in the top bar. Make sure v2.0 is highlighted on the top right of the page. Under _Project Tokens_, click _Create Token_, select your project and input a name for the token. You will be given an API user ID and an API user secret. These are the values that must be included in the launch options for Context Capture, using the keys `SLAPIUserId` and `SLAPIUserSecret`.

#### When taking screenshots in Context Capture mode, they don't get uploaded to the dashboard.

Please turn on debug logging by setting the Smartling start option `SLLogging` to `SLLoggingDebug`. Using your app's logs, you will be able to figure out if this is due to a network error or another issue listed in this FAQ.

#### After taking a screenshot, I see the message `No string UIDs provided` in the console. My screnshot doesn't get uploaded.

This issue occurs when the strings found in the screenshot have not been added to your Smartling project for the app's current version. You may need to upload your latest `strings` and `stringsdict` files to Smartling, and make sure their path starts with the correct version number in Smartling. You can learn more about importing strings files in the [integration documentation](https://github.com/Smartling/ios-lqa-sdk).