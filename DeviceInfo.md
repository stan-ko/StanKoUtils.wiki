It is a class that provides core information about the device and its screen. To use it you must init it using Context. The init method stores application context in a private static field, since Application is a singleton it is OK to keep it in a static field. Basically init does it like:

    public static boolean init (Context context) {
        sAppContext = context.getApplicationContext(); // to be sure that Application Context will be stored
        // other initialization code
    }


**`init()`** is the most essential method and you must call it first in order to use this class.

**`getSmallestScreenSideSize()`**, int, returns the smallest device screen side size in pixels, i.e. 600 for 800x600 screen.

**`getBiggestScreenSideSize()`**, int, returns the greatest device screen side size in pixels, 800 for 800x600 screen.

**`getStatusBarHeight(Activity activity)`**, int, returns the height of a Status Bar (top most status bar where you see battery charge level, WiFi signal strength, etc ) in pixels.
getStatusBarHeight(Context context)

**`getNavigationBarHeight(Context context)`**, int, returns the height of a Navigation Bar (bottom most bar with 3-4 navigation buttons) in pixels.

**`isTablet()`**, boolean, returns result of isTabletByResources().
**`isTabletByResources()`**, boolean, returns true if it runs on a tablet device. Based on resources folders, basically there is an boolean resource with true value stored in a values-sw600dp-large folder.  
**`isTabletByScreen()`**, boolean, returns true if it runs on a tablet device. Based on calculated screen size, for screenInches >= 7 it returns true, however this method is not enough precise for a variety of android devices. For example, for Samsung Mega (which is 6.3") it calculates diagonal size as more than 9".

**`px2dp(float px)`**, float, Converts pixels to dp based on device density

**`dp2px(float dp)`**, float, Converts pixels to dp based on device density

**`sp2px(float sp)`**, float, Converts sp (Font size) to pixels

**`isScreenSizeSmall()`**, boolean, returns true if screen size equals to Configuration.SCREENLAYOUT_SIZE_SMALL

**`isScreenSizeNormal()`**, boolean, returns true if screen size equals to Configuration.SCREENLAYOUT_SIZE_NORMAL

**`isScreenSizeLarge()`**, boolean, returns true if screen size equals to Configuration.SCREENLAYOUT_SIZE_LARGE;

**`isScreenSizeXLarge()`**, boolean, returns true if screen size equals to Configuration.SCREENLAYOUT_SIZE_XLARGE

**`getConfigurationRatio()`**, float, returns configurationRatio

**`hasTelephony()`**, boolean, returns true if device has GSM Telephony hardware, not applicable to CDMA

**`checkHasTelephony()`**, boolean, returns true if device has GSM Telephony hardware, not applicable to CDMA
`checkHasTelephony(Context context)`, same method, to be called without prior DeviceInfo initialization.

**`hasCamera()`**, Boolean, returns true if device has any camera. Could return null if PackageManager can't be obtained from context for some reason.

**`hasCameraApi2()`**, boolean, returns true if device has camera with camera2 api support.

**`hasBackCamera()`**, Boolean, returns true if device has back camera. Could return null if PackageManager can't be obtained from context for some reason.

**`hasFlash()`**, Boolean, returns true if device has flash (light). Could return null if PackageManager can't be obtained from context for some reason.

**`getDeviceUuid()`**, String, Returns a unique String UUID for the current android device that may be used to uniquely identify your device for most purposes. 
According to http://android-developers.blogspot.com/2011/03/identifying-app-installations.html

**`getDeviceId()`**, String, Returns a unique String ID for the current android device based on IMEI or Secure.ANDROID_ID, that may be used to uniquely identify your device for most purposes.
getDeviceId(Context context), same method, to be called without prior DeviceInfo initialization.

**`getDeviceIMEI()`**, String, Returns a unique String ID for the current android device based on IMEI or null. Non applicable to CDMA devices.
getDeviceIMEI(Context context), same method, to be called without prior DeviceInfo initialization.

**`getDeviceMaxSideSizeByDensity()`**, int, returns common and safe image maximum side side according to device display density, which could be used for images previews, like in common lists of items where we place an image preview at left and description to the right of image.

**`isSamsungGalaxyShit()`**, boolean, method tries to figure out if the current phone is Galaxy S based, since it has recording issues. This is pretty nasty since it is string matching method, but unless I can get a better way to do it... Based on the list of known models.

**`hasImageCaptureBug()`**, boolean, returns true for known devices with camera capture bug.

**`hasAPI7()...hasAPI22()`**, boolean, returns true if device is compatible to corresponding API level. Based on Build.VERSION.SDK_INT. A short version of following method.

**`hasAPI(int desired_API_level)`**, boolean, returns true if device is compatible to corresponding API level. Based on Build.VERSION.SDK_INT

The most usable methods are **`isTablet()`**, **`hasAPI()`** and display size info.
