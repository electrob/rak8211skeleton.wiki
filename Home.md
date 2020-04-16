Welcome to the rak8211skeleton wiki!

Here comes the project details and other block diagram to understand the design.

The API should be in either C or C++. For now the APIs are written in C. C++ wrapper will be added as more functionality is added.

The APIs interface should be as simple as possible, having as close resemblance to ARDUINO type APIs for GSM/GPS.

Any updates and changes to the design will also be updated here.

Design for the APIs:

---------------------------------------------
||  HTTP Library ( Arduino type Functions) ||
||                                         ||
---------------------------------------------
               
-----------------------------------------------------                     -----------------
|| AT Command APIs (For connecting to TCP/UDP)     ||  <- Response  <-    ||  GSM MODULE ||
||Generally Radio specific (Arduino type interface)||  -> AT Command ->   ||             ||
-----------------------------------------------------                     -----------------
           

