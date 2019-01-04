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