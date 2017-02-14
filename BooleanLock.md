It is a handy class to synchronize on while multithreading. Its like a mutable boolean with an extra feature.
Usually we create an instance of Object to synchronize threads on but Object is not informative when we need it.
Assume you want to build like a queue making so that another thread/task could start only when the first is completed. In a world of callback interfaces it is easy to do but a bit more code and no thread safety. 

The logic is simple:

**`setRunning()`** sets main boolean value to true and if it is already has been set to true it returns false and true otherwise.

**`setFinished()`** sets main boolean value to false.

**`isRunning()`** returns true if main boolean value is true

**`isFinished()`** returns true if main boolean value is false

So while some task is running or the same task is already running the BooleanLock value must be set to true and false in the end allowing other threads to run.

Suppose you have a kind of update task which user could start using PTR. Usually I declare BooleanLock as a final static instance like:

`final static BooleanLock blUpdateTask = new BooleanLock();`

So then the PTR triggers for the first time you set true to blUpdateTask:

Now, to start my task I do as follows (if inside of some method):

    private void onPTRTriggered(){
    
       synchronized(blUpdateTask){
    
          if (blUpdateTask.setRunning()) {
    
              // the code to run to make update, could be a REST API using Retrofit call
    
              // after code executing finish we must call blUpdateTask.setFinished()
    
          } else {
    
             // failover code, means that the uodate task is in the process already
    
          }
    
       }
    
    }


Now what is the profit of this approach? 
1st: you don't need to block the UI while triggered by PTR update process is executing. 
2nd: user could initiate PTR (click a button, etc) several times in a row and due to this approach you ensure that only 1 API call is executing at a time, otherwise every time user pulls to refresh the api-call starts.