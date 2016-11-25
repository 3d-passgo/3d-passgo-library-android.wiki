We provide two ways for setting up or changing PassGo:

* ChangePassGoActivity

    An activity which allows a user to set up or change his/her passgo, and save the passgo to SharedPreferences.

* AuthenticateActivity

    An activity which requires a user to authenticate with existing passgo first, and only if success, then call ChangePassGoActivity.java to allow the user to change his/her passgo

above activities can be called directly:

`	Intent intent = new Intent(context, ChangePassGoActivity.class);
	startActivity(intent);`

or 

`	Intent intent = new Intent(context, AuthenticateActivity.class);
	startActivity(intent);`

When the first time a user set up his/her passgo, we should call ChangePassGoActivity as there is no stored passgo yet. Once the user set up his/her passgo, we will save it to SharedPreference with a key of PassGoGlobalData.OFFICIAL_PASSGO_PWD.

### passgo policy
Like password policy, we can require a user to follow certain complexity policy for passgo, for example:
* passgo length (the number of 3d coordinates contained in a passgo)
* passgo stroke number

We provide a class, [net.passgo.passgo3d.PassGo](https://github.com/3d-passgo/3d-passgo-library-android/blob/master/src/net/passgo/passgo3d/PassGo.java), which has methods to get above info:
* length()
* strokeCount()

<br>

<p>
<img src="https://github.com/3d-passgo/3d-passgo-library-android/blob/master/images/p_change_1.jpg">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://github.com/3d-passgo/3d-passgo-library-android/blob/master/images/p_change_2.jpg">
</p>
<br>
<p>
<img src="https://github.com/3d-passgo/3d-passgo-library-android/blob/master/images/p_change_3.jpg">
</p>
