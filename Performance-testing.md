We used Apache JMEter 3.1 to generate and execute tests. For recording we used Badboy.

## Configuration

Tests are executed using the latest version live test enviroment (factify.herokuapp.com)

Test plan configuration

![](http://imgh.us/Factify_1.jpg)


**Thread Group**

Amount of users which execute the tasks. There is 20 users.

**HTTP Request Defaults**

Defines the web context address. Set to factify.herokuapp.com in current test scenario.

**HTTP Cookie Manager**

This element is responsible for storing the JSESSIONID cookies upon authentication.

**Login**

These elements are used only once per user.

**Overall**

Actions which are used for a period of time.

**Constant Throughput Timer**

This limits the amount of request per user to 6.


**Summary Report**

The test was run for 1 hour.
![](http://imgh.us/Summary_Report.jpg)

**Analysis**

Initial registering and login requests were done only 20 times and that is not enough to make any conclusions.

Average request time is 330 which is acceptable, because server is in US. It would be lower, but create fact and myfacts request times respectively were 628 and 595. Which is quite high, but each time there were added new facts and the loading took more time. And myfacts page shows all of your facts.

**Conclusion**

In order to improve performance, we should lower the amount facts that are shown initially in myfacts. 
All in all 20 users shouldn't cause problems for our webapp.