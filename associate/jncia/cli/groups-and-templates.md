# Groups and Templates

Groups and Templates provides some handy techniques to reuse configuration statements for other parts of the configuration and even in other devices.\
You use _**configuration groups**_  to use in other parts of the same configuration and you use _**configuration templates**_ to load common elements used in the configurations of different devices.

## Configuration Groups

For those settings repeated in may parts of the configuration (such as interface parameters), configuration groups are sets of statements that you can apply to multiple parts of the configuration to create smaller, more logically constructed configuration files.\
Not only is your initial setup faster but when you need to make a change you can do it in one place and have it apply everywhere.\
Remember - where you apply it is important as only that specific hierarchy level (and below) inherits the group statements. Also the ordering of the configuration groups is also important as the OS inherits statements in the order that they are applied.&#x20;

### Example: Using Interface Range and Configuration Groups Features

* **Interface Ranges** **Enables You To:**
  * &#x20;Specify a set of identical interfaces as an interface group and apply a common configuration
  * Able to reference this group elsewhere in the configuration
  * The group can consist of lexical member ranges or individual; or non-sequential members
  * Only physical interface names allowed, no logical interfaces are permitted.



