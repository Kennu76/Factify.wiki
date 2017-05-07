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

![](http://imgh.us/Summary_Report.jpg)

**Analysis**

