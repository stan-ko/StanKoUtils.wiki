SmsMmsHelper is intended to help you sending SMS or MMS, basically it calls corresponding Android Intent. Its methods are very similar to EMailHelper.  

    public static void sendSMS(final Context context,
                               final String phoneNumber,
                               final String text2Send)  

    public static void sendSMS(final Context context,
                               final String phoneNumber,
                               final String text2Send,
                               String pickerTitle,
                               String securityExceptionMessage,
                               String noAssociatedAppErrorMessage)  

    public static void sendMMS(final Context context,
                               final String phoneNumbers,
                               final String text2Send,
                               final File file)  

    public static void sendMMS(final Context context,
                               final String phoneNumbers,
                               final String text2Send,
                               String pickerTitle,
                               String securityExceptionMessage,
                               String noAssociatedAppErrorMessage,
                               final File file)  

