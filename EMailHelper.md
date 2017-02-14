Basically its a set of handy methods to prepare an E-Mail using standard Android **Intent.**

**`isValidEmail`**, boolean, returns true if given String might be a valid E-Mail address. Based on standard pattern.

Sending E-Mails methods with variety sets of parameters.

    public static void sendEmail(Context context,
                                 final String receiver,
                                 final String subject,
                                 final String text
    )
Starts EMail intent with filled by given receiver, subject and text (message)

    public static void sendEmail(Context context,
                                 final String[] receivers,
                                 final String subject,
                                 final String text)
Starts EMail intent with filled by given receiver, subject and text


    public static void sendEmail(final Context context,
                                 final String receiver,
                                 final String subject,
                                 final String text,
                                 final String pickerTitle,
                                 final String securityErrorMessage,
                                 final String noAssociatedAppErrorMessage)
Starts EMail intent with filled by given receiver, subject and text

    public static void sendEmail(final Context context,
                                 final String[] receivers,
                                 final String subject,
                                 final String text,
                                 String pickerTitle,
                                 String securityExceptionMessage,
                                 String noAssociatedAppErrorMessage) 

Starts EMail intent with filled by given receiver, subject and text


mail with attaches
    public static void sendEmail(Context context,
                                 final String receiver,
                                 final String subject,
                                 final String text,
                                 final File... files)
Starts EMail intent with filled by given receiver, subject, text and Files as attachments

    /**
     * 
     *
     * @param context
     * @param receivers
     * @param subject
     * @param text
     */
    public static void sendEmail(Context context,
                                 final String[] receivers,
                                 final String subject,
                                 final String text,
                                 final File... files)
Starts E-Mail intent with filled by given receiver, subject, text and array of files as attaches


    public static void sendEmail(Context context,
                                 final String receiver,
                                 final String subject,
                                 final String text,
                                 final String pickerTitle,
                                 final String securityErrorMessage,
                                 final String noAssociatedAppErrorMessage,
                                 final File... files)


    public static void sendEmail(Context context,
                                 final String[] receivers,
                                 final String subject,
                                 final String text,
                                 String pickerTitle,
                                 String securityExceptionMessage,
                                 String noAssociatedAppErrorMessage,
                                 final File... files) 

