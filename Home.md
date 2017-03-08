Welcome to the StanKoUtils wiki!  

StanKoUtils has many different helpful tools, most used are:

[DeviceInfo](https://github.com/stan-ko/StanKoUtils/wiki/DeviceInfo) is a class which helps to get device info like its screen density, resolution, supported API/SDK. Also it helps to detect tablets.

[ViewSizeHelper](https://github.com/stan-ko/StanKoUtils/wiki/ViewSizeHelper) is used the most. Its based on GlobalLayoutTreeObserver and returns a given view's height and width via IViewSize interface. Its an async method because GlobalLayoutTreeObserver is.

[EmailHelper](https://github.com/stan-ko/StanKoUtils/wiki/EMailHelper) contains handy methods like email address validation and sending email Intents generators.

[Hash](https://github.com/stan-ko/StanKoUtils/wiki/Hash) contains MD5 calculation methods of different sources like String, File or Stream.

[IntentHelper](https://github.com/stan-ko/StanKoUtils/wiki/IntentHelper) has methods of Intent generators to open given url in external browser.

[FileUtils](https://github.com/stan-ko/StanKoUtils/wiki/FileUtils) contains methods to work with Files and includes workaround for Samsung devices (ENOENT Error).

[FontsHelper](https://github.com/stan-ko/StanKoUtils/wiki/FontsHelperBase) helps to apply custom fonts to TextView (including EditText, Button etc) widgets

[ImageUtils](https://github.com/stan-ko/StanKoUtils/wiki/ImageUtils) has numerous Bitmap transformations methods like resize, convert to Drawable, take a screenshot of a single View or the whole Activity's screen, Bitmap image info, convert color image to B&W etc.

[SharedPrefsHelper](https://github.com/stan-ko/StanKoUtils/wiki/SharedPrefsHelper) provides wrapper methods for Android SharedPrefences class.

The network package contains Networking helpers like Internet connection listener and host (handy for client-server apps) availability checking.