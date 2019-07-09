The first step in testing the flow is building up a test case for the standard process. The purpose of it is to make sure that the main user actions flow is safe and reliable. So, here is the [test case](https://github.com/Almansherov/looka/wiki/Test-Case-for-Logo-Creation) for it. 

However, I would add couple of more testing scenarios in order to see the behaviour of the web-platform.<br/>
[Negative Testing](https://github.com/Almansherov/looka/wiki/Negative-Testing) would be the next testing stage. It helps to focus on error messages, tool-tips, and messages as general.

[Stress testing](https://github.com/Almansherov/looka/wiki/Stress-Testing) helps us to see how the web-platform reacts to the abnormal actions. Practice shows that sometimes developers forget about making a limit for clicking a button. If the button is being clicked couple of times before the page is being processed, there will be couple of requests, which is not the best way. Later, it can lead to a slow processing of the system.

Looka is a web-platform, so it is important to know the load peaks. Load test would help us to find out what is the max amount of Users that the platform is able to process. [Jmeter](https://jmeter.apache.org/) can help us to set the loading process out.

And the last, Looka uses algorithm for processing the inputs of a User such as: Company Name, Colors, Styles, Symbols, and even Types of Business. It is important to test the process of finding the best options for a User. However, I believe there should be detailed technical documentation in order to build a scenario for manual testing of the algorithm. In order algorithm to be qualified, unit tests and api tests should be applied.  


