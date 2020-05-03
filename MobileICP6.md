Nikita Goyal

Class ID-10

> **TASK**
> ***
Create a Medical AssistantApplication in the following steps.

1. Use the layout given in the second use case speech to text.

2. As soon as the app opens, it should say hello

3. Then the user clicks on the mic button to say hello

4. Once the user said hello, the app should speak, "what is your name?"

5. Then the user clicks on the mic button to say, "My name is"+<your name>

6. Extract the name of the user and then save it as editor level.

Code snippet: 

private SharedPreferences preferences; private SharedPreferences.Editor editor;preferences = getSharedPreferences(PREFS,0);editor = preferences.edit();editor.putString(NAME,<extracted name>).apply();
//private static final String NAME = "name";

7. Also, show the name on the screen 

8. When the user asks the following questions, appropriate answers should be given:

![Capture](https://user-images.githubusercontent.com/47010164/80866009-06f2be00-8c52-11ea-891b-721639a4bb0e.PNG)

**OUTPUT**

