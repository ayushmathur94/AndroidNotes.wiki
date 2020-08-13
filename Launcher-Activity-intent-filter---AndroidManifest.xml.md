**Make any activity app launcher activity using below mentioned intent in AndroidManifest.xml -:**

        <activity android:name=".WelcomeSplash">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
          </activity>
 
_______________________________________________________________________________


The app is not installed twice. You are not looking at apps. You are looking at launchable activities, ones with this <intent-filter>:

        <intent-filter>
            <action android:name="android.intent.action.MAIN" />

            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
You have two activities with that <intent-filter>, and so you will have two activities in the home screen launcher. If you do not want both of those activities in the home screen launcher, remove that <intent-filter> from one of them.