### Required:
Install/Extract all of the following:
* Visual C++ 2010 Express: https://app.vssps.visualstudio.com/profile/review?download=true&family=VisualStudioCExpress&release=VisualStudio2010 (2010's Toolchain is required due to Havok 2010 2.0 SDK only having binaries up to 2008).
* Havok SDKs for Programmers (2010.2.0, VS2008) Free Trial License for Non-Commercial use: https://software.intel.com/sites/havok/en/ (Alternative Mirror of the Free version: *todo*)
* FBX SDK 2015.1: http://usa.autodesk.com/adsk/servlet/pc/item?siteID=123112&id=10775847 (FBX SDK 2015.1 VS2010 or newer)
* Ogre3D 1.9 SDK: http://sourceforge.net/projects/ogre/files/ogre/1.9/1.9/OgreSDK_vc10_v1-9-0.exe/download

### Instructions:
If you haven't already done so, clone the repository by installing the git windows command line tools, and running the next command:
* git clone https://github.com/DarioSamo/libgens-sonicglvl

There's already a solution file configured to build with the above tools, all you need to do is set up the dependencies on the right directory. 
* Copy the contents of the **FBX SDK** to */depends/fbxsdk/*
* Copy the contents of the **Ogre3D SDK** to */depends/ogre/*
* Copy the contents of the **Havok SDK** to */depends/hk2010_2_0_r1/*
* Open **/src/libgens-sonicglvl.sln** in *Visual C++ 2010 Express*.
* Switch to **Release | Win32** Configuration. (Debug not configured yet)
* "Build > Build Solution" or "Build > Rebuild Solution".

### Results:
If built correctly the resulting executable files should be in the **/bin** folder.