This class intended to help to access to external flash drive which was represented by removable SD(TF) card. You can get the app cache folder, know if drive is accessible to read or write, etc.

    /**
     * Returns the free space in bytes available on External Storage Drive (SD card)
     * or -1 if storage is not available (UNMOUNTED, etc)
     *
     * @return long
     */
    public static long getAvailableSpace() {

    /**
     * returns External Storage Drive (SD card) root path
     *
     * @return String
     */
    public static File getSDRootPath() {

    /**
     * Returns a file for storing a preview of an image by its url
     * based on MD5(url) on External Storage Drive in cache directory.
     * Creates path (mkdirs) if necessary.
     *
     * @param url of image
     * @return File to save the image to or null if given url is null
     */
    public static File getFileForPreviewImageCaching(final URL url) {

    /**
     * Returns a file for storing a preview of an image by its url
     * based on MD5(url) on External Storage Drive in cache directory.
     * Creates path (mkdirs) if necessary.
     *
     * @param sURL - String url of image
     * @return File to save the image to or null if given url is null
     */
    public static File getFileForPreviewImageCaching(final String sURL) {

    /**
     * Returns a file to store downloading image to. The file name is
     * based on MD5(url) and its path leads to External Storage Drive
     * cache directory.	Creates path (mkdirs) if necessary.
     *
     * @param url - of an image
     * @return
     */
    public static File getFileForImageCaching(final URL url) {

    /**
     * Returns a file to store downloading image to. The file name is
     * based on MD5(url) and its path leads to External Storage Drive
     * cache directory.	Creates path (mkdirs) if necessary.
     *
     * @param sURL - String url of an image
     * @return
     */
    public static File getFileForImageCaching(final String sURL) {

    /**
     * Checks if given image was already cached/stored. File name is
     * based on MD5(url) and its path leads to External Storage Drive
     * cache directory.	Creates path (mkdirs) if necessary.
     *
     * @param url of an image
     * @return true if file with such name exists of false otherwise
     */
    public static boolean isImageCached(final URL url) {

    /**
     * Checks if given image was already cached/stored. File name is
     * based on MD5(url) and its path leads to External Storage Drive
     * cache directory.	Creates path (mkdirs) if necessary.
     *
     * @param sURL - String url of an image
     * @return true if file with such name exists of false otherwise
     */
    public static boolean isImageCached(final String sURL) {

    /**
     * Generates a temporary file ensuring its path exists (mkdirs)
     * Its path leads to an External Storage Drive if drive is available
     * or using context.getCacheDir() otherwise.
     *
     * @param fileExtension - with or without leading dot. leading dot
     *                      will be added if not provided.
     * @return
     */

    public static File getTempFile(String fileExtension) {
    /**
     * Generates a temporary file ensuring its path exists (mkdirs)
     * Its path leads to an External Storage Drive if drive is available
     * or using context.getCacheDir() otherwise.
     *
     * @return
     */
    public static File getTempFile() {

    /**
     * Stores/caches the image on SD card using URL to generate
     * an unique filename based on MD5(URL). Uses getFileForImageCaching(URL)
     *
     * @param sURL
     * @param img
     * @return boolean success
     */
    public static boolean saveImage(final String sURL, final byte[] img) {

    /**
     * method returns prepared file name based on MD5 of it's URL
     *
     * @param sURL
     * @return
     */
    private static File getFile(final String sURL) {

    /**
     * Generates a file to store image preview to. Basically it
     * adds the "/preview" string to the given url and then
     * calls getFileForImageCaching(resulting URL)
     *
     * @param sURL
     * @return File to store image preview to or null if sURL is null
     */
    private static File getPreviewFile(final String sURL) {

    /**
     * Checks if SD card available
     *
     * @return boolean
     */
    public static boolean isExternalStorageAvailable() {

    public static boolean isExternalStorageWritePermissionGranted() {

    public static boolean isExternalStorageReadPermissionGranted() {


    /**
     * Checks if SD card available to read from
     *
     * @return boolean
     */
    public static boolean isReadable() {

    /**
     * Checks if SD card available to read from
     *
     * @return boolean
     */
    public static boolean isExternalStorageReadable() {

    /**
     * Checks if SD card available to write to
     *
     * @return boolean
     */
    public static boolean isWriteable() {

    /**
     * Checks if SD card available to write to
     *
     * @return boolean
     */
    public static boolean isExternalStorageWritable() {

    /**
     * method used to clear/empty the cache by deleting stored/cached images
     * (basically all the files) in getCacheDir() directory.
     * Does not delete subdirectories and its files
     *
     * @return boolean success
     */
    public static boolean clearImagesCache() {

    /**
     * method used to clear/empty the cache by deleting stored/cached files (images)
     * in getCacheDir() directory. Does not delete subdirectories and its files
     *
     * @return boolean success
     */
    public static boolean clearCacheFilesOnly() {

    /**
     * method used to clear/empty the cache by deleting all of stored files and dirs
     *
     * @return boolean success
     */
    public static boolean clearCacheFilesAndDirs() {

    /**
     * Returns a temporary directory (app cache directory) on External Storage Drive
     * if its available or based on context.getCacheDir() otherwise.
     * This class must be initialized by calling the init() method before or null
     * could be returned instead.
     *
     * @return File or null if class wasn't initialized previously
     */
    public static File getTempDir() {

    /**
     * Returns a temporary directory (app cache directory) on External Storage Drive
     * if its available or based on context.getCacheDir() otherwise
     * This class must be initialized by calling the init() method before or null
     * could be returned instead.
     *
     * @return File or null if class wasn't initialized previously
     */
    public static File getCacheDir() {

    /**
     * Returns a temporary directory (app cache directory) on External Storage Drive
     * if its available or based on context.getCacheDir() otherwise
     * This class must be initialized by calling the init() method before or null
     * could be returned instead.
     *
     * @return File or null if class wasn't initialized previously
     */
    public static File getCacheDir(Context context) {

    public static String[] getAPKExpansionFiles(final int mainVersion, final int patchVersion) {

    /**
     * Returns the array of all app expansion files
     * The path is External_Storage_Drive/Android/obb/app_package
     * If mainVersion is given then patchVersion ignored and otherwise.
     *
     * @param context      To get the app package from
     * @param mainVersion  target Main version
     * @param patchVersion target Patch version
     * @return
     */
    public static String[] getAPKExpansionFiles(final Context context, final int mainVersion, final int patchVersion) {

    public static File getAPKExpansionFile(int mainVersion) {

    /**
     * Returns the expansion file by its mainVersion
     * the path is External_Storage_Drive/Android/obb/app_package
     *
     * @param context     To get the app package from
     * @param mainVersion target Main version
     * @return
     */
    public static File getAPKExpansionFile(Context context, int mainVersion) {

    /**
     * Returns a set of found external paths
     *
     * @return
     */
    public static HashSet<String> getExternalMounts() {

    /**
     * Returns all available SD-Cards in the system (including emulated)
     * <p>
     * Warning: Hack! Based on Android source code of version 4.3 (API 18)
     * Because there is no standard way to get it.
     * TODO: Test on future Android versions 4.4+
     *
     * @return paths to all available SD-Cards in the system (include emulated)
     */
    public static HashSet<String> getStorageDirectories() {

    private static void initOnDemand() {
