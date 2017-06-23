
Please carefully follow the prerequisite steps before testing the Mobile Delivery Network (MDN).

## Prerequisites 

### Install the MDN SDK 

Follow the MDN SDK [install instructions][0].

### Obtain Your Encryption Key

Obtain your OTA encryption key for your project from Smartling support. Note the encryption key
is valid only for one Smartling project. If you are testing on a different project than you will
use for your actual deployment, please communicate this to Smartling when requesting your key.

### Publish Translations

The MDN delvers over the air (OTA) updates only for published content. Please make sure that
all content for your application version and the locale you plan to test with has been published
before proceeding to test.

## Testing 

After installing the MDN SDK and completing all prerequisite steps. You may launch your application
on either then iOS Simulator or an actual device by choosing the fully published locale from the
Xcode build scheme.

### Lauch the Application in the Target Locale

Launch the application in the target locale. You can confirm via log messages in the device console
that the MDN SDK is downloading strings for your application. If for any reason your project is
misconfigured or strings are not available for the chosen locale, this information will be logged
to the console.

[0]: https://github.com/Smartling/ios-lqa-sdk#mdn-only-library