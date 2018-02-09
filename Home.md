                                  !!!!Advanced Software Engineering ICP 4!!!!

Name: Vineeth Reddy Kottam

Class Id: 15

LabId: 7-1

Mail-id: vkpcw@mail.umkc.edu

Professor: Yug Yung Lee

**Source code snippets:**

**1. Code for Username and Password controls:**

`<EditText android:layout_width="wrap_content" android:layout_height="wrap_content" android:inputType="textEmailAddress" android:ems="10" android:id="@+id/txt_uname" android:hint="Username" android:layout_centerHorizontal="true" android:layout_marginTop="45dp" /> <EditText android:layout_width="wrap_content" android:layout_height="wrap_content" android:inputType="textPassword" android:ems="10" android:id="@+id/txt_Pwd" android:hint="Password" android:password="true" android:layout_below="@+id/txt_uname" android:layout_alignLeft="@+id/txt_uname" android:layout_alignStart="@+id/txt_uname" android:layout_marginTop="31dp" />`

**2. Code for validating Username and Password:**

`public void checkCredentials(View v) { EditText usernameCtrl = (EditText)findViewById(R.id.txt_uname); EditText passwordCtrl = (EditText) findViewById(R.id.txt_Pwd); TextView errorText = (TextView)findViewById(R.id.lbl_Error); String userName = usernameCtrl.getText().toString(); String password = passwordCtrl.getText().toString(); boolean validationFlag = false; //Verify if the username and password are not empty. if(!userName.isEmpty() && !password.isEmpty()) { if(userName.equals("Team7") && password.equals("Team7")) { validationFlag = true; } } if(!validationFlag) { errorText.setVisibility(View.VISIBLE); } else { //This code redirects the from login page to the home page. Intent redirect = new Intent(LoginActivity.this, TranslateActivity.class); startActivity(redirect); } } }`

**3. Translate API:**

`String getURL = "https://translate.yandex.net/api/v1.5/tr.json/translate?" + "key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e." + "c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=" + sourceText +"&" + "lang=" + sourceLang +"-"+outputLang+"&[format=plain]&[options=1]&[callback=set]";`

**Sceenshots:**

**1. Login page with a username and password**

![](https://github.com/sunnyvineethreddy/ASE_ICP4/blob/master/Documentation/mainpage.PNG)

2. Error message on entering invalid credentials:

![](https://github.com/sunnyvineethreddy/ASE_ICP4/blob/master/Documentation/invalidcredentials.PNG)

3. Translate page to translate a text from one language to other language:

![](https://github.com/sunnyvineethreddy/ASE_ICP4/blob/master/Documentation/engtotelugu.PNG)