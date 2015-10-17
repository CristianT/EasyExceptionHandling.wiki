# 1
- Create a builder method to throw the exception
- Throw an ArgumentNullException. Throw always the most specific exception possible.<br>
# 2
- Custom exceptions name should end with 'Exception' and inherit from Exception, have an empty constructor, one with a message and one with a message and an inner exception, all constructors should call the base constructor.
- AppDomain.CurrentDomain.UnhandledException is the last line of defense when a exception happens, but it cannot prevent from the exception to continue being propagated.
- Catch a BadLuckException, it is discouraged to catch the exception in FortuneCookie.TellMeMyFortune, also, always catch the most specific exception.<br>
