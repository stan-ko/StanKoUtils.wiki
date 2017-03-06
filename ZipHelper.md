ZipHelper has methods to manage a zip archived files. It has methods for adding files to existing zip archive, creating zip archives or unzipping files.

    public static void zip(File[] files, File zipFileName)  
    public static void zip(String[] files, String zipFileName)  
zips given array of files to archive represented by given zipFileName. The only difference is files representation, File representing corresponding file or String representing corresponding file path.

    public static void zip(final String fileToAddToZip, String targetZipFile)  
    public static void zip(final File fileToAddToZip, File targetZipFile)  
adds a file to existing zip archive. The only difference is files representation, File representing corresponding file or String representing corresponding file path.

    public void unzip(final String zipFile, final String targetLocation)  
    public void unzip(final File zipFile, final File targetLocation)  
extracts zip archive to a given location. The only difference is files representation, File representing corresponding file or String representing corresponding file path.