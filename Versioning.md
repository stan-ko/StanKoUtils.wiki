Versioning package contains two usable classes: AppVersion and AppVersionInfo.  
AppVersion has helper methods to get version of current application. 

    public static int getVersionCode()  
    public static int getVersionCode(final Context context)  

    public static String getVersionName()  
    public static String getVersionName(final Context context)  

    public static AppVersionInfo getVersionInfo()  
    public static AppVersionInfo getVersionInfo(final Context context)  

getVersionCode() returns integer version (like 1, 2, 150 etc) while getVersionName() returns version name (like 1.01, 3.47 etc).  
getVersionInfo returns AppVersionInfo which is a wrapper for both versionCode and versionName and it has corresponding fields which are public final so no getter is made for it.  
All methods requires a Context (ApplicationContext basically) and versions without it relies to Initializer's one, so to use methods without Context you must initialize Initializer with Context first.