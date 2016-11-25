### The view location

PassGoView_Login is a view which should be placed in a login page so a user can enter PassGo to login. We recommend it is placed on the bottom of the screen with a square shape(height=width), for example,

```xml
<net.passgo.passgo3d.PassGoView_Login
    android:id="@+id/PassGoView_Login"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:layout_alignParentBottom="true"
    android:layout_centerHorizontal="true" />
```

### PassGo Info Textview

We also recommend adding a textview (optional), called “PassGo_Info_TextView” for example, above the view, providing guidance information, such as:
* Please enter your PassGo
* PassGo entered is wrong, try again
* Too many failed attempts, delay 30 seconds

```xml
<TextView
    android:id="@+id/PassGo_Info_TextView"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_centerHorizontal="true"
    android:layout_above="@id/PassGoView_Login"
    android:text="@string/ENTER_PASSGO"/>
```

<br>

<p align="center">
<img src="https://github.com/3d-passgo/3d-passgo-library-android/blob/master/images/login_1.jpg">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://github.com/3d-passgo/3d-passgo-library-android/blob/master/images/login_2.jpg">
</p>

<br>

### Interface onPassGoListener to interact with the view

There is an interface in the class of PassGoView_Login called onPassGoListener, through which the login activity containing the view can retrieve following info whenever there is a penup event (namely the touch finger is lift up from the screen) inside the view:
  * password - the encoding of PassGo in the format of a string such as 020301000000020302030201000000
  * mIfWrongPassGo - true if passgo entered does not match the passgo stored in SharedPeferences (this does not necessarily mean it is a wrong passgo, i.e., a passgo might contain multiple strokes and it has not completely entered yet)
  * mIfCorrectPassGo - true if if passgo entered matches the passgo stored in SharedPeferences

Following is an example in a login activity where the activity interacts with the view, and shows related info in the textview.

    mInfoTextview = (TextView) findViewById(R.id.Info_TEXTVIEW);
    mPassGoView_Login = (PassGoView_Login)findViewById(R.id.PassGoView_Login);

    mPassGoView_Login.setOnPassGoListener(new PassGoView_Login.onPassGoListener() {

        @Override
        public void onPassGoDetected(String password, boolean mIfWrongPassGo, boolean mIfCorrectPassGo) {
            

            if (!mIfWrongPassGo) { // if passgo entered is not wrong (it may not be wrong, i.e., a passgo might contain multiple strokes and passgo so far only partially entered)

                if (mIfCorrectPassGo) { //if passgo entered is right
                    PassGoGlobalData.Wrong_PassGo_Count=0;
                    Intent intent = new Intent(mContext, theNextActivity.class);
                    startActivity(intent); // authentication done, login
                    finish();

                }

            } else { // if passgo entered is wrong

                mInfoTextview.setVisibility(View.VISIBLE);

                if (PassGoGlobalData.Wrong_PassGo_Count > mPassGoView_Login.mAllowedTryTime) { // if failed too many times
                
                    mInfoTextview.setText("delay 30 seconds");
                    new CountDownTimer(mPassGoView_Login.mFreezeTime, 1000) {  // freeze 30 seconds

                        @Override
                        public void onTick(long m) {}
                        @Override
                        public void onFinish() { mInfoTextview.setVisibility(View.INVISIBLE); } }.start();


                } else { // if not failed more than allowed times

                    mInfoTextview.setText(R.string.LOGIN_ERROR);

                    new CountDownTimer(mPassGoView_Login.mWrongPassGoLastTime * 3, 100) { // make passgo entered to gray color for half second, and then clear it

                        @Override
                        public void onTick(long m) {}
                        @Override
                        public void onFinish() {mInfoTextview.setVisibility(View.INVISIBLE);}}.start();
                }
            }
        }
    });

### Save passgo to somewhere else
The developer might want to save passgo to somewhere else, either a local db or on the internet. In these cases, the developer can retrieve the passgo encoding (a string) as shown above, and save to any place preferred.

### Freeze upon many failed attempts

In the PassGoView class, we provide two customizable public variables

    public int mAllowedTryTime = 30;
    public int mFreezeTime = 30000;

* mAllowedTryTime (default 30 times) - defines how many times a user is allowed to enter wrong passgo before a freeze occurs
* mFreezeTime (default 30 seconds) - defines how long a freeze will last once mAllowedTryTime is reached

During the freeze time, the view will not respond to any user input. This is a security method to prevent brute force attack. These two variables can be modified by developers.

The calling activity can change the values of these settings.