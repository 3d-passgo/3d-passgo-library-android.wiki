We provide two ways for changing or setting up PassGo:

* ChangePassGoActivity

    An activity which allows a user to set up or change his/her passgo by saving the passgo to SharedPreferences.

* AuthenticateActivity

    An activity which requires a user to authenticate with passgo first, and only if success, then call ChangePassGoActivity.java to allow the user to change his/her passgo

above activities can be called directly:

`	Intent intent = new Intent(context, ChangePassGoActivity.class);
	startActivity(intent);`

<br>

<p align="center">Change PassGo</p>
<p align="center">
<img src="https://github.com/3d-passgo/3d-passgo-library-android/blob/master/images/p_change_1.jpg">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://github.com/3d-passgo/3d-passgo-library-android/blob/master/images/p_change_2.jpg">
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://github.com/3d-passgo/3d-passgo-library-android/blob/master/images/p_change_3.jpg">
</p>
