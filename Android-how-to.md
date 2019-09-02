To find an instance of some object (for example, a Button that you have added in design view and set it's id to AddButton) in Java code, first declare the instance of the same type and then cast the result of the method findViewById and pass R.id.AddButton to Button. R refers to resources, and id refers to search for ids:
```java
Button addButton = (Button) findViewById(R.id.addButton);
```

---

To create a click listener for a button:
```java
	Button addButton = (Button) findViewById(R.id.addButton);
	addButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
		//code that processes what happens after a button is vlicked
            }
        });
```
---

Get a String representing the value (text) inside an EditText component:
```java
 EditText firstNumEditText = (EditText) findViewById(R.id.firstNumEditText);
 String firstNumEditTextValue = firstNumEditText.getText().toString();
```

---

### How to start a new Activity and pass extra information
For this task, there are two Activities present: **MainActivity.java** and **SecondActivity.java**. Let _MainActivity.java_ contain a _Button_ with id _secondActivityButton_, upon the click of which, the screen switches to _SecondActivity.java_. Also, let _MainActivity.java_ pass extra information (a String-String pair), since the value of the key-value pair will be used to change the text of the empty _TextView_ component of _SecondActivity.java_

This is the code for the _Button_ in _MainActivity.java_:
```java
Button secondActivityButton = (Button) findViewById(R.id.secondActivityButton);
secondActivityButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) 
    {
        Intent startIntent = new Intent(getApplicationContext(), SecondActivity.class);
        startIntent.putExtra("com.multiverse.TESTKEY", "HELLO WORLD");
        startActivity(startIntent);
    }
});
```
This is an example of an **explicit intent**, due to the fact that the fully-qualified component class name is specified (that is, _SecondActivity.class_ as second parameter to the constructor for _Intent_). Such _Intent_ s are common for starting other activities in your application (for example, as a reaction to a user action), because you always know the class name of the _Activity_ you want to start. Explicit intents start the specified _Activity_ as soon as they are passed to `startActivity()`. Also note that the first argument passed to the above _Intent_ constructor is the application context, which is queried by the method `getApplicationContext()`

`startIntent.putExtra(...)` defines extra information that the _Intent_ instance carries. In this example, a String-String key-value pair is provided, where the value will be used by _SecondActivity_ to change the text of the _TextView_ instance that it holds. It is suggested that the key should follow the following pattern: `domainNameInReverse.keyName`, for example: `com.multiverse.multiverse.TESTKEY`.

Then, inside the `onCreate()` method of the activity that received the intent (in this case, _SecondActivity.java_), the intent extra information can be queried the following way (note that this example also demonstrates how to change the test _TextView_ of _SecondActivity.java_):
```java
protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_second);

        if(getIntent().hasExtra("org.multiverse.multiverse.TESTKEY")) {
            TextView testTextView = findViewById(R.id.testTextView);
            String text = getIntent().getExtras().getString("org.multiverse.multiverse.TESTKEY");
            testTextView.setText(text);
        }
    }
```
First, the passed _Intent_ is queried by `getIntent()` and then it is checked whether the specified key `(org.multiverse.multiverse.TESTKEY)` is associated with any values (if yes, it returns true). Then, `getIntent().getExtras()` returns a map of extended data from the intent (more specifically, a **Bundle** instance), and `getString("org.multiverse.multiverse.TESTKEY")` queries for a String instance at the specified key.

## Open Google with an ACTION_VIEW intent
To open google, you have to use a different _Intent_, which doesn't require the application context. The action of such intent is **ACTION_VIEW**, the role of which is to display data to the user. For example, when used on a contacts entry (when contacts list is specified as data to an intent), it will view the entry. If used with an Uri, it will bring up a window filled with the information supplied by the Uri.

First, you have to define the Uri connected to google and then use that Uri as data to the **ACTION_VIEW** intent. 

Then, prior to starting the activity with the created intent, you have to check whether the device can actually perform that activity. This is done with the `resolveActivity(PackageManager pm)` method, which returns the Activity component that should be used to handle this intent. The appropriate component is determined based on the information in the intent. If there are no activities that satisfy that information, a null string is returned. If multiple activites are found to satisfy the intent, the one with highest priority will be used. 

**PackageManager** is a class used for retrieving various kinds of information related to the application packages that are currently installed on the device. You can find this class through `Context.getPackagemanager()`.

```java
        Button openGoogleButton = (Button) findViewById(R.id.openGoogleButton);
        openGoogleButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String google = "https://www.google.com";
                Uri googleAddress = Uri.parse(google);

                Intent openGoogle = new Intent(Intent.ACTION_VIEW, googleAddress);
                if(openGoogle.resolveActivity(getPackageManager()) != null) {
                    startActivity(openGoogle);
                }
            }
        });
```

## Remove the action bar from an activity during runtime
```java
public class LoginActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        requestWindowFeature(Window.FEATURE_NO_TITLE);
        getWindow().setFlags(WindowManager.LayoutParams.FLAG_FULLSCREEN, WindowManager.LayoutParams.FLAG_FULLSCREEN);
        setContentView(R.layout.activity_login);
    }
}

```
Each activity has an associated window (on which the whole UI draws). This window has default way of being drawn (whether toolbar, actionbar, icons are drawn or not).

However, you can use `requestWindowFeature` to ask the system to include or exclude some of windows features (toolbar, actionbar and so on).

Here you can find the full list of supported features: http://developer.android.com/reference/android/view/Window.html

As example, you can use **FEATURE_NO_TITLE** to make a window full screen or **FEATURE_RIGHT_ICON** to let system know that icon should be drawn on the right side.

What are **window flags**? Simply think of flags as features that you're applying to the object (in this case to the object _Window_), and they are represented as integers. You can apply the flags using the final variables in _Window_ and _WindowManager.LayoutParams_.

`setFlags` replaces current flags. `addFlags` appends more flags and does not replace the current ones.


**Note that above process doesn't work on android api 8 and above.**
If you want the above process to work above api 8, you have to get an action bar variable and hide it, before setting the content view of the activity:

To get an action bar and hide it, use the following code:
```java
ActionBar actionBar = getSupportActionBar();
actionBar.hide();
```

The whole code now looks like:
```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        ActionBar actionBar = getSupportActionBar();
        actionBar.hide();
        getWindow().setFlags(WindowManager.LayoutParams.FLAG_FULLSCREEN, WindowManager.LayoutParams.FLAG_FULLSCREEN);
        setContentView(R.layout.activity_player_selection);
    }
```

### Remove activity action bar and change status bar color using a custom style
You can create custom styles in the **res/values/styles.xml** folder. First, **create a style** definition with your custom name: `<style name="registerActivity" parent="AppTheme"></style>`. Make sure to **parent your style** to an already existing theme! Then, in between, modify the activity elements to your liking. To remove the action bar and change the status bar color, refer to the following code:

```xml
<style name="AppTheme.NoActionBar" parent="AppTheme">
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
        <item name="android:windowDrawsSystemBarBackgrounds">true</item>
        <item name="android:statusBarColor">@color/login_background_gradient_top</item>
    </style>
```

Then, add this style to your activity as a theme inside the layout editor, and also make sure to define this style as a theme inside the manifest file (**AndroidManifest.xml**):

```xml
<activity android:name=".RegisterActivity"
            android:theme="@style/AppTheme.NoActionBar"></activity>
```




## How to add fonts to your project as resources
* right click the **res** file
* go **New->Android Resource Directory**
* specify file name as font (note: case sensititive make it font and not Font or fOnt, since it won't work) and type of directory to **font**
* add fonts to the **font** folder

## How to set background of an activity to a gradiented colour
* create a rectangle shape definition with gradient element inside the drawable file; navigate to **drawable** file, right click it and select **New-->Drawable resource file**. Then paste this xml code inside it (note: make sure that the colors used are defined inside **res/values/colors**). The name of this file is _login_background_gradiented.xml_.

```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android" android:shape="rectangle">
    <gradient
        android:endColor="@color/login_background_gradient_top"
        android:startColor="@color/login_background_gradient_bottom"
        android:angle="90"
        />
</shape>
```

* then, use the above xml file as the background of the activity. Do so by pointing android:background of that activity to the above xml file: `android:background="@drawable/login_background_gradiented"`

```xml
<android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/login_activity"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@drawable/login_background_gradiented"
    tools:context=".LoginActivity">

    <TextView 
        ... <!-- layout code for this activity continues here -->
```


## How to create a gradiented textbox with rounded corners
The Android Studio Layout Editor provides the users only with textboxes in their most basic form (ie, just a line). There are times, however, when this crude design is not enough for modern-day user interface design. Here is the process how to transform a regular line-based textbox into a better-looking textbox with rounded corners and with linear gradient applied.
* First navigate to the **drawable** folder, right click it and then select **New-->Drawable Resource File**. This is where you are going to define a style for the textbox (do note that this style can be applied for other components as well). Give it a custom name (I've named it button_rounded_gradiented)

* Make sure to change your newly created according to this code:
```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android" android:shape="rectangle">
    <gradient
        android:angle="90"
        android:centerColor="#555994"
        android:startColor="#555994"
        android:endColor="#b5b6d2"
        android:type="linear"
        />

    <corners
        android:radius="15dp"
        />
</shape>
```

* Then, go to your layout where you have the textbox that you wish to change. Switch from design view to text view, so you see the text code representing the layout. Find the component that corresponds to your textbox (most likely, that component will be of type EditText) and set the previously created drawable resource file as it's background by referring to it's location inside the drawable folder: `android:background="@drawable/button_rounded_gradiented"`. My EditText component now looks like this:

```xml
    <EditText
        android:id="@+id/editText"
        android:layout_width="291dp"
        android:layout_height="51dp"
        android:layout_marginBottom="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:background="@drawable/button_rounded_gradiented"
        android:ems="10"
        android:hint="@string/login_email_example"
        android:inputType="textEmailAddress"
        android:textAlignment="center"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.504"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />
```

## How to change the colour of the status bar
The status bar is the line at the top which contains various notification icons, shows current time, displays amount of battery left, displays the wi-fi icon etc. It is often smart to change this colour so it matches your UI. The colour of the status bar can be changed by modifying item with name **colorPrimaryDark** inside the style (in res/values/styles.xml) that is used by your Activity. The activity whose status bar I want to change is named _LoginActivity _and uses the style that I is named _AppTheme.NoActionBar_. Then, to change the status bar of this style, just add another item with name **colorPrimaryDark** and specify another colour to be used: `<item name="colorPrimaryDark">@color/login_background_gradient_top</item>`

```xml
<style name="AppTheme.NoActionBar">
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
        <item name="colorPrimaryDark">@color/login_background_gradient_top</item>
    </style>
```
Do note that I am referring to a colour that I have already defined in **res/values/colors.xml**

## How to make a button change it's background colour when being pressed
It's useful to change a background colour of a button if it's pressed, so as to improve the flow of the UI for the users. First, right click on the **drawable** folder and create a new **Drawable resource file**. This file is going to hold xml-based definition for the style of your button. To accomplish the task, you're going to have to create a **selector** node, which is going to select between two child **item** nodes based on whether the button is pressed or not pressed. Whether the button is pressed or not is checked as an attribuute for the **item** node using **android:state_pressed="true | false"**. This is the final result:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_pressed="false">
        <shape android:shape="rectangle">
            <stroke android:width="2dp" android:color="@color/blue_aqua" />
            <corners android:radius="30dp" />
            <solid android:color="#00000000" />
        </shape>
    </item>

    <item android:state_pressed="true">
        <shape android:shape="rectangle">
            <stroke android:width="2dp" android:color="@color/white" />
            <corners android:radius="30dp" />
            <solid android:color="#00000000" />
        </shape>
    </item>
</selector>
```
Then, to make a button use the above style definiton, go to the style of the activity that contains the desired button and set the above xml drawable resource file as the background for that button: `android:background="@drawable/buttonResourceFile`.

## How to import scalable vector graphics (SVG) files into your project
* right click on **drawable** file, select **New-->Vector Asset**
* change **Asset Type** to **Local file (SVG, PSD)**
* change the name of the file to your liking
* change the **Path** to the desired SVG file by browsing through your computer
* override size to set it to sth like 128x128
* click **Next** and then **Finish**.

The above process is going to create an xml representation of your SVG file inside the drawable folder.

## How to disable screen rotation for a certain activity
* go to **AndroidManifest.xml**; ie the manifest file of your app
* find the node that corresponds with the desired activity
* add `android:screenOrientation="portrait"` as an attribute to this activity

Example xml:
```xml
        <activity
            android:name=".LoginActivity"
            android:label="@string/app_name"
            android:theme="@style/AppTheme.NoActionBar"
            android:screenOrientation="portrait">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
```
This activity should now be in fixed portrait mode and unable to rotate into landscape orientation!

## Animations
Basically, there are two different types of animations in android:
* **AnimatedVectorDrawable animations**: These animations are performed on AnimatedVectorDrawable instances. The layout and views in the layout all remain unchanged. You can imagine AnimatedVectorDrawables as shapes (for example, a logo). If the animation for this logo shape (note that this logo shape is defined as an AnimatedVectorDrawable instance) is called, the logo performs that animation inside it's current view inside the layout
* **Layout animations**: These animations change the position of the layout and the views inside them. They do not, however, change what is contained inside those views.

**Layout animations are therefore used to animate layout and view changes (and not what is inside those views), whereas AnimatedVectorDrawableAnimations are used to animate what is inside those views (and not the position of the views in the layout).**

### AnimatedVectorDrawable animations
The workflow for implementing such animations is as follows:
* Create the shape (in Adobe Illustrator, etc) and then use this shape to create an animation (in Adobe After Effects, etc) and export this animation in `xml` format, which is suitable for creating _AnimatedVectorDrawables_ (example, in Adobe AE, install plugin bodymovin and before rendering the animation go to settings and tick AVD, which exports the animation in the `xml` format that is suitable for creating _AnimatedVectorDrawable_s).
* Move the `xml` file (that contains animation data) inside the **drawable** folder of your android project. Just a tip: prefix it with `anim_` (ex `anim_logo`), so you have all your animations nicely ordered
* Add the `xml` file (that contains the animation data) to an _ImageView_ of a desired _Activity_
* Inside the code, query a _Drawable_ from the _ImageView_ that contains the `xml` file: `Drawable d = map_icon_view.getDrawable();`
* Check whether the _Drawable_ is an instance of _AnimatedVectorDrawableCompat_ or _AnimatedVectorDrawable_. Then, perform a cast from _Drawable_ to either _AnimatedVectorDrawableCompat_ or _AnimatedVectorDrawable_ and start the animation using **start()**:

```java
    Drawable d = map_icon_view.getDrawable();
    if(d instanceof AnimatedVectorDrawableCompat) {
            AnimatedVectorDrawableCompat avdCompatLogo = (AnimatedVectorDrawableCompat) d;
            avdCompatLogo.start();
        } else if(d instanceof AnimatedVectorDrawable) {
            avdLogo = (AnimatedVectorDrawable) d;
            avdLogo.start();
    }
```

**A problem**: Imagine the following scenario... The user is in activity called Main. Main contains an ImageView with an xml file (that defines a shape) out of which an AnimatedVectorDrawable is created in code. When the user clicks on that ImageView, the AnimatedVectorDrawable performs an animation on that xml file (therefore, animating the shape that is defined by it). After the animation has finished, a new Actvity is started called Map. Then, if the user decides he/she wants to return to the previous activity (Main) using the return button on his/her phone, the xml file (the shape) is still going to have the animation applied. How to reverse this animation after the user returns to the Main activity?

Above android sdk 23, the solution to the above problem is to keep the reference to the _AnimatedVectorDrawable_ instance as a global/class variable. Then, inside the `public void onStop()` method, which is called on the first _Activity_ each time some other (second) _Activity_ is executed, call restart() (see: [Activity lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle)) method on that AnimatedVectorDrawable instance to remove the effects of the applied animation. Also make sure that build version number is greater than 23, since the reset() method is not present below version 23 using `if(Build.VERSION.SDK_INT >= 23)`:

```java
    @Override
    public void onStop() {
        super.onStop();

        if(Build.VERSION.SDK_INT >= 23) {
            avdLogo.reset();
        }
    }
```
Note: _avdLogo_ refers to the global/class variable that holds a reference to the _AnimatedVectorDrawable_ defined by the `xml` file inside the _map_icon_view_ _ImageView_.

### Layout animations
These animations are created using _Animation_ objects. There are several different type of subclassess, such as _AlphaAnimation_ (for changing transparency), _AnimationSet_ (for merging two or more animations that play simulatneously), _RotateAnimation_ (for rotating), _ScaleAnimation_ (for scaling) and _TranslateAnimation_ (for translating).

The workflow for creating such animations is as follows:
* create an Animation instance using the constructor for either subclass of Animation; for example `Animation viewTranslate = new TranslateAnimation(map_icon_view.getLeft(), map_view.getRight()-map_icon_view.getRight()-20;, 0, 0);` to create a TranslateAnimation
* specify additional animation information, such as **Interpolator** (`viewTranslate.setInterpolator(new AccelerateInterpolator(1.0f));`), duration (`viewTranslate.setDuration(300);`), **fillAfter**(`viewTranslate.setFillAfter(true);`), [and more](https://developer.android.com/reference/android/view/animation/Animation). Note that setting fillAfter to true, the transformation that this animation has applied (therefore, moved sth such as a View to a new position), will be the new position of the container (such as a View) that this animation was applied on.
* animate a View based on this animation using **startAnimation()** method: `map_icon_view.startAnimation(viewTranslate);`

Now, again, if the user returns to this activity from another activity, the view is going to remain in the location after the animation (supposed that fillAfter was set to true to prevent the view from "jumping back" to the original location before a new activity is opened). How to fix this?

The solution in the case of the _TranslateAnimation_ is to calculate a reverse _TranslateAnimation_, which does exactly the opposite to what the first _TranslateAnimation_ does. This is achieved by swapping the X and Y coordinates of both _TranslateAnimations_. If this is the original_ TranslateAnimation_: `Animation original = new TranslateAnimation(X1, X2, Y1, Y2)`, then, it's reverse is `Animation original_reverse = new TranslateAnimation(X2, X1, Y2, Y1)`. Kepp this reverse animation as a global/class variable and call it in the onStop() method on the ImageView that had been animated by the original animation.




## How to start a new Activity exactly when an animation ends
The above can be done with an animation listener. Propose we have an _Animation_ instance called _viewTranslate_. To find out either when this animation starts, ends or is repeated, you must add an _AnimationListener_ to it the following way:
```java
        viewTranslate.setAnimationListener(new Animation.AnimationListener() {
            @Override
            public void onAnimationStart(Animation animation) {
                //this code is called when the animation starts
            }

            @Override
            public void onAnimationEnd(Animation animation) {
                //this code is called when the animation ends
                //if you wanted to start a new activity exactly when the animation is finished, add code for it HERE

            }

            @Override
            public void onAnimationRepeat(Animation animation) {
                //this code is called when the animation is repeated
            }
        });
```

## How to execute code exactly when AnimatedVectorDrawable's animation ends
AnimatedVectorDrawables are different to Animation instances. They can't be added an AnimationListener. To acquire the same functionality, you have to register an animation callback:

```java
Drawable d = map_icon.getDrawable();

if(d instanceof AnimatedVectorDrawableCompat) {
            AnimatedVectorDrawableCompat avd = (AnimatedVectorDrawableCompat) d;
            avd.start();

            avd.registerAnimationCallback(new Animatable2Compat.AnimationCallback() {
                @Override
                public void onAnimationEnd(Drawable drawable) {
                    super.onAnimationEnd(drawable);

                    //this code is executed when the animation ends
                }
            });
        } else if(d instanceof AnimatedVectorDrawable) {
            AnimatedVectorDrawable avd = (AnimatedVectorDrawable) d;
            avd.start();

            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
                avd.registerAnimationCallback(new Animatable2.AnimationCallback() {
                    @Override
                    public void onAnimationEnd(Drawable drawable) {
                        super.onAnimationEnd(drawable);

                        //this code is executed when the animation ends
                    }
                });
            }
        }

```

### How to add a line below a text view of a custom colour?
* add the following style (here named _sectionHeader_) into **values/styles** and add to the text view (go inside xml definition of the layout, find your textview and add this line: `style="@style/sectionHeader`):

```xml
<style name="sectionHeader"   parent="android:Widget.Holo.Light.TextView">
     <item name="android:drawableBottom">@drawable/section_header</item>
     <item name="android:drawablePadding">4dp</item>
     <item name="android:layout_marginTop">8dp</item>
     <item name="android:paddingLeft">4dp</item>
     <item name="android:textAllCaps">true</item>
     <item name="android:textColor">@color/emphasis</item>
     <item name="android:textSize">14sp</item>
   </style>
```

* make one drawable named as _section_header.xml_ inside the **drawable** file:
```xml
<?xml version="1.0" encoding="utf-8"?>
 <shape
   xmlns:android="http://schemas.android.com/apk/res/android"
   android:shape="rectangle">
 <size android:width="1000dp" android:height="0.5dp" />
 <solid
    android:color="@color/blue_grey"/>
 </shape>
```

For android API version above 21, use the **android:backgroundTint** property.

### How to create a drop-down menu
Android page [here](https://developer.android.com/guide/topics/ui/controls/spinner).

* add a **Spinner** object to your activity inside the layout editor (found in the Palette under Containers/Spinner). The objects and the way how these objects are displayed by that spinner will have to be defined during runtime.

* create a string array of values that the spinner is going to display inside **values/strings.xml**:
```xml
<string-array name="genders">
        <item>Male</item>
        <item>Female</item>
</string-array>
```

* supply the spinner with the above array using an instance of _ArrayAdapter_. The `createFromResource()` method allows you to create an array adapter from a string array. The **simple_spinner_item** layout is provided by the platform and is the default layout you should use unless you'd like to define your own layout for the spinner's appearance. You should then call `setDropDownViewResource(int)` to specify the layout the adapter should use to display the list of spinner choices (**simple_spinner_dropdown_item** is another standard layout defined by the platform). Call `setAdapter()` to apply the adapter to your spinner.
```java
        Spinner gender_select = (Spinner) findViewById(R.id.playerselection_gender);
        ArrayAdapter<CharSequence> adapter = ArrayAdapter.createFromResource(this, R.array.genders, android.R.layout.simple_spinner_item);
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        gender_select.setAdapter(adapter);
```

To make a spinner respond to user interaction, set an _OnItemSelectedListener_. **Using setOnItemClickListener is going to result in errors!**

```java
        gender_select.setOnItemSelectedListener(new AdapterView.OnItemSelectedListener() {
            @Override
            public void onItemSelected(AdapterView<?> parent, View view, int position, long id) {
                Object selected_item = parent.getItemAtPosition(position);
                Log.wtf("gender", selected_item.toString());

            }

            @Override
            public void onNothingSelected(AdapterView<?> parent) {

            }
        });
```

### How to pass your own objects between Activites stored inside ArrayLists?
In Android objects cannot just be passed between activites. They must either implement Serializable or Parcelable interface to be passed between activites. According to [this](https://stackoverflow.com/questions/3323074/android-difference-between-parcelable-and-serializable), using the Parcelable interface is much faster and results in better performance, since the android code has been heavily optimized for this purpose.

I have a _PlayerDraft_ class. I want to pass multiple instances of this class inside an _ArrayList_ from _PlayerSelection_ activity to the _Game_ activity. To achieve this, first make _PlayerDraft_ instances implement the _Parcelable_ interface, and then just populate your _ArrayList_ with _PlayerDraft_ instances. Put this _ArrayList_ as extra information to the intent which is going to start the _Game_ activity using `putParcelableArrayListExtra(String name, ArrayList<? extends Parcelable> value);` method. Then, inside the Game activity get this information by using `getIntent()` and `getParcelableArrayListExtra(String name)` methods.

This is _PlayerDraft_ class, which implements the _Parcelable_ interface.
```java
package org.tord;

import android.os.Parcel;
import android.os.Parcelable;

/**
 * This class represents a draft of a player inside PlayerSelection activity. It holds all of the view ids that are necessary to display it inside
 * player_display_view, along with the player's gender and name.
 */
public class PlayerDraft implements Parcelable{
    String name;
    String gender;

    int icon_view_id;
    int name_view_id;
    int delete_button_id;

    public PlayerDraft(String name, String gender, int icon_view_id, int name_view_id, int delete_button_id) {
        this.name = name;
        this.gender = gender;

        this.icon_view_id = icon_view_id;
        this.name_view_id = name_view_id;
        this.delete_button_id = delete_button_id;
    }

    public PlayerDraft(Parcel source) {
        name = source.readString();
        gender = source.readString();

        icon_view_id = source.readInt();
        name_view_id = source.readInt();
        delete_button_id = source.readInt();
    }

    public String getName() {
        return name;
    }

    public String getGender() {
        return gender;
    }

    public int getIcon_view_id() {
        return icon_view_id;
    }

    public int getName_view_id() {
        return name_view_id;
    }

    public int getDelete_button_id() {
        return delete_button_id;
    }

    @Override
    public int describeContents() {
        return 0;
    }

    @Override
    public void writeToParcel(Parcel dest, int flags) {
        dest.writeString(name);
        dest.writeString(gender);
        dest.writeInt(icon_view_id);
        dest.writeInt(name_view_id);
        dest.writeInt(delete_button_id);
    }

    public static final Creator<PlayerDraft> CREATOR = new Creator<PlayerDraft>() {
        @Override
        public PlayerDraft createFromParcel(Parcel source) {
            return new PlayerDraft(source);
        }

        @Override
        public PlayerDraft[] newArray(int size) {
            return new PlayerDraft[size];
        }
    };
}
```

This is how intent is created inside _PlayerSelection_ activity:
```java
ArrayList<PlayerDrafts> playerDrafts = new ArrayList<>();
/*
 * populate playerDrafts arraylist
*/
Intent intent = new Intent(getBaseContext(), GameActivity.class);
intent.putParcelableArrayListExtra("players", playerDrafts);
startActivity(intent);

```

This is how **playerDrafts** array list is queried from _GameActivity_:
```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_game);

        Intent intent = getIntent();
        ArrayList<PlayerDraft> players = intent.getParcelableArrayListExtra("players");
    }
```

### Create Java library and use it inside the main app module code
Sometimes it can be useful to distance library-based code from the code of your application which heavily relies on the activities. Here we will do just that - create a separate java library inside the android project and implement it inside the app module, so that the classes from the library can be used.

* go **File->New->New Module**. Select **Java Library** and click next
* give it a name and the name for the first class that is to be created
* the java library is now created. You can freely add new packages and classes to it. Now the only thing left to do it is to declare it in the app module
* check **settings.gradle** and make sure it is included there. All of the modules included in your application are defined there. I've named my java library _TorDgame_ and here I can see it defined in **settings.gradle**: `include ':app', ':TorDgame'`
* in **build.gradle(Module:app)** (ie. the build.gradle file for the app module), add it under the dependencies, using `implementation project(":TorDgame")`. My **build.gradle(Module:app)** file now looks like:

```xml
apply plugin: 'com.android.application'

android {
    compileSdkVersion 28
    defaultConfig {
        applicationId "org.tord"
        minSdkVersion 23
        targetSdkVersion 28
        versionCode 1
        versionName "1.0"
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

dependencies {
    implementation project(":TorDgame")
    implementation fileTree(dir: 'libs', include: ['*.jar'])
    implementation 'com.android.support:appcompat-v7:28.0.0'
    implementation 'com.android.support.constraint:constraint-layout:1.1.3'
    testImplementation 'junit:junit:4.12'
    androidTestImplementation 'com.android.support.test:runner:1.0.2'
    androidTestImplementation 'com.android.support.test.espresso:espresso-core:3.0.2'
    implementation 'com.android.support:design:28.0.0'
}
```

### How to use a .txt file in your android project
First, you have to save the file somewhere. Right click on **res-->New-->Directory**. Give this directory the name **raw**. Here is where you are going to save all of your .txt files which are going to be used inside your project.

To read the text file, android studio offers you methods (`getResources()` and `openRawResource()`) that allow you to get an **InputStream** instance out of the id of the .txt file inside raw file of res.

CONTINUE HERE!


### How to scale an image inside an ImageButton
API and xml attributes for ImageButton: https://developer.android.com/reference/android/R.styleable#ImageView

The answer is, that you have to adjust the **scale type**. In the xml definition of your activity, add `android:scaleType=""` element inside the _ImageButton_ node. For example, add `android:scaleType="fitEnd"`, which scales the source image of the button and puts it at the right edge of the button. Now, the image might be "glued" to the edge of the button. To adjust that, add `android:padding` (or `android:paddingRight`, `android:paddingLeft`, `android:paddingTop` or `android:paddingBottom`) elements to the button. For example `android:padding="4dp"`.


### Create a button with text and image
This method does not use `android:drawableLeft` etc to set a drawable to a regular button. The reason is that this process does not allow you to properly scale the specified drawable to fit inside the button. Our button is rather going to be a **modified linear layout with an ImageView and a TextView element**.

This is the xml code definition for this button:
```xml
 <LinearLayout
        android:id="@+id/login_google_button"
        android:layout_width="wrap_content"
        android:layout_height="46dp"
        android:layout_marginBottom="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:background="@drawable/login_loginbutton_style"
        android:clickable="true"
        android:orientation="horizontal"
        android:padding="4dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.859"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.882">

        <TextView
            android:layout_width="fill_parent"
            android:layout_height="fill_parent"
            android:fontFamily="@font/moon_bold"
            android:gravity="center"
            android:padding="4dp"
            android:text="@string/login_googlebuttonlogin_text"
            android:textColor="@color/white"
            android:textSize="24sp" />

        <ImageView
            android:layout_width="36dp"
            android:layout_height="36dp"
            android:padding="4dp"
            android:scaleType="fitXY"
            android:src="@drawable/ic_google_icon" />
```
After examining the code you'll notice that it is just a regular linear layout. To make it behave similarly to a button, add `android:clickable="true"` attribute. The background of this linear layout (`android:background="@drawable/login_loginbutton_style"`) is set to the default style of the buttons for the login screen. The TextView element is using the moon_bold font (`android:fontFamily="@font/moon_bold"`) and is positioned to the centre of the view (`android:gravity="center"`). Text size is 24sp, colour is white. The src of the ImageView specified measures 128x128 in it's raw size, but is fit inside the ImageView (36x36) by using `android:scaleType="fitXY"`, which scales the 128x128 src drawable to the 36x36 size of the ImageView. Both elements have a padding of 4dp, so they don't glue together in the middle of the linear layout.


### Create an underlined spinner using a custom style and a custom drawable
* (1): **Create the style definition for your custom spinner** (in res/values/styles.xml). Specify the **text color** (colour of the text of the spinner), **background tint** (the colour of the background of the spinner) and the spinner's **background** (a drawable) properties.

Code for mine definition for the style of the spinner (style is named **spinnerUnderlined**):
```xml
 <style name="spinnerUnderlined" parent="Widget.AppCompat.Spinner.Underlined">
        <item name="android:textColor">@color/white</item>
        <item name="android:backgroundTint">@color/register_lines</item>
        <item name="android:background">@drawable/spinner_underlined</item>
</style>
```
* (2) **Create the drawable which will be used as the spinner's background** (mine is named spinner_underlined.xml and is located in **res/drawable** folder). The background for our spinner is going to consist of two elements: the downward pointing arrow and of a horizontal line. Therefore, we are going to use a **layer-list drawable**. Drawables in a layer-list are specified as **item** elements and are drawn sequentially in order: the item at the bottom of the layer-list is going to be drawn at the top. First item is going to be a **line shape** (declare a shape element under item of type `line`). Then, under the shape element, also define it's **color** and **stroke** (and specify **width** inside the stroke element):

```xml
<item android:bottom="1dp" android:top="20dp">
        <shape android:shape="line">
            <solid android:color="@color/register_lines"/>
            <stroke android:width="1dp"/>
        </shape>
</item>
```

The second item is going to be a **vector drawable, defined as the background of an item**. This vector drawable represents the downward-pointing arrow and has been created in AdobeAI and then imported as a vector asset to the drawable folder (mine is named `ic_spinner_arrow.xml`). To add this vector drawable to the background of the item, simply define an item element and refer it's **background** property to the correct drawable. Also, define the **gravity** (right to make it be aligned near the right edge of the container to which this drawable is going to be added) and the **top** (android:top) and **right** (`android:right`) offset. I have determined these offsets mainly with experimenting. I knew that the height of the spinner inside my activity is 24, so I've set the top offset to 10dp to make it align perfectly with the height. As for the width, I've also experimented to see which aligns it the nicest at the end of the spinner, and came to the conclusion that -12dp does the trick:

```xml
<item
        android:drawable="@drawable/ic_spinner_arrow"
        android:gravity="right"
        android:top="10dp"
        android:right="-12dp" />
```

Now, this is the whole code for the **spinner_underlined.xml** drawable:
```xml
<?xml version="1.0" encoding="utf-8"?>
<layer-list xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:bottom="1dp" android:top="20dp">
        <shape android:shape="line">
            <solid android:color="@color/register_lines"/>
            <stroke android:width="1dp"/>
        </shape>
    </item>

    <item
        android:drawable="@drawable/ic_spinner_arrow"
        android:gravity="right"
        android:top="10dp"
        android:right="-12dp" />

</layer-list>
```

Then, inside the xml code for the layout of the activity which contains your spinner, refer it's style attribute to your newly created style: `style="@style/spinnerUnderlined"`.

Here's the whole xml definition for my spinner:
```xml
 <Spinner
        android:id="@+id/register_month"
        style="@style/spinnerUnderlined"
        android:layout_width="121dp"
        android:layout_height="24dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="8dp"
        android:layout_marginBottom="8dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.067"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/register_birthday_text"
        app:layout_constraintVertical_bias="0.036" />
```

### Allow only one radio button within many to be selected at a given time
When you create multiple radio buttons, you can often select all of them and then at the same time deselect none of them. To fix this issue (allow only one radio button to be selected at a given time), group all of the desired radio buttons in a **RadioGroup** within the xml definition. Like so:
```xml
<RadioGroup
        android:id="@+id/register_rbgroup_sex"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.07"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/register_sex_text"
        app:layout_constraintVertical_bias="0.0" >

        <RadioButton
            android:id="@+id/register_male"
            android:layout_width="90dp"
            android:layout_height="24dp"
            android:layout_marginBottom="8dp"
            android:layout_marginEnd="8dp"
            android:layout_marginStart="8dp"
            android:layout_marginTop="8dp"
            android:buttonTint="@color/register_radio_button_border"
            android:fontFamily="@font/moon_bold"
            android:text="@string/male"
            android:textColor="@color/register_text"
            />

        <RadioButton
            android:id="@+id/register_female"
            android:layout_width="90dp"
            android:layout_height="24dp"
            android:layout_marginBottom="8dp"
            android:layout_marginEnd="8dp"
            android:layout_marginStart="8dp"
            android:layout_marginTop="8dp"
            android:buttonTint="@color/register_radio_button_border"
            android:text="@string/female"
            android:textColor="@color/register_text"
            />

    </RadioGroup>
```

### How to make a RadioButton change colour when checked
You can achieve this by defining a ColorStateList object, which defines a mapping between the states of the button and it's colors, and then assigning this object to the desired radiobutton. Note that the _Color_ class used is from android, rather from Java!

```java
RadioButton male = findViewById(R.id.register_male);
RadioButton female = findViewById(R.id.register_female);

ColorStateList colorStateList = new ColorStateList(
                new int[][]{
                        new int[]{-android.R.attr.state_checked},
                        new int[]{android.R.attr.state_checked}
                },
                new int[]{

                        Color.rgb(52, 73, 94)
                        , Color.rgb (59,214,235),
                }
);

male.setButtonTintList(colorStateList);
female.setButtonTintList(colorStateList);
```

### How to create a custom dropdown menu (spinner) with a title displayed as default
The information to a regular android spinner is most commonly supplied from a **string-array** in **strings.xml**. Strings from such array are set to an ArrayAdapter, along with some layout files, which specify the look of the dropdown items and the dropdown list. The problem is that there is no uniform way to set the "title" of the dropdown menu. Say you want to have a dropdown menu which by default displays "Year" and then, after the user clicks on it, displays all of the possible options WITHOUT the "Year option". By default, spinners in android just set the text of the spinner to the value that is at index 0 of the supplied ArrayAdapter. Also, setting the prompt of the spinner using `setPrompt(CharSequence)` doesn't work (works only for dialog spinners, not dropdown spinners).

The solution is to create a **custom spinner**, that is a child of the **Spinner **class. It is modified so that it doesn't automatically select the first entry in the list. Therefore, it shows the prompt if nothing is selected. The only limitiation is that it doesn't display the prompt if the entry list is empty. Here's the source code for my custom spinner, named **SpinnerWithTitle**:

```java
package org.multiverse.multiversetools.alternative;

import android.content.Context;
import android.support.v7.widget.AppCompatSpinner;
import android.util.AttributeSet;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.AdapterView;
import android.widget.ArrayAdapter;
import android.widget.SpinnerAdapter;
import android.widget.TextView;

import org.multiverse.multiversetools.R;
import org.multiverse.utilities.ArrayUtilities;

import java.lang.reflect.InvocationHandler;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;
import java.util.ArrayList;
import java.util.List;

import stringUtilities.StringUtilities;

/**
 * A spinner with a title which is displayed as a default value inside the spinner. This title is displayed by modifying
 * the spinner so that it doesn't automatically select the first entry in the list. Therefore, it shows the prompt if nothing is
 * selected. Limitations: it doesn't display the prompt if the entry list is empty
 *
 * source: https://stackoverflow.com/questions/867518/how-to-make-an-android-spinner-with-initial-text-select-one
 */
public class SpinnerWithTitle extends AppCompatSpinner {
    private String title;
    private ArrayList<String> values;
    private int spinnerItemLayoutId;

    //this constructor has to be present, so the class can be inflated!
    public SpinnerWithTitle(Context context, AttributeSet attrs) {
        super(context, attrs);

        values = StringUtilities.stringToArrayList(context.getResources().getStringArray(R.array.years));
        System.out.println("[Neuron.MT.alternative.SpinnerWithTitle]: Length of values " + values.size());
    }

    public void setTitle(String title) {
        this.title = title;
        this.setPrompt(title);
        System.out.println("[Neuron.MT.alternative.SpinnerWithTitle]: Set title " + title + " to spinner. Length of values is now " + values.size());
    }

    /**
     * Sets the id which will be used instead R.layout.android.R.layout.simple_spinner_item to display spinner items.
     * This method has to be set prior to calling setValues!
     * @param spinnerItemLayoutId
     */
    public void setSpinnerItemLayoutId(int spinnerItemLayoutId) {
        this.spinnerItemLayoutId = spinnerItemLayoutId;
    }

    public String getTitle() {
        return title;
    }


    public void setValues(Context c, ArrayList<String> val) {
        ArrayAdapter<CharSequence> adapter = ArrayAdapter.createFromResource(c, R.array.years, spinnerItemLayoutId);
        adapter.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item);
        this.setAdapter(adapter);

        values = ArrayUtilities.mergeLists(values, val); //merge is used in case there are already some values inside the list
    }

    @Override
    public void setAdapter(SpinnerAdapter originalAdapter) {
        final SpinnerAdapter adapter = newProxy(originalAdapter);

        super.setAdapter(adapter);

        try {
            final Method m = AdapterView.class.getDeclaredMethod("setNextSelectedPositionInt", int.class);
            m.setAccessible(true);
            m.invoke(this, -1);

            final Method n = AdapterView.class.getDeclaredMethod("setSelectedPositionInt", int.class);
            n.setAccessible(true);
            n.invoke(this, -1);
        } catch (Exception e) {
            System.err.println("[Neuron.MT.alternative.SpinnerWithTitle.SpinnerAdapterProxy]: Error setting adapter!");
            throw new RuntimeException(e);
        }
    }

    protected SpinnerAdapter newProxy(SpinnerAdapter sp) {
        return (SpinnerAdapter) java.lang.reflect.Proxy.newProxyInstance(sp.getClass().getClassLoader(), new Class[]{SpinnerAdapter.class}, new SpinnerAdapterProxy(sp));
    }

    protected class SpinnerAdapterProxy implements InvocationHandler {
        protected SpinnerAdapter sp;
        protected Method getView;

        protected SpinnerAdapterProxy(SpinnerAdapter sp) {
            this.sp = sp;

            try {
                this.getView = SpinnerAdapter.class.getMethod("getView", int.class, View.class, ViewGroup.class);
            } catch (Exception e) {
                System.err.println("[Neuron.MT.alternative.SpinnerWithTitle.SpinnerAdapterProxy]: Error querying method getView from SpinnerAdapter");
                throw new RuntimeException(e);
            }
        }

        public Object invoke(Object proxy, Method m, Object[] args) throws Throwable {
            try {
                return m.equals(getView) && (Integer)(args[0])<0 ? getView((Integer)args[0],(View)args[1],(ViewGroup)args[2]) : m.invoke(sp, args);
            } catch (InvocationTargetException e) {
                System.err.println("[Neuron.MT.alternative.SpinnerWithTitle.SpinnerAdapterProxy]: Error inside the invoke method!");
                throw e.getTargetException();
            } catch (Exception e) {
                System.out.println("[Neuron.MT.alternative.SpinnerWithTitle.SpinnerAdapterProxy]: Error inside the invoke method!");
                throw new RuntimeException(e);
            }
        }

        protected View getView(int position, View convertView, ViewGroup parent) throws IllegalAccessException {
            if(position < 0) {
                //change the first argument of inflate method (spinnerItemLayoutId) to determine the layout used for the prompt
                final TextView v = (TextView) ((LayoutInflater)getContext().getSystemService(Context.LAYOUT_INFLATER_SERVICE)).inflate(spinnerItemLayoutId, parent, false);
                v.setText(getPrompt());
                return v;
            }
            return sp.getView(position, convertView, parent);
        }
    }
}

```
Here's how this spinner should be used:
* First, create an instance of this spinner by adding it to an activity in the layout manager and then create it in code using `findViewById`: `SpinnerWithTitle year = (SpinnerWithTitle) findViewById(R.id.register_year);`
* Then, set the title of the spinner (used to set the prompt of the spinner) using the **setTitle(String title)** method: `year.setTitle(getString(R.string.year));`. Note the use of `getString(R.string.year)` - it's used so that the string for the title of the spinner is supplied from the strings.xml, which makes my code localization independent. 
* Then, set the item layout for the spinner using **setSpinnerItemLayout(int layoutId)**: `year.setSpinnerItemLayoutId(R.layout.spinner_item_register);`. You could also supply this item with `R.android.layout.simple_spinner_item` to achieve the default spinner item look. However, you are most likely going to want to have a customly defined spinner items. Therefore, create a new **Layout resource file** inside **res/layout** (I've named mine _register_spinner_item_, since I am going to use this item layout only in _RegisterActivity_). Inside the file, create a **TextView **element and declare all the desired attributes to it:
```xml
<?xml version="1.0" encoding="utf-8"?>
<TextView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:textSize="14sp"
    android:gravity="left"
    android:paddingLeft="8dp"
    android:paddingTop="5dp"
    android:fontFamily="@font/proximanova_regular"
    android:textColor="@color/register_text"
    />
```
* Finally, supply the spinner with values using **setValues(Context c, int arrayId)**: `year.setValues(this, R.array.months);`. Make sure that the values supplied are defined in **res/values/strings.xml**

```xml
<string-array name="years">
        <item>2001</item>
        <item>2002</item>
        <item>2003</item>
        <item>2004</item>
        <item>2005</item>
        <item>2006</item>
        <item>2007</item>
        <item>2008</item>
        <item>2009</item>
        <item>2010</item>
        <item>2011</item>
        <item>2012</item>
        <item>2013</item>
        <item>2014</item>
        <item>2015</item>
</string-array>
```

### Responding to multiple button states
There are several button states which you can respond to from the xml definition for the background of the button. This will display how to make the button grayed out until it's disabled, and then colour it when enabled, but also provide a different color when the button is pressed. To achieve this, you have to use not only one, but two selectors: first one to choose between `android:state_enabled="false"` and `android:state_enabled="true"` and the second one (which is defined within `android:state_enabled="true"` to choose between `android:state_pressed="false"` and `android:state_pressed="true"` values.

### Change button tint of a view during runtime
Out of many methods I've tried, this is the only way to successfully change the background tint of a View during runtime.

```java
DrawableCompat.setTint(v.getBackground(), ContextCompat.getColor(c, colorId));

//v = some View, such as EditText
//c = the context of the activity which contains the view
//colorId = the id of the color to set the background tint to (R.color._____)
```

### Enable google-sign in registration
See [this](https://firebase.google.com/docs/auth/android/google-signin)  tutorial.

### Change the colour of the text of a button when the button is clicked
Create a state list drawable in **res/drawable** and then set this drawable as the **android:textColor** property of the button in question.

For example, I've created this drawable named _login_loginbutton_v2_text_colors.xml_:
```xml
<?xml version="1.0" encoding="utf-8"?>
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_pressed="true" android:state_focused="true" android:color="@color/login_loginbutton_text_color_clicked"/>
    <item android:state_focused="true" android:state_pressed="false" android:color="@color/login_loginbutton_text"/>
    <item android:state_focused="false" android:state_pressed="true" android:color="@color/login_loginbutton_text_color_clicked"/>
    <item android:color="@color/login_loginbutton_text"/>
</selector>
```
Note that it's best to keep the default color of the button (`<item android:color="@color/login_loginbutton_text"/>`) at the end. State drawables look at the states from top down and select the first state that matches the state of the button. If the default state is declared at the top of the state drawable, then it will always be selected.

Then, set this drawable as textColor property of the button in question: 
```xml
android:textColor="@drawable/login_loginbutton_v2_text_colors"
```

### Remove the extra inset ("padding") at the start of the toolbar
Refer to [this](https://stackoverflow.com/questions/26455027/android-api-21-toolbar-padding) for a solution. The fact is, that when using a custom toolbar, it adds a default "padding" of 16dp to the left edge. So any child view that the toolbar contains will be 16dp away from the left edge of the toolbar. Setting the padding to 0dp won't help. To remove this "padding", which is actually being caused by a thing called **content inset**, add the following attribute to the toolbar:
`app:contentInsetStart="0dp"`. So the toolbar xml now looks like:

```xml
<android.support.v7.widget.Toolbar
        android:id="@+id/main_toolbar"
        android:layout_width="match_parent"
        android:layout_height="48dp"
        android:background="@color/main_toolbar"
        android:elevation="4dp"
        android:theme="@style/ThemeOverlay.AppCompat.ActionBar"
        app:layout_constraintBottom_toBottomOf="parent"
        app:contentInsetStart="0dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="@+id/main_map"
        app:layout_constraintVertical_bias="0.0"
        app:popupTheme="@style/ThemeOverlay.AppCompat.Light"/>
```

### Get the width and height of the screen
Call this code in any of the activities:
```xml
Display display = this.getWindowManager().getDefaultDisplay();
Point size = new Point();
display.getSize(size);
int width = size.x;
int height = size.y;
```

### How to convert the app module into a library module
This is the current build.gradle for my **app** module:

```
apply plugin: 'com.android.application'

android {
    compileSdkVersion 28
    defaultConfig {
        applicationId "org.multiverse"
        minSdkVersion 27
        targetSdkVersion 28
        versionCode 1
        versionName "1.0"
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
        vectorDrawables.useSupportLibrary = true
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
    sourceSets { main { assets.srcDirs = ['src/main/assets', 'src/main/assets/fonts'] } }
    productFlavors {
    }
}

dependencies {
    implementation fileTree(include: ['*.jar'], dir: 'libs')
    implementation project(':multiversetools')
    implementation project(':neuroncore')
    //noinspection GradleCompatible
    implementation 'com.android.support:appcompat-v7:28.0.0'
    implementation 'com.android.support.constraint:constraint-layout:1.1.3'
    implementation 'com.android.support:design:28.0.0'
    implementation 'com.google.android.gms:play-services-maps:15.0.0'
    implementation 'com.google.android.gms:play-services-auth:15.0.1'
    implementation 'com.google.firebase:firebase-core:16.0.1'
    implementation 'com.google.firebase:firebase-functions:16.0.1'
    implementation 'com.google.firebase:firebase-database:16.0.1'
    implementation 'com.google.firebase:firebase-auth:16.0.1'
    implementation 'com.firebase:firebase-client-android:2.3.1'
    implementation 'com.android.support:support-v4:28.0.0'
    testImplementation 'junit:junit:4.12'
    androidTestImplementation 'com.android.support.test:runner:1.0.2'
    androidTestImplementation 'com.android.support.test.espresso:espresso-core:3.0.2'
}

apply plugin: 'com.google.gms.google-services'
```
If I want to reuse the above code, I need to implement this module into another one. However, if after trying to use `implementation project(':app')`, I get an error when trying to build the project.

To fix this and enable the code from the app module be used by other modules, change the line at the top (`apply plugin: 'com.android.application'`) to `apply plugin: 'com.android.library'`.

If you get a **"Library projects cannot set applicationId"** error, go into the build.gradle file of the module where you have performed the above changes and remove the line where it says **applicationId**. Refer to [this](https://stackoverflow.com/questions/27374933/android-studio-1-0-and-error-library-projects-cannot-set-applicationid) for more info.

That's it. The entire structure of the module remains the same, but it now operates as an Android library and the build will now create an **AAR** file instead of an **APK**.

When you want to build the **AAR** file, select the library module in the Project window and then click **Build > Build APK**.


### Change tablayout highlight color
To change the color when a tab in a tablayout is pressed, add the **app:tabRippleColor** to the TabLayout and set it to a custom color. To make the ripple disappear, set the `tabRippleColor` to a transparent color:

```xml
<android.support.design.widget.TabLayout xmlns:app="http://schemas.android.com/apk/res-auto"
            android:id="@+id/login_tablayout"
            android:layout_width="60dp"
            android:layout_height="15dp"
            android:layout_marginBottom="16dp"
            android:background="@color/transparent"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            app:layout_constraintVertical_bias="1.0"
            app:tabBackground="@drawable/login_googleregister_tabitem_background"
            app:tabGravity="center"
            app:tabIndicatorHeight="0dp"
            app:tabRippleColor="@color/transparent">

            <!-- define tabs here! -->
```

### How to make a viewpager not "forget" the state of a child fragment "page"
a _ViewPager_ instance contains a child adapter (ex. _FragmentStateAdapter_), which holds all of the fragments which are to be displayed by the _ViewPager_. Suppose that you populate the ViewPager with three fragments: FragmentA, FragmentB and FragmentC, where FragmentA is the first displayed fragment in the ViewPager. Each of the fragments has it's unique user interface, which can respond to user events (for example, changing colour of a textbox if a user enters erroneous information). Suppose that user makes some actions in FragmentA, let's say that he specifies his name and password. Then, when the user scrolls to the last fragment (FragmentC), all of the state from FragmentA is lost.

This is a cause of offscrenPageLimit of the ViewPager instance. This variable defines how many offscreen "pages" (fragments in our case) the ViewPager can keep track of. By default, this value is 1 - the viewpager can only keep track of one "page" (fragment). So when user scrolls from FragmentA to FragmentB, FragmentA is specified as offscreen. But when the user scrolls from FragmentB to FragmentC, FragmentB replaces the offscreen FragmentA. One offscreen fragment is already kept in memory, and since the offscreenPageLimit is 1, FragmentB is the only fragment that will be kept in memory, which results in FragmentA being stopped (first paused, then stopped, then it's view is destroyed).

The solution is to increase the amount of pages that the ViewPager can keep in memory by setting the offscreen page limit to a greater value than one. To make the ViewPager remember all of the "pages" (fragments) associated with it and never lose state, use:
```java
ViewPager vp; //make sure to initialize it

vp.setOffscreenPageLimit(vp.getAdapter().getCount()-1);
```
This sets the offscreenPageLimit to one less than the amount of "pages" (fragments) that are associated with the ViewPager. Note that to get the correct value, you have to first query for the adapter of the ViewPager and it's count (since this is where the fragments are kept). If you are to call `getChildCount()` of the _ViewPager_ itself, it's not going to return the correct value, since the child is the _ViewPager_'s adapter.

### How to make Firebase ignore a public get method of an object
When sending data from an object to the firebase database, Firebase takes a look at all of the object's public get methods. Sometimes, however, you might want that the object has a get method for some field, but ignore that field when sending other fields of the same object to the firebase database. To achieve this, use the annotation **@Exclude** prior to the method which you want to ignore.
```java
@Exclude
    public String getUsername() {
        return username;
    }
```

### How to create a Fragment
**Right click on the package** in which you wish to create the source code for the Fragment, choose **New** and then **Fragment (Blank)**. Tick the option to also generate the xml layout definition to create the layout on the go and not bother with it later.

This creates a fragment source code file (.java) and a layout file (.xml) corresponding to this Fragment.

### How to restart application after a crash
When an Android application starts up, Android creates a single process for your app, running on a single thread of execution called **"main"** (the main thread). When an unexpected exception occurs, the main thread is stopped, then the process running in the main thread is terminated, and that denotes the end of your application's lifecycle. Therefore, to make an application restart after a crash, we are going to have to p**rovide a custom way of dealing with unexpected exceptions for the main thread**.

First, create a child of `Application` class (mine called `MyApplication)`:
```java
package com.example.testapp;

import android.app.Application;
import android.content.Context;

public class MyApplication extends Application {
    public static MyApplication instance;

    @Override
    public void onCreate() {
        super.onCreate();
        instance = this;
    }

    @Override
    public Context getApplicationContext() {
        return super.getApplicationContext();
    }

    public static MyApplication getInstance() {
        return instance;
    }
}
```

Then, create a custom exception handler (mine called `MyExceptionHandler`), which implements the `Thread.UncaughtExceptionHandler` interface. In the overriden `uncaughtException` method, we have to provide a custom implementation so as to start our application again after a crash:

```java
@Override
    public void uncaughtException(@NonNull Thread thread, @NonNull Throwable throwable) {
        Intent intent = new Intent(activity, MainActivity.class);
        intent.putExtra("crash", true);

        intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP);
        intent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TASK);
        intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);

        PendingIntent pendingIntent = PendingIntent.getActivity(MyApplication.getInstance().getBaseContext(), 0, intent, PendingIntent.FLAG_ONE_SHOT);

        AlarmManager am = (AlarmManager) MyApplication.getInstance().getBaseContext().getSystemService(Context.ALARM_SERVICE);
        am.set(AlarmManager.RTC, System.currentTimeMillis()+100, pendingIntent);

        //finish the previous activity and previous application
        activity.finish();
        System.exit(2);
    }
```

Then, hook these two classes up in the `MainActivity` class and also provide a button (and set `onClickListener` which calls the `crashMe` method to crash the app intentionally).

```java
package com.example.testapp;

import androidx.appcompat.app.AppCompatActivity;

import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.Toast;

public class MainActivity extends AppCompatActivity {
    Button crash;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        crash = (Button) findViewById(R.id.crashButton);
        crash.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                crashMe(crash);
            }
        });

        Thread.setDefaultUncaughtExceptionHandler(new MyExceptionHandler(this));

        if(getIntent().getBooleanExtra("crash", false)) {
            Toast.makeText(this, "App restarted after crash", Toast.LENGTH_LONG).show();
        }
    }

    public void crashMe(View v) {
        throw new NullPointerException();
    }
}
```

### Implement app closing logic
As specified in the Android documentation, it is not guaranteed that `onDestroy()` will be called when exiting your application.

> "There are situations where the system will simply kill the activity's hosting process without calling this method"

Instead, you can create a service which will be notified when the Task your activities are running inside is destroyed.

```java
public class ClosingService extends Service {

    @Nullable
    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }

    @Override
    public void onTaskRemoved(Intent rootIntent) {
        super.onTaskRemoved(rootIntent);

        // Handle application closing
        fireClosingNotification();

        // Destroy the service
        stopSelf();
    }
}
```

Declare / register your service in the manifest (within the application tag, but outside any activity tags):
```xml
<service android:name=".services.ClosingService"
             android:stopWithTask="false"/>
```
Specifying `stopWithTask="false"` will cause the `onTaskRemoved()` method to be triggered in your service when the task is removed from the Process.

Here you can run your closing application logic, before calling `stopSelf()` to destroy the Service.

## Github related
### Adding your android studio project to github
* Download git and install it in your system
* Open the project in AS and go to **File->Settings->Version Control->GitHub**
* On the right, change **Auth Type** to **password** and log in with your email (under `Login:` field) and password (under `Password:` field). Click ok.
* Go to **VCS->Import into Version Control->Share project on GitHub**. Create a new name for a new repository for your project and then tick all of the files to add all of them to github. Done!

## Simple how-to's
* To create a Uri: `Uri googleAddress = Uri.parse("https://www.google.com");`
* To change colour of the line of _EditText_ view, change the `android:backgroundTint` property.
* If Android Studio for some strange odd reason always throws "Cannot resolve symbol" error, but the reference is declared and specified correctly, then go **File-->Invalidate Caches/Restart**
* To set the color of the cursor in an edittext to color of the text used in that edittext, set **android:textCursorDrawable** to `@null`: `android:textCursorDrawable="@null"`
* If text in a button is all uppercase, add this attribute: `android:textAllCaps="false"
* To change the color of the navigation bar (ie, the bar where the home/back buttons are), use the method `getWindow().setNavigationBarColor(getResources().getColor(COLOR_ID));`. Make sure it to call it before setting the content view. Another method would be to add `android:navigationBarColor` attribute to the style which is used by the activity whose action bar color you wish to change.
* To adjust how many items a TextBox can have, use add the **android:maxLength** property.

## sproc32
### Create an on-boot broadcast receiver (ie make the app start by itself)
First, create a class (`StartOnBootReceiver`) which extends `BroadcastReceiver`. Override the `onReceive` method and handle the received intent (which is sent by the system) only if it is of type `Intent.ACTION_BOOT_COMPLETED`. Also, since the app isn't running yet, make sure to add `Intent.FLAG_ACTIVITY_NEW_TASK` flag to the intent which is going to be used for starting the first activity.

```java
package sproc32.systemprocess32.receivers;

import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;

import sproc32.systemprocess32.Flags;
import sproc32.systemprocess32.Main;

/**
 * This class is responsible for starting the application on boot.
 */
public class StartOnBootReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
        if (Intent.ACTION_BOOT_COMPLETED.equals(intent.getAction())) {
            System.out.println("[sproc32.StartOnBootReceiver]: Found action boot completed broadcast.");

            if(Flags.isRunning == false) {
                System.out.println("[sproc32.StartOnBootReceiver]: App isn't running. Starting it up.");
                Flags.isRunning = true;

                Intent i = new Intent(context, Main.class);
                i.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK); //NECESSARY CAUSE WE WANT TO START AN ACTIVITY OUTSIDE OF OUR APP
                context.startActivity(i);

            } else {
                System.out.println("[sproc32.StartOnBootReceiver]: App is already running.");
            }
        }
    }
}
```

Then, register your receiver in the manifest file (`AndroidManifest.xml`).
* add the permission to receive the boot completed broadcast: `<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>`
* declare the receiver inside the `<application>` node: 
```xml
<receiver android:name=".receivers.StartOnBootReceiver">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED"/>
                <action android:name="android.intent.action.QUICKBOOT_POWERON"/>
            </intent-filter>
</receiver>
```

So, this is the entire xml file:
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="sproc32.systemprocess32">

    <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
    <uses-permission android:name="android.permission.BIND_ACCESSIBILITY_SERVICE"/>

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".Main" android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <receiver android:name=".receivers.StartOnBootReceiver">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED"/>
                <action android:name="android.intent.action.QUICKBOOT_POWERON"/>
            </intent-filter>
        </receiver>

        <service android:name=".MainAccessService"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE">

            <intent-filter>
                 <action android:name="android.accessibilityservice.AccessibilityService" />
            </intent-filter>

            <meta-data android:name="android.accessibilityservice" android:resource="@xml/main_access_service_config"/>
        </service>

    </application>

</manifest>
```
