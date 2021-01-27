The time to transform the 40+ field 10,000 line flat-file CVRS to HL7 VXUV04 transform takes roughly 22 seconds. 

![image](https://user-images.githubusercontent.com/6555327/105941483-c70f0a80-601a-11eb-94cf-c7aeb8619d0a.png)

I believe the regular expressions used for message clean-up are slowing us down.  Need to optimize regex or come up with a different clean-up strategy.  For now, an issue has been created to get to this once bugs have been worked out.
