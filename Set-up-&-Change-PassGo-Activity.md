We provide two ways for changing or setting up PassGo:

* ChangePassGoActivity

    An activity which allows a user to set up or change his/her passgo by saving the passgo to SharedPreferences.

* AuthenticateActivity

    An activity which requires a user to authenticate with passgo first, and only if success, then call ChangePassGoActivity.java to allow the user to change his/her passgo

above activities can be called directly:

`	Intent intent = new Intent(context, ChangePassGoActivity.class);
	startActivity(intent);`

or 

`	Intent intent = new Intent(context, AuthenticateActivity.class);
	startActivity(intent);`

When the first time a user set up his/her passgo, we should call ChangePassGoActivity as there is no stored passgo yet. Once the user set up his/her passgo, we will save it to SharedPreference with a key of PassGoGlobalData.OFFICIAL_PASSGO_PWD.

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
