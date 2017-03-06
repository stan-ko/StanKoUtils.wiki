It is a most used class which wraps SharedPreferences operations. While standard SharedPreferences supports only Float, this class supports Doubles storing/reading as well. Also it supports storing/reading Objects implementing Serializable interface. Basicly to store data you need to call one of following methods (there is no difference, only method name differs):  

    public static boolean put(String theKey, Object value)  
    public static boolean save(String theKey, Object value)  

where value is any supported data type value. Also map of key/value supported, so you could save like a bundle with different supported types of data:
  
    public static boolean save(final Map<String, Object> keysAndValues)  


To get stored data back you need to call one of methods corresponding to stored data type, they are:

    public static String getString(final String theKey) //null will be used as the default value  
    public static String getString(final String theKey, final String defaultValue)  

for primitive integer value (only integer primitive implemented):

    public static String getInt(final String theKey) // 0 will be used as the default value   
    public static String getInt(final String theKey, final String defaultValue)  

for wrapper numbers (Integer, Long, Double, Float):

    public static String getInteger(final String theKey) // 0 will be used as the default value   
    public static String getInter(final String theKey, final String defaultValue)  
    public static String getLong(final String theKey) // 0 will be used as the default value   
    public static String getLong(final String theKey, final String defaultValue)  
    public static String getDouble(final String theKey) // 0 will be used as the default value   
    public static String getDouble(final String theKey, final String defaultValue)  
    public static String getFloat(final String theKey) // 0 will be used as the default value   
    public static String getFloat(final String theKey, final String defaultValue)  

for Boolean:

    public static String getBoolean(final String theKey) // false will be used as the default value   
    public static String getBoolean(final String theKey, final String defaultValue)  

for (Serializable) Object:

    public static String getObject(final String theKey) // null will be used as the default value   
    public static String getObject(final String theKey, final String defaultValue)  

For the sake of handling user avatar (store/restore locally) this class has special methods to store/restore bitmap (JPEG with 100% quality for Bitmap or custom quality and format for byte[]) in SP (it is better to wrap this call into AsyncTask/Thread):  

    public static boolean setAvatar(final Bitmap avatar)  
    public static boolean saveAvatar(final Bitmap avatar)  
    public static boolean saveAvatar(final byte[] avatar)  
    public static boolean setAvatar(final byte[] avatar)  

to get avatar back, if you need Bitmap (it is better to wrap this call into AsyncTask/Thread):  

    public static Bitmap getAvatarBitmap()  

and if you need to handle avatar bytes (it is better to wrap this call into AsyncTask/Thread):    

    public static byte[] getAvatarBytes() {

If you need a File pointing to avatar in SP:

    public static File getAvatarFile()  

Following methods (there is no difference in these methods, clearAvatar() calls removeAvatar anyway) are intended to remove avatar from SP:

    public static boolean clearAvatar()  
    public static boolean removeAvatar()  

There are handy method to clear SP storage, like set it to defaults:

    public static void clearStorage()  

this commits clear method for SharedPreferences.Editor and also clears avatar.
