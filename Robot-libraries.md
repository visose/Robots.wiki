### Install an online library
1. Place a `Load robot system` component in the Grasshopper canvas.
2. Click on the `Libraries` button.
3. On the opening window select a library from the list.
4. Click the `Install` button.
   > The cached copy of an installed library is not placed in the same location as local libraries.

> If the library shows as `Local override`, it means that a library with the same name exists in your local documents folder, and will ignore the online version. To use the online version, delete the `XML` and `3DM` files from the local library path (see below for the location). 

### Install a local library

1. Download at least one pair of `XML` and `3DM` files from the [libraries branch](https://github.com/visose/robots/tree/libraries). 
   > You can install multiple libraries.
1. Place them inside a folder named `Robots` under the OS's `Documents` folder.
   > In Windows the path will look like `C:\Users\userName\Documents\Robots\RobotLibrary.xml`.<br/>
   > In Mac the path will look like `HD/Users/userName/Robots/RobotLibrary.xml`.
1. The robots from the library should appear in a **value list** when you place a `Load Robot System` component.

[Here](https://github.com/visose/robots/tree/libraries) is a list of robot cell libraries with the configuration parameters of the workshop they belong to. If your workshop is not listed below, you can download any of these and modify them to create your own, or you post a message in the discussion section for help.

### Editing an online library

1. Follow the instructions above to install the online library as a local library.
   > The installed version will be ignored if there is a local library with the same name.
2. Make the changes necessary on the `XML` using a text editor or the `3DM` using Rhino.

### Publishing an online library
1. Create or update a library locally as mentioned above.
2. Clone the `libraries` branch of the Robots repo.
3. Copy the library `XML` and `3DM` files from the `Documents\Robots` folder to your repo folder.
4. Commit and create a pull request targeting the `libraries` branch with the new files or changes.