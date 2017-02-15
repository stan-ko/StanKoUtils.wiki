It is a class helping instantiate custom fonts located in assets/fonts directory of a project. It caches instantiated fonts in a HashMap.

    public static Typeface getFont(final Context context, final String fontFileName)
returns Typeface for given font file. If font could not be instantiated for some reason Typeface.NORMAL (a regular) font will be returned.

    public static void setFontToView(final TextView view, final String font)
Instantiates and applies given font to a given view (any successor of a TextView, like EditText, Button and so on)

    public static void setFontToViews(final Typeface mFont, final TextView... views)
Instantiates and applies given font to a given views (any successor of a TextView, like EditText, Button and so on)

    public static float getTextSizeFromDimens(Context context, int resId)
Returns non converted dimension value disregarding any density manipulations (except folder of dimens which is OS managable) or to pixels converting. So if you set resource as 20sp the 20 will be returned. If you has 20sp for mdpi and 30sp for xhdpi and you run it on xhdpi device 30 will be returned.

    public static float getTextSizeFromDimens(Resources resources, int resId)
Returns non converted dimension value disregarding any density manipulations or to pixels converting. So if you set resource as 20sp the 20 will be returned. If you has 20sp for mdpi and 30sp for xhdpi and you run it on xhdpi device 30 will be returned.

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