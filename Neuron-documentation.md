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
* **Textview firstNameErrorView**
* **TextView lastNameErrorView**
* **TextView usernameErrorView**
* **TextView passwordErrorView**
* **TextView repeatPasswordErrorView**
* **TextView emailErrorView**
* **TextView sexErrorView**
* **TextView dayErrorView**
* **TextView acceptErrorView**
