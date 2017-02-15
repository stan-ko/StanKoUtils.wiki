It is a class helping instantiate custom fonts located in assets/fonts directory of a project. It caches instantiated fonts in a HashMap.

    public static Typeface getFont(final Context context, final String fontFileName)
returns Typeface for given font file. If font could not be instantiated for some reason Typeface.NORMAL (a regular) font will be returned.

    public static void setFontToView(final TextView view, final String font)
Instantiates and applies given font to a given view (any successor of a TextView, like EditText, Button and so on)

    public static void setFontToViews(final Typeface mFont, final TextView... views)
Instantiates and applies given font to a given views (any successor of a TextView, like EditText, Button and so on)

    public static float getTextSizeFromDimens(Context context, int resId)
    public static float getTextSizeFromDimens(Resources resources, int resId)
These methods are good to avoid double conversion. It returns non converted dimension value disregarding any density manipulations or to pixels conversion usually applied by Android. So if you set resource as 20sp the 20 will be returned. If you has 20sp for mdpi and 30sp for xhdpi and you run it on xhdpi device 30 will be returned.  
Usually, when you call standard `Resources` `getDimension(dimensResId)` method it returns a value adjusted respectively to device density, so you will never get 20 from this method if device is not mdpi. However when you set obtained from `getDimension()` value to a `TextView` you will be surprised because Android will adjust given value once again.  
For example, assume you have a declared dimension:   
    `<dimen name="text_size_20">20sp</dimen>`  
in your `values` folder which is treated by Android as mdpi. So on xhdpi device you will get 30 from getDimension() method which is OK cuz it is auto scaled by Android value regarding to your device density. But when you set this value (30) to a TextView it became 45 due to another scaling made by Android regarding to your device.  
So use these methods to avoid this double scaling feature. 


This class is intended to be extended for your needs like:    

    public class FontHelper extends FontsHelperBase {
    
        public final static String FONT_NAME_MUSEO300 = "museosanscyrl300.otf";
    
        public static void setMuseo300FontToViews(final TextView... views) {
            if (views.length == 0)
                return;
            final Typeface mFont = getFont(views[0].getContext(), FONT_NAME_MUSEO300);
            setFontToViews(mFont, views);
        }
    
        public static void setMuseo300FontToView(final TextView view) {
            if (view == null)
                return;
            final Typeface mFont = getFont(view.getContext(), FONT_NAME_MUSEO300);
            view.setTypeface(mFont);
        }
    ...
    }

Usually it is used in conjunction with custom view classes, like:    

    public class ButtonMuseo300 extends Button {
    
        public ButtonMuseo300(Context context) {
            super(context);
            FontHelper.setMuseo300FontToView(this);
        }
    
        public ButtonMuseo300(Context context, AttributeSet attrs) {
            super(context, attrs);
            FontHelper.setMuseo300FontToView(this);
        }
    
        public ButtonMuseo300(Context context, AttributeSet attrs, int defStyleAttr) {
            super(context, attrs, defStyleAttr);
            FontHelper.setMuseo300FontToView(this);
        }
    
        @SuppressLint("NewApi")
        public ButtonMuseo300(Context context, AttributeSet attrs, int defStyleAttr, int defStyleRes) {
            super(context, attrs, defStyleAttr, defStyleRes);
            FontHelper.setMuseo300FontToView(this);
        }

    }
Now such ButtonMuseo300 could be used in xml layouts.