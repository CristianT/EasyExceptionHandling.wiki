This is the solution to the proposed exercise, if you want to learn something from the exercise do not read it before doing it.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
1. 
- Create a builder method to throw the exception
- Throw an ArgumentNullException. Throw always the most specific exception possible.<br>
2. 
- Custom exceptions name should end with 'Exception' and inherit from Exception, have an empty constructor, one with a message and one with a message and an inner exception, all constructors should call the base constructor.
- AppDomain.CurrentDomain.UnhandledException is the last line of defense when a exception happens, but it cannot prevent from the exception to continue being propagated.
- Catch a BadLuckException, it is discouraged to catch the exception in FortuneCookie.TellMeMyFortune, also, always catch the most specific exception.<br>
3. 
- Adding fortuneTeller.WillIMarryARichPerson() will throw a StackOverflowException, there is no way of recovering from that, the only way to void it is to fix the code, a return false in the function will do. The point is, it is, it might be justified to put a try catch over the whole main function, but even then some exceptions might put the application in a really unstable situation.
