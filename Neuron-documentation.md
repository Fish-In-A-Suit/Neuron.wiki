## Registration process
The main activity concerned with registering a new user to Neuron is the _RegisterActivity_.

There are two ways to register, however. One is using your google account and then specifying the username, date of birth and sex from a pop-up window in _LoginActivity_, and the other is registering with email and password from _RegisterActivity_. 

### Registering through RegisterActivity
_RegisterActivity_ consists of the following elements:
* `EditText firstName` - to get the first name of the user
* `EditText lastName`- to get the last name of the user
* `EditText username`- to get the username (the name which will be displayed to others)
* `EditText password`and `EditText repeatPassword`to get the password of the user
* `EditText email` to get the email of the user
* `RadioButton male`and `RadioButton female`so the user can specify their sex
* `SpinnerWithTitle month`, `SpinnerWithTitle year` and `EditText day`so the user can specify their birthday. 
* `Checkbox acceptTermsAndPrivacy`so the user accepts the terms of use and privacy policy

Most of the above views are associated with corresponding text views, so that probable mistakes which the user can make during the registration process can be reported back to the user. These are: TYPE THESE IN!

Then, there is also the register button, which is of prime importance to this activity,since it is the button which will attempt to register the user to the server. 

The registration process is handled from one class called: **_Registration_** (found in neuroncore.registration package). These are the variables of the _Registration_ class:
* **RegistrationEligibility registrationEligibility** - this class is used to check the eligiblity of other variables during the registration process (ex. if the name is long enough, etc.), and ultimately allow (or not allow) the user to use the register button.
* **RegisteredUser registeredUser** - If RegistrationEligibility allows registration and the user clicks the register button, then an instance of this class is constructed from the fields of RegistrationActivity (ex. first name, last name, password, etc) and passed on to the method `RegistrationNetworking.registerUser(final Activity currentActivty, final Class targetActivityClass, final FirebaseAuth fbAuth, final RegisteredUser registeredUser)` as the fourth parameter, which registers the user to the server (authentication and user data to database).

The following Views correspond to the eponymous Views from RegisterActivity. They are all used to collect user data from the user during the registration process:
* **EditText firstName**
* **EditText lastName**
* **EditText username**
* **EditText password**
* **EditText repeatPassword**
* **EditText email**
* **RadioButton male**
* **RadioButton female**
* **Spinner month**
* **EditText day**
* **Spinner year**
* **CheckBox acceptTermsAndPrivacy**
* **Button registerButton**

The following View also correspond to the eponymous Views from RegisterActivity, just that they are used to inform the user about any errors and mistakenly (ex. if the user specified a character that is not allowed) specified data during the registration process:
* **Textview firstNameErrorView** - possible errors: first name is too short or first name contains invalid characters
* **TextView lastNameErrorView** - possible errors: last name is too short or last name contains invalid characters
* **TextView usernameErrorView** - possible errors: username is too short or username contains invalid characters
* **TextView passwordErrorView** - possible errors: password too short or passwords don't match
* **TextView repeatPasswordErrorView** - possible errors: password too short or passwords don't match
* **TextView emailErrorView**
* **TextView sexErrorView**
* **TextView dayErrorView** - possible errors: day specified is not allowed (only 31 days in a month)
* **TextView acceptErrorView**

For the error display views to work correctly, you have to call the following method: `public void initalizeErrorDisplayViews(TextView firstNameErrorView, TextView lastNameErrorView, TextView usernameErrorView, TextView passwordErrorView, TextView repeatPasswordErrorView, TextView emailErrorView, TextView sexErrorView, TextView dayErrorView, TextView acceptErrorView)` 

To use the Registration class, you must first use it's constructor and provide all of the requested variables. Note that the first parameter refers to the Context of the activity which contains all of the other parameters:
```java
public Registration(Context context, EditText firstName, EditText lastName, EditText userName, EditText password, EditText repeatPassword, EditText email, RadioButton male, RadioButton female, Spinner month, EditText day,
                        Spinner year, CheckBox acceptTermAndPrivacy, Button registerButton) {
```

Then, to actually start the registration process (ie, start listening for changes in the views provided to the constructor), you must call the **startRegistrationProcess()**. This method configures listeners on all of the previously input parameters, which denotes the beginning of the registration process:
* **EditText firstName**: TextChangedListener is configured. There are two conditions which must be fulfilled if the firstName is considered eligible: **sufficientLength** and **noIllegalCharacters**. On each text changed event, these two conditions are checked (`RegistrationUtilities.checkFirstNameLength`, `RegistrationUtilities.checkNameAllowedCharacters`). If both conditions are true, then the **eligibleFirstName** boolean in **registrationEligibility** is set to true: `registrationEligibility.setEligibleFirstName(true)`. Else the **eligibleFirstName** in **registrationEligibility** is set to false and the user is informed about the appropriate error which they have made.
* **EditText lastName** The process is the same as for the first name, apart from the fact that the field that is to be deterimined in **registrationEligibility** is **eligibleLastName**.
* **EditText username** The process is the same as with the first/last name, just that the conditions (sufficientLength and noIllegalCharacters) are checked with `RegistrationUtilities.checkUsernameLength` and `RegistrationUtilities.checkUsernameAllowedCharacters` methods. The **eligibleUsername** boolean in **registrationEligibility** is to be determined.
* **EditText password**: As far as password is concerned, only the length is checked using `RegistrationUtilities.checkPasswordSufficientLength`. If the length is sufficient, then the **passwordSufficientLength** boolean in **registrationEligibility** is set to true (`registrationEligibility.setPasswordSufficientLength`). Else, it is set to false and the user is notified that the password is too short.
* **EditText repeatPassword**: On each text changed event, two things are checked - the length and whether the passwords match. The length of both password fields is checked with the following calls: `registrationEligibility.setPasswordSufficientLength(RegistrationUtilities.checkPasswordSufficientLength(password.getText().toString()));` and `registrationEligibility.setPasswordSufficientLength(RegistrationUtilities.checkPasswordSufficientLength(repeatPassword.getText().toString()));`. Then, it is checked whether the passwords match: `boolean passwordsMatch = StringUtilities.compare(s.toString(), password.getText().toString());`, where `s` refers to the **CharSequence** specified in the **repeatPassword** field. The `StringUtilities.compare(String, String)` method returns true, if the specified strings are identical. If both passwords match, then the **matchingPassword** boolean in **registrationEligibility** is set to true, else it is set to false and the user is notified that the passwords don't match.
* **EditText email**: google provides no option to check whether an email exists, therefore you have to implement a verification process. At this stage, the only conditions checked are that the email field isn't empty and that it contains an @ symbol. If the conditions are met, **eligibleEmail** in **registrationEligibility** is set to true, else it's set to false.
* **RadioButton male** and **RadioButton female**: One of them has to be selected if **eligibleSex** in **registrationEligiblity** is to be set to true.
* **EditText day** is used to input a number for the day of the birthday. If the number exceeds 31, then the user is notified that they have specfieid an invalid number. Then, it is checked for the eligibility of the entire birthday (ie day, month and year eligibility). If all of the specified booleans are true, the **eligibleBirthday** in **registrationEligibility** is set to true.
* **Spinner month** and **Spinner year** the first time they are selected, their corresponding eligibilites (monthEligibility and yearEligiblity) are set to true. Then, it is always checked for the eligibility of the entire birthday (ie day, month and year eligibility). If all of the specified booleans are true, the **eligibleBirthday** in **registrationEligibility** is set to true.
* **CheckBox acceptTermsAndPrivacy**: OnCheckedChangeListener is set, which sets the **eligibleAcceptance** field in **registrationEligibility** to true if the state is checked (and false if state of the checkbox is unchecked).

For the register button to work properly, you have to call `setupRegisterButton(final Button registerButton, final Activity currentActivity, final Class targetActivityClass, final FirebaseAuth fbAuth)`. If the register button is clicked (provided that it is enabled after all of the conditions in registrationEligibility are true), first a RegisteredUser instance is constrcuted out of all of the fields needed during the registration process (`registeredUser = RegistrationUtilities.createRegisteredUser(firstName, lastName, username, password, email, male, month, day, year);`). Then, this RegisteredUser instance is authenticated to the server and stored at the database using `RegistrationNetworking.registerUser(currentActivity, targetActivityClass, fbAuth, registeredUser);`. Then, activity specified as **targetActivityClass** is started.

### Registrating with a Google account
Users can also choose to register using their Google account from the _LoginActivity_ using the **login_google_sign_in_button**. This button is configured from the `cofigureGoogleButton()` method inside _LoginActivity_. When this button is clicked, the method **LoginNetworking.signUserInWithGoogle(Context activityContext, FragmentActivity activity)** is called: 
```java
LoginNetworking.signUserInWithGoogle(LoginActivity.this.getBaseContext(), LoginActivity.this);
```
This method collects some basic information from Google and then returns code execution to `onActivityResult(int requestCode, int resultCode, Intent data)` of _LoginActivity_ via a google-sign-in-intent (`Intent signInIntent = Auth.GoogleSignInApi.getSignInIntent(googleApiClient);`) and **startActivityForResult** method (`activity.startActivityForResult(signInIntent, RC_SIGN_IN);`).

What follows the above process is the execution of the `onActivityResult(int requestCode, int resultCode, Intent data)` method of _LoginActivity_. This method first tries to construct an incomplete instance of a **DatabaseUser** by calling **determineSignInSuccess(int requestCode, Intent data, final Activity sourceActivity, final Class targetActivityClass, final ViewTab viewTab)**:
```java
DatabaseUser incompleteDatabaseUser = LoginNetworking.determineSignInSuccess(requestCode, data, LoginActivity.this, MainActivity.class, afterGoogleSignupTab);
```
This method determines the success of the google sign in (if the user has chosen/specified a valid google account), queries the name and email (and id, photo and phoneURL which aren't used yet), calls `firebaseAuthWithGoogle(account, sourceActivity, targetActivityClass, viewTab);` (which attempts to authenticate the google user to the firebase server), and then (after the `firebaseAuthWithGoogle` method is finished) returns the incomplete instance of _DatabaseUser_: `return new DatabaseUser("", accountName, accountEmail, null, null);` (username isn't yet speciefied, as aren't sex or birthday).

The **firebaseAuthWithGoogle(GoogleSignInAccount account , final Activity sourceActivity, final Class targetActivityClass, final ViewTab tab)** method tries to authenticate a google-sign-in user to the firebase servers. If the user is a completely new (ie hasn't logged in with google before), then the specified ViewTab is shown (that is, the **login_after_google_signup_collection**, in my case), which forces the user to specify further data about their account. If the user has already logged in with google before, then this method automatically proceeds to the activity specified by `targetActivityClass`.
* Note: if the user is new is checked via: `task.getResult().getAdditionalUserInfo().isNewUser()`

**CONSTRUCTION OF THE VIEWTAB WHICH COLLECTS ADDITIONAL USER INFORMATION IF THE GOOGLE-SIGN-IN USER IS NEW**

Google users which are logging in (registering) for the first time lack some information, which is needed to properly store the user on the database. These three pieces of information are the user's **username**, **sex** and **birthday**. 

To collect this information, a _ViewTab_ instance holding three fragments is shown in _LoginActivity_. The _Fragment_s pf the ViewTab (**login_after_google_signup_collection**) are:
* UsernameTab
* SexTab
* BirthdayTab
Do note that the naming is to some extent misleading. All of the above "tabs" are actually _Fragment_ instances, but have been named as "tabs" due to the fact that they are used in a _ViewTab_ instance.

Do also note that **ViewTab** is of my own creation. I've created this class to bridge the gap between _ViewPager_ and _TabLayout_ classes. This class is actually container, which holds one _ViewPager_ instance and the associated _TabLayout_ instance. It also provides several methods, such as `hide` or `unhide`, to hide or unhide the entire _ViewTab_ instance (achieved by hiding both the _ViewPager_ and the associated _TabLayout_ instance). 

The _ViewTab_ instance which collects additional information for first-time logged-in users is named **afterGoogleSignUpTab**. This instance is set up from withing the `onCreate` method of _LoginActivity_ by calling `configureViewTab((ViewPager) findViewById(R.id.login_after_google_signup_collection), (TabLayout) findViewById(R.id.login_tablayout));` This method first, sets some properties of the input _TabLayout_:
```java
 tl.setTabGravity(TabLayout.GRAVITY_FILL);
 GeneralTools.setTabLayoutMargins(tl, 0, 0, 20, 0);
```
Then, it sets up the afterGoogleSignUpTab instance:
```java
        afterGoogleSignupTab = new ViewTab(vp, tl);
        afterGoogleSignupTab.setBackgroundLayout((View) findViewById(R.id.login_viewPagerLayout));
        afterGoogleSignupTab.hide(); //hidden by default
        LoginPagerAdapter lpa = new LoginPagerAdapter(getSupportFragmentManager(), afterGoogleSignupTab.getTabCount());
        afterGoogleSignupTab.configureViewPager(lpa);
```
Then, so as to make the ViewPager associated with afterGoogleSignUpTab not discard the fragments which aren't in use (default threshold is 1), `GeneralTools.makeViewPagerNotForget(afterGoogleSignupTab.getViewPager());` is called, which sets the offscreen page limit of the specified _ViewPager_ instance to one less than the number of elements that the adapter for this _ViewPager_ contains (note that the correct number of elements has to be queried through the adapter associated with the _ViewPager_ and not the _ViewPager_ itself, since _ViewPager_ only contains one child and that is the adapter!): `vp.setOffscreenPageLimit(vp.getAdapter().getCount()-1);`

The TabLayout contains three circles (fill is transparent, border is blue), which the user can tap so as to switch between tabs of the ViewPager. To make the user know which tab they are at, the fill inside the correct "circle" has to be set. This is done with the following code:
```java
        //this configures that the dot is displayed in the tablayout to indicate which tab the user is currently in
        final TabSwitcher tabSwitcher = new TabSwitcher(null);

        TabLayout.Tab initialTab = afterGoogleSignupTab.getTabLayout().getTabAt(0);
        initialTab.setIcon(R.drawable.login_googleregister_tabitem_background_position); //set the position of the first tab
        tabSwitcher.setTab(initialTab);

        afterGoogleSignupTab.getTabLayout().addOnTabSelectedListener(new TabLayout.OnTabSelectedListener() {
            //called each time a new tab is selected
            @Override
            public void onTabSelected(TabLayout.Tab tab) {

                System.out.println("[Neuron.LoginActivity]: Setting viewpager item to tab with position " + tab.getPosition());
                afterGoogleSignupTab.getViewPager().setCurrentItem(tab.getPosition());

                if(null != tabSwitcher.getTab()) {
                    tabSwitcher.getTab().setIcon(R.drawable.login_googleregister_tabitem_background);
                }

                tab.setIcon(R.drawable.login_googleregister_tabitem_background_position);
                tabSwitcher.setTab(tab);

            }

            @Override
            public void onTabUnselected(TabLayout.Tab tab) {

            }

            @Override
            public void onTabReselected(TabLayout.Tab tab) {

            }
        });

        afterGoogleSignupTab.getViewPager().addOnPageChangeListener(new ViewPager.OnPageChangeListener() {
            @Override
            public void onPageScrolled(int i, float v, int i1) {

            }

            //called each time a new page is selected by scrolling to it in viewpager
            @Override
            public void onPageSelected(int i) {
                TabLayout.Tab currentTab = afterGoogleSignupTab.getTabLayout().getTabAt(i);

                afterGoogleSignupTab.getViewPager().setCurrentItem(i);

                if(null != tabSwitcher.getTab()) {
                    tabSwitcher.getTab().setIcon(R.drawable.login_googleregister_tabitem_background);
                }

                currentTab.setIcon(R.drawable.login_googleregister_tabitem_background_position);
                tabSwitcher.setTab(currentTab);
            }

            @Override
            public void onPageScrollStateChanged(int i) {

            }
        });
```
Now, the `onActivityResult(int requestCode, int resultCode, Intent data)` proceeds execution (all of the above processes are followed the call to `LoginNetworking.determineSignInSuccess`). First, a list of all of the fragments is stored in a _List<Fragment>_ instance called **allFragments** by calling: `List<Fragment> allFragments = GeneralTools.findFragmentsInViewPager(afterGoogleSignupTab.getViewPager());`. Then, each of the three fragments used in the ViewTab instance (username, sex, birthday) is cast from _allFragments_ (_UsernameTab_ is at index 0, _SexTab_ at index 1 and _BirthdayTab_ at index 2):
```java
UsernameTab usernameFragment = (UsernameTab) allFragments.get(0);
SexTab sexFragment = (SexTab) allFragments.get(1);
BirthdayTab birthdayFragment = (BirthdayTab) allFragments.get(2);
```
Then, an instance of AfterGoogleSignUpManager is created and started, which is to handle all of the user-related processess during the time of querying additional user information:
```java
        afterGoogleSignUpManager = new AfterGoogleSignUpManager(this, afterGoogleSignupTab, (UsernameTab) usernameFragment, (SexTab) sexFragment,
                (BirthdayTab) birthdayFragment, incompleteDatabaseUser);
        //start the signup manager
        afterGoogleSignUpManager.start();
```
Calling the start method on **afterGoogleSignUpManager** results in that instance to start logging (via several listeners) all three of the _Fragment_s: the _UsernameTab_, _SexTab_ and _BirthdayTab_. The process from here quite resembles the process of checking for eligiblity of the specified data within the standard registration process, just that some of the fields of registrationEligibility are automatically set to true (since the user is logging in with google, which means that fields like name or email eligiblity are automatically true):
```java
        registrationEligibility = new RegistrationEligibility();
        //these all are catered for by google
        registrationEligibility.setEligibleFirstName(true);
        registrationEligibility.setEligibleLastName(true);
        registrationEligibility.setPasswordSufficientLength(true);
        registrationEligibility.setMatchingPassword(true);
        registrationEligibility.setEligibleEmail(true);
        //todo: implement a way for the user to accept license agreement
        registrationEligibility.setEligibleAcceptance(true);
```
If data across all three different _Fragment_s is correctly specified, then all three register buttons on all three fragments are enabled, which allow the user to register to the database.

If any of the three register buttons are clicked, then the user instance is tried to be sent to the database. After the click on a register button, the method `registerUserToDatabase()` (of class _AfterGoogleSignUpManager_) is called, which in turn calls `DatabaseNetworking.checkForEmailClashesAndSendToDatabase(databaseUser, this);`, where `databaseUser` is an instance of the user with complete information, and `this` refers to the instance of _AfterGoogleSignUpManager_.

If any of the register buttons are clicked, then the user instance is first stored on the database by calling `databaseUser.sendDataToDatabase();` and then launching the main activity `GeneralTools.launchNewActivity(context, MainActivity.class);`. This method checks for **email collisions** (ie. if the user which is currently registering isn't using an email that is already used by some other account). If no email collisions have been found, then the user's information is sent to the database (`dbUser.sendDataToDatabase();`) and the main activity is started by calling `agsm.updateUI();`. If email clashes have been found (ie. the user is using an email which is already in use by some other account), then: CONTINUE HERE!

## Storing data on the firebase database
### Storing registered user data
The following five variables are important when it comes to storing data for a user:
* username
* birthday
* email
* full name
* sex

Registered user data is stored on the database under the **user_data** branch. Each new user has their unique node (which is the child of **user_data**), which can be queried using the **username** of the user. This is the database structure of the user_data node:
```
neuron-backbone
  |
  + - user_data
        |
        + - USERNAME
              |
              + - BIRTHDAY
              + - EMAIL
              + - FULLNAME
              + - SEX

//this is an example of a real user registered to the database:
neuron-backbone
  |
  + - user_data
        |
        + - Cokomajstr
              |
              + - birthday: "APRIL 23 2001"
              + - email: "skorjanc.aljosa@gmail.com"
              + - fullName: "Aljoša Škorjanc"
              + - sex: "Male"
```
User registration data is send to the database via a **DatabaseUser** instance. Each DatabaseUser instance has the following fields:
* username
* fullname
* email
* sex
* birthday
In short, it containts all of the fields which are needed to register a user to the database. Each _DatabaseUser_ instance implements the **Networkable** interface, which demands the method `sendDataToDatabase()` to be implemented. This is the implementation of this method in the _DatabaseUser_ class:
```java
@Override
    public void sendDataToDatabase() {
        DatabaseNetworking.getDatabaseReference().child(Constants.DATABASE_USER_DATA_LOCATION).child(username).setValue(this);
    }
```
First, the reference to the rood node is queried (the **neuron-backbone** node; `DatabaseNetworking.getDatabaseReference()`) and from that node, the child specified under **Constants.DATABASE_USER_DATA_LOCATION** (`"user_data"`) is queried (`.child(Constants.DATABASE_USER_DATA_LOCATION)`) and from that child node, a new child node is queried (or created if not found) using the **username** of the _DatabaseUser_ instance (`.child(username)`) and setting the _DatabaseUser_ itself as the value of the queried (or newly created) node (`.setValue(this)`).

Do note that when passing the whole instance of the _DatabaseUser_ class to the `setValue` method, the values which can be accessed through getter method of the _DatabaseUser_ class are sequentially set as "children" of the node on which `setValue` is called.

# A detailed insight into how the ViewPager inside LoginActivity works
If the user is logging in with their google account for the first time (this process is from now on called **First-Time Google Sign-Up**, or **FTGS** for short), then the application has to collect further information so that the user can be registered to the database normally. This information includes: **username, password, sex and birthday**. To collect each of the four pieces of information, a `ViewPager` is used in combination with a _TabLayout_, which holds four different Tabs, which are actually Fragments, which are used to gather the aforementioned information about the user.

A conjoined class, named **ViewTab** has been created inside org.multiverse.multiversetools (might be subject to change), which joins the ViewPager class and the TabLayout class for easier use (for example, to hide both, the _ViewPager_ and the _ViewTab_, just call the `hide()` method on the ViewTab). This class is represented in LoginActivity as a variable named **FTGStab**.

`FTGStab` is configured in the `onCreate` method of _LoginActivity_, by calling the method `configureViewTab((ViewPager) findViewById(R.id.login_FTGS_viewpager), (TabLayout) findViewById(R.id.login_FTGS_tablayout));`. This method sets up all of the necessary things regaring the ViewPager, TabLayout and its fragments, should the need arise to collect further information from the user. But before going on, we have to discuss layout of the relevant components inside LoginActivity.

The entire "functionality" for FTGS user-data collection is presented with one _ConstraintLayout_ (which is a part of LoginActivity, of course): **login_FTGS_viewPagerLayout**. This layout contains two children: **login_FTGS_viewpager**, which is reponsible for displaying different fragments to the user, and **login_FTGS_tablayout**, which enables the user to navigate between different fragments by means of clicking on the dots.

Now, off to the `configureViewTab(ViewPager vp, TabLayout tl)` method. The stated bullets point follow the flow of this method sequentially.
* First, some properties of the TabLayout are changed, so as to position the circles (dots used to navigate between the fragments) nicely:

```java
tl.setTabGravity(TabLayout.GRAVITY_FILL);
GeneralTools.setTabLayoutMargins(tl, 0, 0, 20, 0);
```

* Then, FTGStab is created from the specified ViewPager and TabLayout. The background layout for FTGStab is also specified (login_FTGS_viewPagerLayout), which will be used for hiding/unhiding the entire thing when necessary:

```java
FTGStab = new ViewTab(vp, tl);
FTGStab.setBackgroundLayout((View) findViewById(R.id.login_FTGS_viewPagerLayout));
```

* Then, a thing called **LoginPagerAdapter** is created. A _ViewPager_ can flip left and right thorugh pages of data. To specify which data you want to flip through, you have to implement a _PagerAdapter_ to generate the pages that the ViewPager shows. a ViewPager is most commonly used in conjunction with a Fragment. Therefore, an instance (our own subclass of it actually) of **FragmentPagerAdapter** will be used to make the _ViewPager_ display different fragments. In order for the ViewPager to actually know which pages to display, you have to create your own custom child of the _FragmentPagerAdapter_ class. This class is the _LoginPagerAdapter_. It holds all of the four fragments, each of which collects a different piece of information from the user (username - **UsernameFragment**, password - **PasswordFragment**, sex - **SexFragment**, birthday - **BirthdayFragment**) ... _note: see "Creating Fragments" in Android programming to find out how to create Fragments._ Make sure to initialize these fragments in the constructor. Then, also make sure to overridde the `getItem(int i)` method, to return the correct fragment instances (for example, in _LoginPagerAdapter_, item at location 0 always corresponds to the _UsernameFragment_, etc). LoginPagerAdapter also provides a `getCount()` method, to  return the total count of the fragments it contains. LoginPagerAdapter is then supplied to the correct ViewPager by using the method `configureViewPager(FragmentPagerAdapter fpa)` on the FTGStab instance:

```java
//this code corresponds to the two lines that create the LoginPagerAdapter and supply it to the viewpager
LoginPagerAdapter lpa = new LoginPagerAdapter(getSupportFragmentManager(), FTGStab.getTabCount());
FTGStab.configureViewPager(lpa);
```

```java
//this is the source code of LoginPagerAdapter

package org.multiverse.alternative;

import android.support.v4.app.Fragment;
import android.support.v4.app.FragmentManager;
import android.support.v4.app.FragmentPagerAdapter;

import org.multiverse.registration.firstTimeGoogleSignup.BirthdayFragment;
import org.multiverse.registration.firstTimeGoogleSignup.PasswordFragment;
import org.multiverse.registration.firstTimeGoogleSignup.SexFragment;
import org.multiverse.registration.firstTimeGoogleSignup.UsernameFragment;

/**
 * Pager adapter used to display tabs if the user decides to sign up with google so as to get user's username, sex and birthday
 */
public class LoginPagerAdapter extends FragmentPagerAdapter {
    int numberOfFragments;

    private UsernameFragment usernameFragment;
    private PasswordFragment passwordFragment;
    private SexFragment sexFragment;
    private BirthdayFragment birthdayFragment;

    public LoginPagerAdapter(FragmentManager fm, int numberOfFragments) {
        super(fm);
        System.out.println("[Neuron.LoginPagerAdapter]: Creating a new LoginPagerAdapter with " + numberOfFragments + " tabs.");
        this.numberOfFragments = numberOfFragments;

        usernameFragment = new UsernameFragment();
        passwordFragment = new PasswordFragment();
        sexFragment = new SexFragment();
        birthdayFragment = new BirthdayFragment();
    }

    @Override
    public Fragment getItem(int i) {
        switch(i) {
            case 0:
                System.out.println("[Neuron.LoginPagerAdapter]: Selected 0. Returning username tab: " + usernameFragment.toString());
                return usernameFragment;
            case 1:
                System.out.println("[Neuron.LoginPagerAdapter]: Selected 1. Returning sex tab: " + passwordFragment.toString());
                return passwordFragment;
            case 2:
                System.out.println("[Neuron.LoginPagerAdapter]: Selected 2. Returning birthday tab: " + sexFragment.toString());
                return sexFragment;
            case 3:
                System.out.println("[Neuron.LoginPagerAdapter]: Selected 3. Returning birthday tab: "+ birthdayFragment.toString());
                return birthdayFragment;
            default:
                System.out.println("[Neuron.LoginPagerAdapter]: Selected " + i + " Returning default null.");
                return null;
        }
    }

    @Override
    public int getCount() {
        return numberOfFragments;
    }
}
```

* Then, another important method is called, which prevents the viewpager from "forgetting" the state of the fragments which are not currently displayed: `GeneralTools.makeViewPagerNotForget(FTGStab.getViewPager());`

* The following code is responsible for switching between the tabs and setting the icons of the TabLayout correctly, so that the user knows which tab (fragment) they are on:

```java
//this configures that the dot is displayed in the tablayout to indicate which tab the user is currently in
        final TabSwitcher tabSwitcher = new TabSwitcher(null);

        TabLayout.Tab initialTab = FTGStab.getTabLayout().getTabAt(0);
        initialTab.setIcon(R.drawable.login_googleregister_tabitem_background_position); //set the position of the first tab
        tabSwitcher.setTab(initialTab);

        FTGStab.getTabLayout().addOnTabSelectedListener(new TabLayout.OnTabSelectedListener() {
            //called each time a new tab is selected
            @Override
            public void onTabSelected(TabLayout.Tab tab) {

                System.out.println("[Neuron.LoginActivity]: Setting viewpager item to tab with position " + tab.getPosition());
                FTGStab.getViewPager().setCurrentItem(tab.getPosition());

                if(null != tabSwitcher.getTab()) {
                    tabSwitcher.getTab().setIcon(R.drawable.login_googleregister_tabitem_background);
                }

                tab.setIcon(R.drawable.login_googleregister_tabitem_background_position);
                tabSwitcher.setTab(tab);

            }

            @Override
            public void onTabUnselected(TabLayout.Tab tab) {

            }

            @Override
            public void onTabReselected(TabLayout.Tab tab) {

            }
        });

        FTGStab.getViewPager().addOnPageChangeListener(new ViewPager.OnPageChangeListener() {
            @Override
            public void onPageScrolled(int i, float v, int i1) {

            }

            //called each time a new page is selected by scrolling to it in viewpager
            @Override
            public void onPageSelected(int i) {
                TabLayout.Tab currentTab = FTGStab.getTabLayout().getTabAt(i);

                FTGStab.getViewPager().setCurrentItem(i);

                if(null != tabSwitcher.getTab()) {
                    tabSwitcher.getTab().setIcon(R.drawable.login_googleregister_tabitem_background);
                }

                currentTab.setIcon(R.drawable.login_googleregister_tabitem_background_position);
                tabSwitcher.setTab(currentTab);
            }

            @Override
            public void onPageScrollStateChanged(int i) {

            }
        });
```