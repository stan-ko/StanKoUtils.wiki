ImageUtils has many image (basically Bitmap) transformation methods which are not really needed nowadays since such image loading libraries as Glide does it for you automatically.   
However it also contains many other useful methods, like getting Bitmap information, converting color image to to Black&White, getting screenshot of an Activity or a particular View, rotate image by EXIF and other.

FOA it has internal class BitmapInfo which provides image size and orientation information (disregarding/ignoring EXIF). It has following description fields:  

        float height  
        float width  
        boolean hasPortraitOrientation  
        boolean hasLandscapeOrientation  
        boolean hasSquareForm   
        long sizeInBytes

All fields are final so there is no getters need for this class.  

Also it has two handy methods to get height or width of image in case of scaling with respect of image aspect ratio. They are:  

        public float getHeightByWidth(final float newWidth)  
        public float getWidthByHeight(final float newHeight)  

Assume you has a bitmap with h=200 px and w=400 px and you want to downsize it by height to fit to your image list, which has max height of 150 px (determined at runtime), so to get corresponding width you call getWidthByHeight(150) and 300 will be returned in this case.

Method calculates given Bitmap size (used in BitmapInfo for sizeInBytes field):

    public static int getBitmapSizeInBytes(final Bitmap bitmap)  

Returns size of a bitmap in bytes, depends to API level, has 3 ways to calculate: prior HONEYCOMB_MR1, prior KITKAT and KITKAT and higher.

And here are methods returning BitmapInfo in different ways (source):  

    public static BitmapInfo getBitmapInfoFromFile(final File bitmapFile)  
    public static BitmapInfo getBitmapInfoFromResId(final int bitmapResId) - uses Inintializer Context!  
    public static BitmapInfo getBitmapInfoFromResId(final int bitmapResId, final Context context)  
    public static BitmapInfo getBitmapInfoFromStream(final InputStream inputStream)  
    public static BitmapInfo getBitmapInfoFromUri(final Uri uri) - uses Inintializer Context!
    public static BitmapInfo getBitmapInfoFromUri(final Uri uri, final Context context)  
    public static BitmapInfo getBitmapInfoFromUri(final Uri uri, final ContentResolver contentResolver)  
    public static BitmapInfo getBitmapInfoFromResources(final int bitmapResId) - uses Initializer Context!  
    public static BitmapInfo getBitmapInfoFromResources(final Context context, final int bitmapResId) 
    public static BitmapInfo getBitmapInfoFromResources(final Resources resources, final ContentResolver contentResolver, final int bitmapResId) 

Getting Bitmap from different sources reducing RAM consumption methods, basically they all ends up with BitmapFactory.decode()):  
  
    public static Bitmap getBitmapFromFile(final String bitmapFile)   
    public static Bitmap getBitmapFromFile(final File bitmapFile)  
    public static Bitmap getBitmapFromFile(final String bitmapFile, final int sideSizeLimit)  
    public static Bitmap getBitmapFromFile(final File bitmapFile, final int sideSizeLimit)  
    public static Bitmap getBitmapFromFile(final String bitmapFile, final int sideSizeLimit, final boolean isOptimistic)  
    public static Bitmap getBitmapFromFile(final File bitmapFile, final int sideSizeLimit, final boolean isOptimistic)  
All methods uses sideSizeLimit (0 if omitted or not declared) and isOptimistic (false if omitted or not declared) parameters.  
sideSizeLimit (in px) means limitation to be applied to the biggest side of resulting image. Assume you are getting image with h=800 and w=1280 using sideSizeLimit of 200 px, this limitation will be applied to width. Bitmap.decode method uses power of 2 downscale ratio, so getBitmap methods will apply scale ratio of 3, which means 8 times, so the resulting width will be 1280/8=160 px. All you need is to set corresponding scale type to the ImageView to scale up resulting image a bit (from 160 to 200).  
Now the isOptimistic parameter means how to calculate mentioned downscale ratio. If it set to true then in this case scale ratio will be 2 which means 4, so the resulting width will be 1280/4=320 px because ratio of 3 gives result in 160 which is lower than desired size of 200 px. This results in better quality (cuz its better to place image with 360 px into ImageView container of 200 px making ImageView to downscale given image rather than place there smaller image making ImageView to upscale given image) but more RAM consumption.
In case if sideSizeLimit is omitted or 0 device screen parameters will be used by calling DeviceInfo.getDisplayWidth() and DeviceInfo.getDisplayHeight().

Following methods works with EXIF image information. Warning: Samsung and LG devices cameras has a bug resulting in wrong EXIF information.  

    public static boolean rotateBitmapByExifAndSave(final String targetFilePath)  
    public static boolean rotateBitmapByExifAndSave(final File targetFile)  

Resulting file will be of JPEG format of 99% quality. If an image is too big to fit in RAM and OOM Exception will be thrown, this method caches it with false return as result. Thats too bad but modern cameras has 8MPx, 13MPx or even more MPx cameras and it has 2-4GB of RAM, but the way Android functions hardware RAM means almost nothing and firmware setting of application heap size applies. This means that application are limited in RAM by manufacturers, and it could be for instance 32Mb per application. There is no way to handle 8MPx image having limit of 32Mb RAM per application. The only solution here is to use some NDK library (because NDK layer has different rules of RAM usage) like [ImageMagick](https://github.com/paulasiimwe/Android-ImageMagick) which could be unable to handle too big images as well.

    public static int getExifRotateAngle(final File targetFile)  
    public static float getExifRotateAngle(Context context, Uri uri)  

Returns Rotate angle of an image which is on the following: 0, 90, 180, 270 (degrees). Unlike the 1st method the 2nd one has a workaround for Samsung/LG EXIF bug and it may work for such devices.

    public static Bitmap getRotatedBitmapByExif(final String targetFilePath)  
    public static Bitmap getRotatedBitmapByExif(final File targetFile)  
    public static Bitmap getRotatedBitmapByExif(final String targetFilePath, final int maxSideSize)  
returns rotated by EXIF image from file.  
    public static Bitmap getRotatedBitmapByExif(final File targetFile, final int maxSideSize)  
    public static Bitmap getRotatedBitmapByExif(final Context context, final Uri targetUri, final int maxSideSize)  

Returns a Bitmap rotated regarding EXIF information. Last method has a workaround for Samsung/LG EXIF bug and it may work for such devices. Beware of OOM.

Scaling/resize methods:

    public static Bitmap getSquareBitmap(final Bitmap bitmap, final int maxSideSize)  

Returns square scaled (stretched) down  Bitmap from source bitmap using parameter maxSideSize, which can't be 0 otherwise original Bitmap will be returned. This method keeps aspect ratio while downscaling, empty space will be filled by transparent color (alpha channel/Config.ARGB_8888). Parameter maxSideSize applies to the biggest image dimension (height or width) and if neither width nor height is greater than maxSideSize original Bitmap will be returned. And of course it is bad idea to scale image down too much, like to 10-20 px by biggest side or like. 


    public static Bitmap getSquareBitmap(final Bitmap bitmap, final int maxSideSize, final boolean doKeepAspectRatioWhileStretch)

Returns square (maxSideSize x maxSideSize px) scaled down (stretched) Bitmap from given bitmap. Parameter maxSideSize can't be 0 otherwise original Bitmap will be returned. This method keeps aspect ratio while downscaling if doKeepAspectRatioWhileStretch is true, empty space will be filled by transparent color (alpha channel/Config.ARGB_8888). Otherwise Bitmap will be scaled down using Matrix and then center cropped to desired square with dimensions according to maxSideSize. Parameter maxSideSize applies to the biggest image dimension (height or width) and if neither width nor height is greater than maxSideSize original Bitmap will be returned. And of course it is bad idea to scale image down too much, like to 10-20 px by biggest side or like. 
  
  
This method could be used to preview result of JPEG compression.  
  
    public static Bitmap getJpegFromBitmap(Bitmap bitmap, int targetJpegQuality)   
  
Returns Bitmap compressed to JPEG with quality of targetJpegQuality which you could set to some container, usually ImageView.  


    public static Bitmap getResizedBitmap(final Bitmap bitmap, int newHeight, int newWidth)  
    public static Bitmap getResizedBitmapFromResources(final int bitmapResId, final int newHeight, final int newWidth)  
    public static Bitmap getResizedBitmapFromResources(final Context context, final int bitmapResId, final int newHeight, final int newWidth)  
    public static Bitmap getResizedBitmapFromResources(final Context context, final int bitmapResId, final int newHeight, final int newWidth, final boolean isOptimistic)  
    public static Bitmap getResizedBitmapFromResources(final Resources resources, final ContentResolver contentResolver, final int bitmapResId, final int newHeight, final int newWidth)  
    public static Bitmap getResizedBitmapFromResources(final Resources resources, final ContentResolver contentResolver, final int bitmapResId, final int newHeight, final int newWidth, final boolean isOptimistic)  
   
Returns Bitmap from Drawable resources resized to given dimensions using Matrix ignoring aspect ratio if both dimensions set to value greater than 0. Respects image aspect ratio if one of dimensions set to 0 but other set to particular value.  
Returns null if given Bitmap is null or one dimensions is lower than 0 or both dimensions are set to 0 or Exception (like OOM) happens.




    /**
     * Returns instance of BitmapInfo for given image File
     *
     * @param bitmapFile - am image File
     * @return BitmapInfo or null if File is null or not readable
     */
    public static BitmapInfo getBitmapInfoFromFile(final File bitmapFile) {

    /**
     * Returns instance of BitmapInfo for given image File stream
     *
     * @param inputStream
     * @return BitmapInfo or null if stream is null or any Exception happens
     */
    public static BitmapInfo getBitmapInfoFromStream(final InputStream inputStream) {

    /**
     * Returns instance of BitmapInfo for given image Uri, needs Context so it depends to
     * Initializer's one so it has to be initialized first.
     *
     * @param uri of an image
     * @return BitmapInfo or null if Uri or Context is null (Initializer was not initialized)
     */
    public static BitmapInfo getBitmapInfoFromUri(final Uri uri) {

    /**
     * Returns Uri of given drawable resource. It needs Context so it depends to Initializer's one
     * and thus Initializer has to be initialized first.
     *
     * @param bitmapResId
     * @return BitmapInfo or null if bitmapResId==0 or Initializer was not initialized
     */
    public static BitmapInfo getBitmapInfoFromResources(final int bitmapResId) {

    /**
     * Returns Uri of given drawable resource. It needs Context so it depends to Initializer's one
     *
     * @param context
     * @param bitmapResId
     * @return BitmapInfo or null if context is null or bitmapResId==0
     */
    public static BitmapInfo getBitmapInfoFromResources(final Context context, final int bitmapResId) {

    /**
     * Returns instance of BitmapInfo for given image Uri
     *
     * @param uri     of an image
     * @param context any Context
     * @return BitmapInfo or null if Uri or Context is null
     */
    public static BitmapInfo getBitmapInfoFromUri(final Uri uri, final Context context) {

    /**
     * Class represents generic Bitmap information like heght, width and orientation (ignoring EXIF)
     * Since all fields are final and public no getters need.
     */
    public static class BitmapInfo {

    /**
     * Returns size of a bitmap in bytes
     *
     * @param bitmap
     * @return
     */
    public static int getBitmapSizeInBytes(final Bitmap bitmap) {

    //*********************************************************************************************
    //
    // Bitmap getter methods
    //
    //*********************************************************************************************

    //
    // File
    //

    /**
     * Decodes an image from File to Bitmap without any scaling
     * Uses default sideSizeLimit (0) and isOptimistic(false)
     *
     * @param bitmapFile
     * @return
     */
    public static Bitmap getBitmapFromFile(final String bitmapFile) {

    /**
     * Decodes an image from File to Bitmap without any scaling
     *
     * @param bitmapFile
     * @return
     */
    public static Bitmap getBitmapFromFile(final File bitmapFile) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     * Uses default isOptimistic = false
     * if heightLimit = 0 it will be set to DeviceInfo.getDeviceMaxSideSizeByDensity()
     *
     * @param bitmapFile
     * @param heightLimit - max image height.
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxHeight(final String bitmapFile, final int heightLimit) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     * Uses default isOptimistic(false)
     * if heightLimit = 0 it will be set to DeviceInfo.getDeviceMaxSideSizeByDensity()
     *
     * @param bitmapFile
     * @param heightLimit - max image height.
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxHeight(final File bitmapFile, final int heightLimit) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     * if heightLimit = 0 it will be set to DeviceInfo.getDeviceMaxSideSizeByDensity()
     *
     * @param bitmapFile
     * @param heightLimit  - max image height.
     * @param isOptimistic - if true may return bigger image, smaller or equal if false
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxHeight(final String bitmapFile, final int heightLimit, final boolean isOptimistic) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     *
     * @param bitmapFile
     * @param heightLimit  - max image height. Uses DeviceInfo height if 0 passed.
     * @param isOptimistic - if true may return bigger image, smaller or equal if false
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxHeight(final File bitmapFile, final int heightLimit, final boolean isOptimistic) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption
     * Uses default widthLimit = 0  and isOptimistic = false
     *
     * @param bitmapFile
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxWidth(final String bitmapFile) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption
     * Uses default widthLimit = 0 and isOptimistic = false
     *
     * @param bitmapFile
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxWidth(final File bitmapFile) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     * Uses default isOptimistic = false
     *
     * @param bitmapFile
     * @param widthLimit - max image width. Uses DeviceInfo width if 0 passed.
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxWidth(final String bitmapFile, final int widthLimit) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     * Uses default isOptimistic(false)
     *
     * @param bitmapFile
     * @param widthLimit - max image width. Uses DeviceInfo width if 0 passed.
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxWidth(final File bitmapFile, final int widthLimit) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     *
     * @param bitmapFile
     * @param widthLimit   - max image width. Uses DeviceInfo width if 0 passed.
     * @param isOptimistic - if true may return bigger image, smaller or equal if false
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxWidth(final String bitmapFile, final int widthLimit, final boolean isOptimistic) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     *
     * @param bitmapFile
     * @param widthLimit   - max image width. Uses DeviceInfo width if 0 passed.
     * @param isOptimistic - if true may return bigger image, smaller or equal if false
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxWidth(final File bitmapFile, final int widthLimit, final boolean isOptimistic) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     *
     * @param bitmapFilePath
     * @param maxSideSize    - max image side size (height or width). Uses DeviceInfo width if 0 passed.
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxSideSize(final String bitmapFilePath, final int maxSideSize) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     *
     * @param bitmapFile
     * @param maxSideSize - max image side size (height or width). Uses DeviceInfo width if 0 passed.
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxSideSize(final File bitmapFile, final int maxSideSize, final boolean isOptimistic) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     *
     * @param bitmapFilePath
     * @param maxSideSize    - max image side size (height or width). Uses DeviceInfo width if 0 passed.
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxSideSize(final String bitmapFilePath, final int maxSideSize, final boolean isOptimistic) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     *
     * @param bitmapFile
     * @param maxSideSize - max image side size (height or width). Uses DeviceInfo width if 0 passed.
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxSideSize(final File bitmapFile, final int maxSideSize) {

    /**
     * Decodes an image to Bitmap downscaling it to reduce memory consumption.
     *
     * @param bitmapFile
     * @param maxSideSize  - max image side size. Uses DeviceInfo width if 0 passed.
     * @param isOptimistic - if true may return bigger image, smaller or equal if false
     * @return
     */
    public static Bitmap getBitmapFromFileWithMaxSideSize(final File bitmapFile,
                                                          int maxSideSize,
                                                          final Boolean isByHeight,
                                                          final boolean isOptimistic) {

    public static Bitmap getResizedBitmapFromFile(final String bitmapFile, final int newHeight, final int newWidth) {

    public static Bitmap getResizedBitmapFromFile(final File bitmapFile, final int newHeight, final int newWidth) {

    public static Bitmap getResizedBitmapFromFile(final String bitmapFile, final int newHeight, final int newWidth, final boolean isOptimistic) {

    public static Bitmap getResizedBitmapFromFile(final File bitmapFile, final int newHeight, int newWidth, final boolean isOptimistic) {

    // FileDescriptor

    public static Bitmap getBitmapFromFileDescriptorWithMaxHeight(final FileDescriptor fileDescriptor, final int maxHeight) {

    public static Bitmap getBitmapFromFileDescriptorWithMaxHeight(final FileDescriptor fileDescriptor, final int maxHeight, final boolean isOptimistic) {

    public static Bitmap getBitmapFromFileDescriptorWithMaxWidth(final FileDescriptor fileDescriptor, final int maxWidth) {

    public static Bitmap getBitmapFromFileDescriptorWithMaxWidth(final FileDescriptor fileDescriptor, final int maxWidth, final boolean isOptimistic) {

    public static Bitmap getBitmapFromFileDescriptorWithMaxSideSize(final FileDescriptor fileDescriptor, final int maxSideSize) {

    public static Bitmap getBitmapFromFileDescriptorWithMaxSideSize(final FileDescriptor fileDescriptor, final int maxSideSize, final boolean isOptimistic) {

    public static Bitmap getBitmapFromFileDescriptorWithMaxSideSize(final FileDescriptor fileDescriptor,
                                                                    final int maxSideSize,
                                                                    final Boolean isByHeight,
                                                                    final boolean isOptimistic) {


    //
    // Resources
    //

    public static Bitmap getBitmapFromResources(final int drawableResId) {

    public static Bitmap getBitmapFromResources(final Context context, final int drawableResId) {

    public static Bitmap getBitmapFromResources(final Resources resources, final int drawableResId) {

    public static Bitmap getBitmapFromResourcesWithMaxHeight(final Context context, final int drawableResId, final int maxHeight) {

    public static Bitmap getBitmapFromResourcesWithMaxHeight(final Context context, final int drawableResId, final int maxHeight, final boolean isOptimistic) {

    public static Bitmap getBitmapFromResourcesWithMaxWidth(final Context context, final int drawableResId, final int maxWidth, final boolean isOptimistic) {

    public static Bitmap getBitmapFromResourcesWithMaxSideSize(final Context context, final int drawableResId, final int maxSideSize) {

    public static Bitmap getBitmapFromResourcesWithMaxSideSize(final Context context,
                                                               final int drawableResId,
                                                               final int maxSideSize,
                                                               final Boolean isByHeight,
                                                               final boolean isOptimistic) {

    public static Bitmap getBitmapFromStreamWithMaxSideSize(final InputStream inputStream,
                                                            final int maxSideSize,
                                                            final Boolean isByHeight,
                                                            final boolean isOptimistic) {

    /**
     * Returns Bitmap obtained from Raw resources folder, uses Inititalizer context so Initializer
     * must be initialized before call.
     *
     * @param mBitmapResId
     * @return
     */
    public static Bitmap getBitmapFromRawResources(final int mBitmapResId) {

    /**
     * Returns @Bitmap obtained from Raw resources folder
     *
     * @param context
     * @param mBitmapResId
     * @return
     */
    public static Bitmap getBitmapFromRawResources(final Context context, final int mBitmapResId) {

    /**
     * Returns Bitmap resized to newHeight and newWidth taken from Drawable resources.
     * Ignores image aspect ratio if both dimensions set, respects aspect ratio if only one
     * dimension (height or width) set but other is 0. Uses Initializer's context so Initializer
     * must be initialized previously otherwise returns null.
     * Returns null if Initializer has not been initialized before or bitmapResId is 0 or one
     * dimensions is lower than 0 or both dimensions are set to 0 or Exception (like OOM) happens.
     *
     * @param bitmapResId
     * @param newHeight
     * @param newWidth
     * @return resized Bitmap or null
     */
    public static Bitmap getResizedBitmapFromResources(final int bitmapResId, final int newHeight, final int newWidth) {

    /**
     * Returns Bitmap resized to newHeight and newWidth taken from Drawable resources.
     * Ignores image aspect ratio if both dimensions set, respects aspect ratio if only one
     * dimension (height or width) set but other is 0.
     * Returns null if context is null or bitmapResId is 0 or one dimensions is lower than 0 or both
     * dimensions are set to 0 or Exception (like OOM) happens.
     *
     * @param context
     * @param bitmapResId
     * @param newHeight
     * @param newWidth
     * @return resized Bitmap or null
     */
    public static Bitmap getResizedBitmapFromResources(final Context context, final int bitmapResId, final int newHeight, final int newWidth) {

    /**
     * Returns Bitmap resized to newHeight and newWidth taken from Drawable resources.
     * Ignores image aspect ratio if both dimensions set, respects aspect ratio if only one
     * dimension (height or width) set but other is 0
     * Returns null if context is null or bitmapResId is 0 or one dimensions is lower than 0 or both
     * dimensions are set to 0 or Exception (like OOM) happens.
     *
     * @param context
     * @param bitmapResId
     * @param newHeight
     * @param newWidth
     * @param isOptimistic
     * @return resized Bitmap or null
     */
    public static Bitmap getResizedBitmapFromResources(final Context context,
                                                       final int bitmapResId,
                                                       final int newHeight,
                                                       final int newWidth,
                                                       final boolean isOptimistic) {

    //
    // from Uri
    //
    public static Uri getUriOfBitmapFromResources(final int mBitmapResId) {

    public static Uri getUriOfBitmapFromResources(final Context context, final int mBitmapResId) {

    public static Uri getUriOfBitmapFromResources(final Resources resources, final int mBitmapResId) {

    public static Bitmap getBitmapFromUri(final Context context, final Uri uri) {

    public static Bitmap getBitmapFromUriWithMaxSideSize(final Uri uri, final int sideSizeLimit) {

    public static Bitmap getBitmapFromUriWithMaxSideSize(final Context context, final Uri uri, final int sideSizeLimit) {

    public static Bitmap getBitmapFromUriWithMaxSideSize(final Context context, final Uri uri, final int sideSizeLimit, final boolean isOptimistic) {

    // height limit
    public static Bitmap getBitmapFromUriWithMaxHeight(final Uri uri, final int heightLimit) {

    public static Bitmap getBitmapFromUriWithMaxHeight(final Context context, final Uri uri, final int heightLimit) {

    public static Bitmap getBitmapFromUriWithMaxHeight(final Context context, final Uri uri, final int heightLimit, final boolean isOptimistic) {

    // width limit
    public static Bitmap getBitmapFromUriWithMaxWidth(final Uri uri, final int widthLimit) {

    public static Bitmap getBitmapFromUriWithMaxWidth(final Context context, final Uri uri, final int widthLimit) {

    public static Bitmap getBitmapFromUriWithMaxWidth(final Context context, final Uri uri, final int widthLimit, final boolean isOptimistic) {

    private static int getScaleRatio(final BitmapFactory.Options bmfOptions, final int maxSideSize, final Boolean isByHeight, final boolean isOptimistic) {

    //*********************************************************************************************
    //
    // Image manipulating methods (EXIF)
    //
    //*********************************************************************************************

    /**
     * Rotates given image corresponding to EXIF.
     * Warning! Samsung and LG cameras has an EXIF bug so result may be wrong.
     * Also could produce OOM which will be caught, false will be returned in such case.
     *
     * @param targetFilePath
     * @return true if succeed and no Exception happens
     */
    public static boolean rotateBitmapByExifAndSave(final String targetFilePath) {

    /**
     * Rotates given image corresponding to EXIF.
     * Warning! Samsung and LG cameras has an EXIF bug so result may be wrong.
     * Also could produce OOM which will be caught, false will be returned in such case.
     *
     * @param targetFile
     * @return true if succeed and no Exception happens
     */
    public static boolean rotateBitmapByExifAndSave(final File targetFile) {

    /**
     * Detects and returns image rotate angle bty its EXIF information.
     * WARNING! Samsung and LG cameras has well known bug and their EXIF is invalid.
     *
     * @param targetFile
     * @return
     */
    public static int getExifRotateAngle(final File targetFile) {

    /**
     * Detects and returns image rotate angle bty its EXIF information.
     * WARNING! Samsung and LG cameras has well known bug and their EXIF is invalid. This
     * method has a workaround which may help.
     *
     * @param context
     * @param uri
     * @return
     */
    public static float getExifRotateAngle(final Context context, final Uri uri) {


    /**
     * Returns Bitmap rotated according to EXIF.
     * WARNING! Samsung and LG cameras has well known bug and their EXIF is invalid.
     *
     * @param targetFilePath
     * @return Bitmap or null if targetFilePath is null or OOM/other Exception happens
     */
    public static Bitmap getRotatedBitmapByExif(final String targetFilePath) {

    /**
     * Returns Bitmap rotated according to EXIF.
     * WARNING! Samsung and LG cameras has well known bug and their EXIF is invalid.
     *
     * @param targetFile
     * @return Bitmap or null if targetFile is null/not readable or OOM/other Exception happens
     */
    public static Bitmap getRotatedBitmapByExif(final File targetFile) {

    /**
     * Returns Bitmap rotated according to EXIF limiting the resulting image size.
     * WARNING! Samsung and LG cameras has well known bug and their EXIF is invalid.
     *
     * @param targetFilePath
     * @param maxSideSize    - the biggest image dimension (height or width) limit
     * @return Bitmap or null if targetFile is null/not readable or OOM/other Exception happens
     */
    public static Bitmap getRotatedBitmapByExif(final String targetFilePath, final int maxSideSize) {

    /**
     * Returns Bitmap rotated according to EXIF limiting the resulting image size.
     * WARNING! Samsung and LG cameras has well known bug and their EXIF is invalid.
     *
     * @param targetFile
     * @param maxSideSize - the biggest image dimension (height or width) limit
     * @return Bitmap or null if targetFile is null/not readable or OOM/other Exception happens
     */
    public static Bitmap getRotatedBitmapByExif(final File targetFile, final int maxSideSize) {

    /**
     * Returns Bitmap rotated according to EXIF limiting the resulting image size.
     * WARNING! Samsung and LG cameras has well known bug and their EXIF is invalid. This method
     * includes workaround so it may work for such devices.
     *
     * @param context
     * @param targetUri
     * @param maxSideSize - the biggest image dimension (height or width) limit
     * @return Bitmap or null if targetFile is null/not readable or OOM/other Exception happens
     */
    public static Bitmap getRotatedBitmapByExif(final Context context, final Uri targetUri, final int maxSideSize) {


    //*********************************************************************************************
    //
    // Image manipulating methods
    //
    //*********************************************************************************************

    /**
     * Returns square scaled down (stretched) Bitmap from source bitmap using parameter maxSideSize
     *
     * @param bitmap
     * @param maxSideSize
     * @return
     */
    public static Bitmap getSquareBitmap(final Bitmap bitmap, final int maxSideSize) {

    /**
     * Returns square scaled down (stretched) Bitmap from source bitmap using parameter maxSideSize
     * Respects bitmap's aspect ratio if doKeepAspectRatioWhileStretch is true  and returns Bitmap
     * with alpha channel  (Config.ARGB_8888) for empty space.
     *
     * @param bitmap
     * @param sideSize
     * @param doKeepAspectRatioWhileStretch
     * @return
     */
    public static Bitmap getSquareBitmap(final Bitmap bitmap, final int sideSize, final boolean doKeepAspectRatioWhileStretch) {

    /**
     * Returns given Bitmap resized the to given dimensions using Matrix ignoring aspect ratio if
     * both dimensions set to value greater than 0. Respects image aspect ratio if one of
     * dimensions set to 0 but other set to particular value.
     * Returns null if given Bitmap is null or one dimensions is lower than 0 or both dimensions are
     * set to 0 or Exception (like OOM) happens.
     *
     * @param bitmap    Bitmap to resize
     * @param newHeight height to resize to
     * @param newWidth  width to resize to
     * @return resized Bitmap or null
     */
    public static Bitmap getResizedBitmap(final Bitmap bitmap, int newHeight, int newWidth) {

    /**
     * Returns Bitmap being set to given @ImageView
     *
     * @param imageView
     * @return
     */
    public static Bitmap getBitmapFromImageView(final ImageView imageView) {

    /**
     * This method returns a Bitmap related to given Drawable.
     *
     * @param drawable Drawable resource of image
     * @return @Bitmap whose resource id was passed to method.
     */
    public static Bitmap getBitmapFromDrawable(final Drawable drawable) {

    /**
     * Combines two images (overlay), as a result first image will be covered by the second one
     * resulting width is the biggest width of two images and same with height
     *
     * @param context      - to use to get drawable from resources (bitmap2ResId)
     * @param bitmap1      - bitmap to add to
     * @param bitmap2ResId - resource ID of drawable to add to bitmap1
     * @return
     */
    public static Bitmap getBitmapByAddImages(final Context context, final Bitmap bitmap1, final int bitmap2ResId) {

    /**
     * Combines two images (overlay), as a result first image will be covered by the second one
     * resulting width is the biggest width of two images and same with height
     *
     * @param context      - to use to get drawable from resources (bitmap1ResId)
     * @param bitmap1ResId - resource ID of drawable to add bitmap2 to
     * @param bitmap2      - bitmap to be added
     * @return
     */
    public static Bitmap getBitmapByAddImages(final Context context, final int bitmap1ResId, final Bitmap bitmap2) {

    /**
     * Combines two images (overlay), as a result first image will be covered by the second one
     * resulting width is the biggest width of two images and same with height
     *
     * @param bitmap1
     * @param bitmap2
     * @return
     */
    public static Bitmap getBitmapByAddImages(Bitmap bitmap1, final Bitmap bitmap2) {


    /**
     * Joins two images horizontally, 2nd image will be joined to the right of the 1st image.
     * Resulting height will be taken from the biggest (by height) image
     *
     * @param bitmapLeft  - bitmap to add to (stays at left in a resulting image)
     * @param bitmapRight - bitmap to be added to left bitmap (stays at right in a resulting image)
     * @return
     */
    public static Bitmap getBitmapOfJoinedImagesHorizontally(final Bitmap bitmapLeft, final Bitmap bitmapRight)         

    /**
     * Joins two images vertically, the second image top will be joined to the 1st image bottom
     * Resulting width will be taken from the biggest (by width) image
     *
     * @param bitmapTop
     * @param bitmapBottom
     * @return
     */
    public static Bitmap getBitmapOfJoinedImagesVertically(final Bitmap bitmapTop, final Bitmap bitmapBottom) {

    /**
     * Returns Bitmap compressed to Jpeg with quality of targetJpegQuality
     * its is might be useful to make a preview of resulting quality loss
     *
     * @param bitmap
     * @param targetJpegQuality
     * @return
     */
    public static Bitmap getJpegFromBitmap(Bitmap bitmap, int targetJpegQuality) {

    /**
     * Saves given image to a File in a JPEG format with given quality
     *
     * @param bitmap
     * @param imageFile - target file to save JPEG to
     * @param quality   - percentage of quality, 1-100, 0 means 100
     * @return
     */
    public static boolean saveBitmapToJPEGFile(final Bitmap bitmap, final File imageFile, int quality) {

    /**
     * Saves given image to a File in a PNG format
     *
     * @param bitmap
     * @param imageFile - target file to save PNG to
     * @return
     */
    public static boolean saveBitmapToPNGFile(final Bitmap bitmap, final File imageFile) {

    /**
     * Deletes a copy of a photo which could be created on some devices while using camera
     *
     * @param context
     */
    public static void deleteLastTakenPhotoDupe(final Context context) {

    /**
     * Returns blurred blurred copy of given image
     *
     * @param resources
     * @param drawableResId
     * @param radius - must be greater than 1
     * @return
     */
    public static Bitmap getBlurredBitmap(final Resources resources, final int drawableResId, final int radius) 

    /**
     * Returns blurred copy of given image
     *
     * @param bitmapToBlur
     * @param radius - must be greater than 1
     * @return
     */
    public static Bitmap getBlurredBitmap(final Bitmap bitmapToBlur, final int radius) {

    /**
     * Blurs given image
     *
     * @param bitmapToBlur - Bitmap to apply blur to
     * @param radius - must be greater than 1
     */
    public static void blurBitmap(final Bitmap bitmapToBlur, final int radius) {


    /**
     * Takes screenshot of root view of the activity.
     *
     * @param activity - target Activity
     * @return Bitmap or null if root View could not be found
     */
    public static Bitmap getScreenShotOfActivity(final Activity activity) {

    /**
     * Takes screenshot of view (identified by given id) of the activity.
     *
     * @param activity - Activity holding/managing target View
     * @param id - target View's ID
     * @return Bitmap or null if View could not be found
     */
    public static Bitmap getScreenShotOfActivityView(final Activity activity, final int id) {

    /**
     * Takes a screenshot of the view.
     *
     * @param view - target View
     * @return - Bitmap or null if View is null
     */
    public static Bitmap getScreenShotOfView(final View view) {

    /**
     * Takes a screenshot with deisred dimensions of the view.
     *
     * @param view - target View
     * @param width - desired width of screenshot
     * @param height - desired height of screenshot
     * @return - Bitmap or null if View is null
     */
    public static Bitmap getScreenShotOfView(final View view, final int width, final int height) {

    /**
     * Returns cropped from center image with previous scaling. Works with File.
     *
     * @param bitmapFile - File to get image from
     * @param cropToHeight - target height
     * @param cropToWidth - target width
     * @return - cropped Bitmap
     */
    public static Bitmap getBitmapByCropFromCenterWithScaling(final File bitmapFile, final int cropToHeight, final int cropToWidth) {

    /**
     * Returns cropped from center image with previous scaling. Works with Resources.
     * Uses Context from Initializer so it must be initialized before
     *
     * @param bitmapResId - resource ID to get image of
     * @param cropToHeight - target height
     * @param cropToWidth - target width
     * @return - cropped Bitmap
     */
    public static Bitmap getBitmapByCropFromCenterWithScaling(final int bitmapResId, final int cropToHeight, final int cropToWidth) {

    /**
     * Returns cropped from center image with previous scaling. Works with Resources.
     *
     * @param context - to have access to resources
     * @param bitmapResId - resource ID to get image of
     * @param cropToHeight - target height
     * @param cropToWidth - target width
     * @return - cropped Bitmap or null if given context, bitmap is null or of dimensions is 0
     */
    public static Bitmap getBitmapByCropFromCenterWithScaling(final Context context, final int bitmapResId, final int cropToHeight, final int cropToWidth) {

    /**
     * Returns cropped from center image.
     *
     * @param bitmapToScale - image to crop&scale
     * @param cropToHeight - target height
     * @param cropToWidth - target width
     * @return - cropped Bitmap or null if given bitmap is null or of dimensions is 0
     */
    public static Bitmap getBitmapByCropFromCenterWithScaling(final Bitmap bitmapToScale, final int cropToHeight, final int cropToWidth) {

    /**
     * Returns Bitmap cropped from center of given image
     *
     * @param bitmapToCrop - Bitmap to crop from
     * @param cropToHeight - target height
     * @param cropToWidth - target width
     * @return - cropped Bitmap or null if given bitmap is null or of dimensions is 0
     */
    public static Bitmap getCroppedFromCenterBitmap(final Bitmap bitmapToCrop, final int cropToHeight, final int cropToWidth) {

    /**
     * Sets given Bitmap image to background of given View according to API level
     *
     * @param view
     * @param bitmap
     */
    public static void setBackground(final View view, final Bitmap bitmap) {

    /**
     * Sets given drawable image (drawableResId) to background of given View according to API level
     *
     * @param view
     * @param drawableResId
     */
    public static void setBackground(View view, int drawableResId) {

    /**
     * Sets given Drawable image to background of given View according to API level
     *
     * @param view
     * @param bitmap
     */
    public static void setBackground(final View view, final BitmapDrawable bitmap) {

    /**
     * Returns byte array of JPEG compressed Bitmap image
     *
     * @param bitmap - bitmap to compress to JPEG
     * @param jpegQuality - target JPEG quality
     * @return
     */
    public static byte[] getJPEGByteArrayFromBitmap(final Bitmap bitmap, final int jpegQuality) {

    /**
     * Returns byte array of JPEG compressed image from File
     *
     * @param imageFilePath - image file path
     * @param jpegQuality - target JPEG quality
     * @return
     */
    public static byte[] getJPEGByteArrayFromFile(final String imageFilePath, final int jpegQuality) {

    /**
     * Returns byte array of JPEG compressed image from File
     *
     * @param imageFile - image File
     * @param jpegQuality - target JPEG quality
     * @return
     */
    public static byte[] getJPEGByteArrayFromFile(final File imageFile, final int jpegQuality) {

    /**
     * Returns byte array of JPEG compressed image from given File
     *
     * @param imageFile - image File
     * @param maxSideSize - limit of the bigger dimension
     * @param jpegQuality - target JPEG quality
     * @return
     */
    public static byte[] getJPEGByteArrayFromFile(final String imageFile, final int maxSideSize, final int jpegQuality) {

    /**
     * Returns byte array of JPEG compressed image from given File
     *
     * @param imageFile - image File
     * @param maxSideSize - limit of the bigger dimension
     * @param jpegQuality - target JPEG quality
     * @return
     */
    public static byte[] getJPEGByteArrayFromFile(final File imageFile, final int maxSideSize, final int jpegQuality) {

    /**
     * Returns byte array of JPEG compressed image from given drawable resource
     *
     * @param imageResId - image drawable resource ID (R.drawable.ID)
     * @param jpegQuality - target JPEG quality
     * @return
     */
    public static byte[] getJPEGByteArrayFromResources(final int imageResId, final int jpegQuality) {

    /**
     * Returns byte array of JPEG compressed image from given drawable resource
     *
     * @param context - to get access to Resources
     * @param imageResId - drawable resource ID (R.drawable.ID)
     * @param jpegQuality - target JPEG quality
     * @return
     */
    public static byte[] getJPEGByteArrayFromResources(final Context context, final int imageResId, final int jpegQuality) {

    /**
     * Returns byte array of JPEG compressed image from given drawable resource
     *
     * @param imageResId - drawable resource ID (R.drawable.ID)
     * @param maxSideSize - limit of bigger image side size
     * @param jpegQuality - target JPEG quality
     * @return
     */
    public static byte[] getJPEGByteArrayFromResources(final int imageResId, final int maxSideSize, final int jpegQuality) {

    /**
     * Returns byte array of JPEG compressed image from given drawable resource
     *
     * @param context - to get access to Resources
     * @param imageResId - drawable resource ID (R.drawable.ID)
     * @param maxSideSize - limit of bigger image side size
     * @param jpegQuality - target JPEG quality
     * @return
     */
    public static byte[] getJPEGByteArrayFromResources(final Context context, final int imageResId, final int maxSideSize, final int jpegQuality) {

    /**
     * Returns byte array of PNG compressed image
     *
     * @param bitmap - image to compress
     * @return
     */
    public static byte[] getPNGByteArrayFromBitmap(final Bitmap bitmap) {

    /**
     * Returns byte array of PNG compressed image
     *
     * @param imageFile - image File path
     * @return
     */
    public static byte[] getPNGByteArrayFromFile(final String imageFile) {

    /**
     * Returns byte array of PNG compressed image
     *
     * @param image - image File
     * @return
     */
    public static byte[] getPNGByteArrayFromFile(final File image) {

    /**
     * Returns byte array of PNG compressed image
     *
     * @param imageFile - image File path
     * @param maxSideSize - limit of bigger image side size
     * @return
     */
    public static byte[] getPNGByteArrayFromFile(final String imageFile, final int maxSideSize) {

    /**
     * Returns byte array of PNG compressed image
     *
     * @param image - image File
     * @param maxSideSize - limit of bigger image side size
     * @return
     */
    public static byte[] getPNGByteArrayFromFile(final File image, final int maxSideSize) {

    /**
     * Returns byte array of PNG compressed image
     *
     * @param context - to get access to Resources
     * @param imageResId - drawable resource ID (R.drawable.ID)
     * @return
     */
    public static byte[] getPNGByteArrayFromResources(final Context context, final int imageResId) {

    /**
     * Returns byte array of PNG compressed image
     *
     * @param context - to get access to Resources
     * @param imageResId - drawable resource ID (R.drawable.ID)
     * @param maxSideSize - limit of bigger image side size
     * @return
     */
    public static byte[] getPNGByteArrayFromResources(final Context context, final int imageResId, final int maxSideSize) {

    /**
     * Returns round (circle) image
     *
     * @param bitmap
     * @return
     */
    public static Bitmap getRoundBitmap(final Bitmap bitmap) {

    /**
     * Returns round (circle) image
     *
     * @param bitmap
     * @param diameter
     * @return
     */
    public static Bitmap getRoundBitmap(final Bitmap bitmap, final int diameter) {

    /**
     * Returns round (circle) image
     *
     * @param bitmap
     * @return
     */
    public static Bitmap getCircleBitmap(final Bitmap bitmap) {

    /**
     * Returns round (circle) image of given diameter
     *
     * @param bitmap
     * @param diameter
     * @return
     */
    public static Bitmap getCircleBitmap(final Bitmap bitmap, final int diameter) {

    /**
     * Returns round (circle) image with diameter of smallest image side size
     *
     * @param bitmap
     * @return
     */
    public static Bitmap getCircleWrappedBitmap(final Bitmap bitmap) {

    /**
     * Returns round (circle) image of given diameter
     *
     * @param bitmap
     * @param diameter
     * @return
     */
    public static Bitmap getCircleWrappedBitmap(final Bitmap bitmap, int diameter) {

    /**
     * Returns Black&White (grey scaled) image
     *
     * @param orginalBitmap
     * @return
     */
    public static Bitmap getBlackAndWhiteBitmap(final Bitmap orginalBitmap) {

    /**
     * Returns Black&White (grey scaled) image
     *
     * @param orginalBitmap
     * @return
     */
    public static Bitmap getBlackAndWhiteBitmapARGB8888(final Bitmap orginalBitmap) {

    /**
     * Returns Black&White (grey scaled) image
     *
     * @param orginalBitmap
     * @return
     */
    public static Bitmap getBlackAndWhiteBitmapRGB565(final Bitmap orginalBitmap) {

    /**
     * Returns Black&White (grey scaled) image
     *
     * @param orginalBitmap
     * @param bitmapConfig
     * @return
     */
    public static Bitmap getBlackAndWhiteBitmap(final Bitmap orginalBitmap, Bitmap.Config bitmapConfig) {

    /**
     * Returns rotated by given angle bitmap
     *
     * @param bitmap
     * @param angle
     * @return
     */
    public static Bitmap getRotatedBitmapByAngle(final Bitmap bitmap, final float angle) {

    /**
     * Returns Base64 encoded byte[] of image
     *
     * @param imageFile
     * @return
     */
    public String getBase64EncodedImage(final File imageFile) {

    /**
     * Returns Base64 encoded byte[] of image
     *
     * @param image
     * @return
     */
    public String getBase64EncodedPNG(final Bitmap image) {

    /**
     * Returns Base64 encoded byte[] of image
     *
     * @param image
     * @param jpegQuality
     * @return
     */
    public String getBase64EncodedJPEG(final Bitmap image, final int jpegQuality) {

    /**
     * Returns Drawable converted from Bitmap, uses Initializer context
     *
     * @param bitmap
     * @return
     */
    public static Drawable getDrawableFromBitmap(final Bitmap bitmap) {

    /**
     * Returns Drawable converted from Bitmap
     *
     * @param bitmap
     * @param context
     * @return
     */
    public static Drawable getDrawableFromBitmap(final Bitmap bitmap, final Context context) {
