Custom implementation of android.util.Log. Has all the Log message types like:  
verbose - Log.v()  
debug - Log.d()  
info - Log.i()  
warning - Log.w()  
error - Log.e()  
Does not need to set TAG (it is replaced by class name in which Log executes) you need only to provide a message to display which is also not obligatory. In case if no message has been set Log will output the class and method name of this class and the code line number at which Log is located in source code.
Also contains static method getMethodName() which displays the name of the method from where Log has been called. Assume you have

    public class MyActivity extends Activity{
    
        @Override
        public void onCreate(Bundle savedInstance){
            Log.d(); // assume it is line 14 due to imports
            initUI(); // line 15
        }

        private void initUI(){
            Log.i("called from: " + Log.getMethodName()); // line 19
        }
    }

Log output will be like
> D/MyActivity.java: onCreate():14
> I/MyActivity.java: initUI():19: called from: MyActivity.java.onCreate():15

