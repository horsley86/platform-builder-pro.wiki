**Step 1:** The first thing to do is to make sure you have the custom window opened: _Window -> Platform Builder_

There are three UI items here:
  * **Documentation button**: when clicked, it will open a browser page to this wiki.
  * **Material selector**: use this to add a default material to platforms yet to be created.
  * **Create New button**: when clicked, this will create a new platform GameObject in the scene view.


**Step 2:** Click the 'Create New' button. In the project hierarchy you should now see a new GameObject called _Platform_Container_

There are a few GameObjects here, which we will go over:
  * **Platform_Container**: use this to move and rotate the platform
   * **Platform**: the platform, with the mesh, renderer, collider.
     * **Section_1**: the first section in a platform. A section contains all the points that make the shape of the platform.
       * **Point_0**: the first point in a section. 


**Step 3:** Select the first point, called _Point_0_. In the scene view, you will just see the transform handle.


**Step 4:** With _Point_0_ selected, hit Ctrl + D to duplicate it. Now move the duplicate somewhere to the right. Continue duplicating points and moving them in a **counter-clockwise** direction. If you set a default material in the **material selector**, then you should start to see the shape.

**Step 5:** Minimize the points in GameObject _Section_1_ and select _Section_1_ in the hierarchy. Move your camera off to the side, as we are going to start duplicating sections and moving them out. With _Section_1_ selected, hit Ctrl + D and move out the duplicated section.

**Step 6:** From here you just continue duplicating sections and moving them where you see fit until you're happy with your platform. That's it!

When you are happy with your platform you can use the included strategy, Export Mesh, to export the mesh to .OBJ

When you click the _Export as .OBJ_ button, an OBJ will be generated and added to a folder called _meshes_.