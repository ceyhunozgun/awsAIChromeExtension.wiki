Welcome to the **Speak, Translate and See with AWS** Chrome Extension Wiki!

You can install the extension from [Chrome Web Store](https://chrome.google.com/webstore/detail/speak-translate-and-see-w/hijkpjghojhbppoipnkjhkpcmcdolape?hl=en).

You can find the source [here](https://github.com/ceyhunozgun/awsAIChromeExtension).

## Installation

1. Go to [Chrome Web Store extension page](https://chrome.google.com/webstore/detail/speak-translate-and-see-w/hijkpjghojhbppoipnkjhkpcmcdolape?hl=en).
2. Click 'Add To Chrome'.
3. After the extension installed click the 'Set AWS Credentials' toolbar button.
4. Enter your AWS credentials for accessing Amazon Polly, Amazon Translate and Amazon Rekognition. Please keep your AWS credentials safe and enter a credential with the **minimum read-only permissions** for Polly, Translate and Rekognition.

## Using the extension

Go to a page and try the extension.

### Amazon Polly functions

**Read Selected Text Using Amazon Polly**
* Select a text in the page and right-click the selection. 
* Select 'Read Selected Text Using Amazon Polly'.
* You can select the language and listen to the text. 

### Amazon Translate functions

**Translate Selected Text Using Amazon Translate**
* Select a text in the page and right-click the selection. 
* Select 'Translate Selected Text Using Amazon Translate'.
* You can select the source and target languages and listen to the main text and the translated text using speaker icons.


### Amazon Rekognition functions
1. Click Authy token input and right-click the input. Select 'Set Authy Token From Camera Using Amazon Rekognition'.
Give permission to use camera and the video starts to be shown in a div. Open Authy app on your phone and place your phone screen in the front of your camera after the token is shown. After the code is shown in the div, click the video div to take picture and read the code.

2. Click any image in the page and right-click the image. Select 'Detect Text Using Amazon Rekognition'.
Please note that this function is available on <img tags only. It won't work for divs with a background image.
The image is shown in the dialog and the image is sent to Rekognition for detecting text. Please note that Amazon Rekognition can detect up to 50 for now. The detected text is shown in the textarea below.


 





