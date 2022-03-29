## MacOS Build:

List of things to install:

1. Install Xcode through Appstore and install the xcode command line tools
   1. See the macOS requirement part of homebrew:https://docs.brew.sh/Installation 
2. install Homebrew:https://brew.sh/
3. install the following dependencies through homebrew:
   1.  brew update
   2.  brew install gh cmake eigen glew pkgconfig freeglut opencv
   (If you see additional information after opencv installation, please follow them to register OpenCV symlink. )
   e.g.` brew link --overwrite opencv`
> Error: The `brew link` step did not complete successfully
> The formula built, but is not symlinked into /usr/local
> Could not symlink lib/python3.9/site-packages/cv2/__init__.py
> Target /usr/local/lib/python3.9/site-packages/cv2/__init__.py
> already exists. You may want to remove it:`
>   rm '/usr/local/lib/python3.9/site-packages/cv2/__init__.py'

>To force the link and overwrite all conflicting files:
>   brew link --overwrite opencv

> To list all files that would be deleted:
>   brew link --overwrite --dry-run opencv

4. Restart terminal
5. `git clone https://github.com/sjulier/Refactored_ORB_SLAM2.git`
6. `cd Refactored_ORB_SLAM2`
7. `./build.sh`