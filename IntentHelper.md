public class IntentHelper {

    public static boolean openUrlInBrowser(final Context context, final String url)
Opens geven url in an external browser like Google Chrome or any other chosen by user in a picker browser if there are more than 1 installed. Returns false in case of SecurityException or no browser app could be found at all.


    public static Intent getExplicitIntent(Context context, Intent implicitIntent) {
Android L (lollipop, API 21) introduced a new problem when trying to invoke implicit intent,  
"java.lang.IllegalArgumentException: Service Intent must be explicit"  
If you are using an implicit intent, and know only 1 target would answer this intent,  
This method will help you turn the implicit intent into the explicit form.  
Inspired by SO answer: http://stackoverflow.com/a/26318757/1446466  



    public static void shareByEmail(final Context context,
                                    final String[] receivers,
                                    final String subject,
                                    final String text,
                                    String pickerTitle,
                                    String securityExceptionMessage,
                                    String noAssociatedAppErrorMessage)  
Starts EMail intent with filled by given receiver, subject and text, uses EMailHelper.sendEmail() method.



    public static void shareByEmail(final Context context,
                                    final String subject,
                                    final String text,
                                    String pickerTitle,
                                    String securityExceptionMessage,
                                    String noAssociatedAppErrorMessage)
Starts EMail intent with filled by given receiver, subject and text, uses EMailHelper.sendEmail() method.



    public static void shareByEmail(final Context context,
                                    final String subject,
                                    final String text,
                                    String pickerTitle)
Starts EMail intent with filled by given receiver, subject and text, uses EMailHelper.sendEmail() method.



    public static void shareByEmail(final Context context,
                                    final String subject,
                                    final String text)
Starts EMail intent with filled by given receiver, subject and text, uses EMailHelper.sendEmail() method.



    public static boolean shareText(final Context context,
                                    final String text)
Starts sharing intent to share a text. This Intent could be handled by any application like ES Explorer, Social Networking apps, etc.
It creates Intent for Intent.ACTION_SEND action and puts given text as Intent.EXTRA_TEXT with type "text/plain".


    public static boolean shareText(final Context context,
                                    final String text,
                                    final String pickerTitle)
Starts sharing intent to share a text. This Intent could be handled by any application like ES Explorer, Social Networking apps, etc.
It creates Intent for Intent.ACTION_SEND action and puts given text as Intent.EXTRA_TEXT with type "text/plain".
The only difference to previous method is pickerTitle - a custom application picker title


    public static boolean shareImage(final Context context,
                                     final File imageFile)  
Starts sharing intent to share a text. This Intent could be handled by any application which could handle images like Social Networking apps, ES Explorer, etc.
It creates Intent for Intent.ACTION_SEND action and puts given image file as Intent.EXTRA_STREAM with type "image/*". 
The only difference to previous method is pickerTitle - a custom application picker title

    public static boolean shareImage(final Context context,
                                     final File imageFile,
                                     final String shareMessage,
                                     final String pickerTitle)  
Starts sharing intent to share a text. This Intent could be handled by any application which could handle images with text message like Social Networking apps.
It creates Intent for Intent.ACTION_SEND action and puts given image file as Intent.EXTRA_STREAM with type "image/*". The shareMessage will be added as Intent.EXTRA_TEXT with type "text/plain".
The pickerTitle is a custom application picker title.



    public static boolean shareAudio(final Context context,
                                     final File messageFileMp3)
    {
        return shareAudio(context, messageFileMp3, null, null);
    }

    public static boolean shareAudio(final Context context,
                                     final File messageFileMp3,
                                     final String shareMessage,
                                     final String pickerTitle)
    {
        final Intent sharingIntent = new Intent(Intent.ACTION_SEND);
        sharingIntent.putExtra(Intent.EXTRA_STREAM, Uri.fromFile(messageFileMp3));
        if (!TextUtils.isEmpty(shareMessage))
            sharingIntent.putExtra(Intent.EXTRA_TEXT, shareMessage);
        sharingIntent.setType("audio/*");
        return startIntent(context, sharingIntent, pickerTitle);
    }

    private static boolean startIntent(final Context context, final Intent sharingIntent, final String pickerTitle) {
        boolean isSharingIntentStarted = true;
        try {
            if (TextUtils.isEmpty(pickerTitle))
                context.startActivity(Intent.createChooser(sharingIntent, "Share using"));
            else
                context.startActivity(Intent.createChooser(sharingIntent, pickerTitle));
        } catch (ActivityNotFoundException e) {
//                Toast.makeText(context, noAssociatedAppErrorMessage, Toast.LENGTH_LONG).show();
            isSharingIntentStarted = false;
        } catch (SecurityException e) {
//                Toast.makeText(context, securityExceptionMessage, Toast.LENGTH_LONG).show();
            isSharingIntentStarted = false;
        }
        return isSharingIntentStarted;
    }

    /**
     * Dials phone number
     * @param context
     * @param phoneNumber
     * @return
     */
    public static boolean dialPhoneNumber(final Context context, final String phoneNumber) {
        boolean isStarted = true;
        Intent intent = new Intent(Intent.ACTION_DIAL);
        intent.setData(Uri.parse("tel:" + phoneNumber));
        // could be device with no browser installed OR SecurityException
        try {
            if (intent.resolveActivity(context.getPackageManager()) != null)
                context.startActivity(intent);
//        } catch (SecurityException e) {
//            e.printStackTrace();
        } catch (Exception e) {
            isStarted = false;
            e.printStackTrace();
        }
        return isStarted;
    }

    /**
     * Shows map positioned by geoLocation
     * @param context
     * @param geoLocation
     * @return
     */
    public static boolean showMap(final Context context, final Uri geoLocation) {
        boolean isStarted = true;
        final Intent intent = new Intent(Intent.ACTION_VIEW);
        intent.setData(geoLocation);
        // could be device with no browser installed OR SecurityException
        try {
            if (intent.resolveActivity(context.getPackageManager()) != null)
                context.startActivity(intent);
//        } catch (SecurityException e) {
//            e.printStackTrace();
        } catch (Exception e) {
            isStarted = false;
            e.printStackTrace();
        }
        return isStarted;
    }

}