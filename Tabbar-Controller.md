# Reference
[tutorial](http://code.tutsplus.com/tutorials/exploring-tab-bar-controller--mobile-14063)

#
You can embed tabbarcontroller inside navigation controller, instead embed navigation controller inside tabbarcontroller

# tabbar item
In addition to these properties, a view controller also has a tabBarItem property, a unique instance of the UITabBarItem class. This property is used when the view controller is a child of a tab bar controller. A tab bar item has a title, an image, and a tag. The tag is just an integer that can be used to identify a tab bar item in the tab bar. By default, the tab bar item's title is inherited from the view controller's title property, which is why the first and last tab in the Tabbed Library application bear the title of their respective view controller.