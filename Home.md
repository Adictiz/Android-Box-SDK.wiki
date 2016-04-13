## Getting Started

This documentation assumes that you have at least one live Box campaign, a Box broadcasting platform registered in your Box account, and that you retrieved your associated `mediaKey`.

The basic integration steps are :

* Download the Box Android SDK
* Add the Box Android SDK in your Android application
* Initialize the Box Android SDK
* Retrieve your Box campaigns list
* Display the Box campaign of your choice
* Handle the Box campaign deep linking

---
## Download the Box Android SDK

The Box Android is distributed as a JAR file.

We provided an archive containing that file :

* [Box Android SDK 1.0.1.zip][archive]

---
## Integrate the Box Android SDK

These instructions assume that you have downloaded [the Box Android SDK archive][archive].

1. Unzip the Box Android SDK archive

2. Import the `box.jar` file into your project

![cap1.gif](https://s3-eu-west-1.amazonaws.com/adictizbox/data/android-sdk/images/cap1.gif)

---
## Display a Box campaign in your Android application

Once you have integrated the Box Android SDK into your project, you just have to follow these steps to start displaying your Box campaign.

In your Android manifest file, add the INTERNET permission :
```
<uses-permission android:name="android.permission.INTERNET" />
```

If you need to manage picture (upload, camera) in your campaign, don't forget to add the WRITE EXTERNAL STORAGE permission :
```
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
```
 

and add the `BoxActivity` inside the `<application>` block :
```
<activity android:name="com.adictiz.box.app.BoxActivity" android:configChanges="keyboardHidden|orientation|screenSize" />
```

In your activity java file :

1. Import the package `com.adictiz.box.*`
2. Implement the interface `BoxRequestListener` which defines the callback methods
3. Call the `Box` static method `initialize`, passing your current activity and your `mediaKey`
3. Call the `Box` static method `getCampaignsList`, passing a request listener reference
4. In the `onGetCampaignsListSuccess` method of the listener, parse the response and call the `Box` static method `showCampaign` passing a campaign ID

**Integration example**

```
import com.adictiz.box.*;

public class MainActivity extends Activity implements BoxRequestListener {

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);

		Box.initialize(this,"1234abcd");

		Box.getCampaignsList(this);
	}

	public void onGetCampaignsListSuccess(String response) {
		try {	    	
			JSONArray arrayResponse = new JSONArray(response);
			JSONObject objectResponse = arrayResponse.getJSONObject(0);
	    	
			String campaignID = objectResponse.getString("id");
	    	
			Box.showCampaign(campaignID);	        

		}catch(Exception e){
			// Your code to handle the error
		}
	}

	public void onGetCampaignsListFailure(String error) {
		// Your code to handle the error
	}
}
```

## Handle Box campaign deep linking

To handle Box campaign deep linking you have to make you application main activity handle the custom scheme `adbx{YourMediaKey}`, where `{YourMediaKey}` is replaced by the `mediaKey` you retrieved from the Adictiz Box interface. For example if your `mediaKey` is `1234abcd`, the scheme will be `adbx1234abcd`. (For more informations about handling a custom URL scheme read [this article][customURL]).

## Get More

For more informations about the webview customization read [this article][customization].

The SDK provides two fast integration methods :

* The integrated banner view method, which allows to automatically display a simple banner. For more informations read [this article][BannerView].
* The integrated campaigns list method, which allows to automatically display a scrollview containing all your live campaigns banners. For more informations read [this article][ScrollViewBanner].

You can download a sample application which regroups the box methods. [Click here to download the project][sampleApp].

[sampleApp]: https://github.com/Adictiz/Android-Box-SDK/blob/master/Box-SampleProject-1.0.1.zip?raw=true
[archive]: https://github.com/Adictiz/Android-Box-SDK/blob/master/Box-Android-SDK-1.0.1.zip?raw=true "Box Android SDK archive"
[customURL]: https://github.com/Adictiz/Android-Box-SDK/wiki/Custom-URL
[customization]: https://github.com/Adictiz/Android-Box-SDK/wiki/Customization
[ScrollViewBanner]: https://github.com/Adictiz/Android-Box-SDK/wiki/Display-the-banners
[BannerView]: https://github.com/Adictiz/Android-Box-SDK/wiki/Banner-view