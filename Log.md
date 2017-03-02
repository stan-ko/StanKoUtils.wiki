Custom implementation of android.util.Log. Has all the Log message types like:  
Log.v() - verbose  
Log.d() - debug  
Log.i() - info  
Log.w() - warning  
Log.e() - error  

You don't need to set the TAG (it is replaced by class name in which Log executes) also its not obligatory to include any text inside brackets. If you need to display a message by Log then provide such a message. In case if no message has been set Log will output the class and method name of the class and the code line number at which Log is located in source code.
Also it contains static method getMethodName() which displays the name of the method from where Log has been called. Assume you have the following code:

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

Log output will be:
> D/MyActivity.java: onCreate():14
> I/MyActivity.java: initUI():19: called from: MyActivity.java.onCreate():15

The other handy feature of Log is that it will not display verbose, debug and info types of messages in release version (they are only for debug builds). So you don't have to worry about spamming console by your release app like many other apps does. The only types applicable to release app versions are error and warning - they will not be omitted.