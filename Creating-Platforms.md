The first thing to do is to make sure you have the custom window opened:

![](http://renderedturkey.com/content/images/2016/09/open_window.png)

The newly opened window should look like this:

![](http://renderedturkey.com/content/images/2016/09/pb_window.png)


There are three UI items here:
  * **Documentation button**: when clicked, it will open a browser page to this wiki.
  * **Material selector**: use this to add a default material to platforms yet to be created.
  * **Create New button**: when clicked, this will create a new platform GameObject in the scene view.


Click the 'Create New' button. In the project hierarchy you should now see a new GameObject called Platform_Container:

![](http://renderedturkey.com/content/images/2016/09/platform_container.PNG)

There are a few GameObjects here, which we will go over:
  * **Platform_Container**: use this to move and rotate the platform
  * **Platform**: the platform, with the mesh, renderer, collider.
  * **Section_1**: the first section in a platform. A section contains all the points that make the shape of the platform.
  * **Point_0**: the first point in a section. 