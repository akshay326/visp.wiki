# Whats ViSP?
ViSP standing for Visual Servoing Platform is a modular cross platform library that allows prototyping and developing applications using visual tracking and visual servoing technics at the heart of the researches done by Inria [Lagadic](http://team.inria.fr/lagadic) team. ViSP is able to compute control laws that can be applied to robotic systems. It provides a set of visual features that can be tracked using real time image processing or computer vision algorithms. ViSP provides also simulation capabilities. ViSP can be useful in robotics, computer vision, augmented reality and computer animation. Our [YouTube channel](https://www.youtube.com/user/VispTeam) gives an overview of the applications that could be tackled.

# About Me
Hi, I'm Akshay Sharma, junior undergraduate at Dept. of Mathematical Sciences, Indian Institute of Technology (B.H.U.) Varanasi. I'm primarily interested in developing Apps (mostly Android) with AR features, for which I used OpenCV. But the hefty app sizes and erroneous NDK code made me switch to ViSP - its open sourced, lightweight and has many inbuilt tracking and detection features. You can find my project [proposal here](https://github.com/AKS1996/GSOC-Prep/blob/master/Proposal/Proposal.pdf).

# About the GSoC Project
ViSP is already packaged for iOS. Community is asking a version for Android. The objective of this project is to propose to the community a SDK for Android and a set of tutorials for beginners. **Expected results:**
+ Create the set of tools and scripts to build ViSP for Android from source code (CMake toolchain file, python script to build the SDK...)
+ Adapt existing ViSP source code to be as much as possible compatible with Android
+ Basic set of tutorials: How to build ViSP Android SDK from source code? How to generate the `visp_java` on desktops? Simple `vpApriltag` detection demo on Android phones

![Work Submission Summary](https://drive.google.com/a/itbhu.ac.in/uc?authuser=0&id=1FuvB-PFUHeI1cmR8aU9TSnvBgpZXdbFJ&export=download)
  
[Click here](https://github.com/lagadic/visp/commits?author=AKS1996) for a complete list of commits.

# Summary of the final work product
I created a whole new repository named [GSoC-Prep](https://github.com/AKS1996/GSOC-Prep) for fiddling with ViSP project and to learn Java and basics of Android NDK during the first part of GSoC.

The majority of the work are contained in these pull-requests:
+ #307 Porting ViSP to android
+ #323 Building visp_java module 
+ #392 Creating a GUI module
+ #394 Wrapping imgproc module 
+ #396 Wrap detection module 
+ #404 Build Android SDK 

There are many other smaller PR's. You can get the complete [list here](https://github.com/lagadic/visp/pulls?q=is%3Apr+author%3AAKS1996+is%3Aclosed).

Alongside the project, I wrote a few blogs. They can be found [here](http://www.imakshay.com/markdown/?id=posts/GSoC%20first%20few%20Weeks.md), [here](http://www.imakshay.com/markdown/?id=posts/Getting%20Started%20with%20GSoC.md) and [here](http://www.imakshay.com/markdown/?id=posts/GSoC%20Week%203.md).

# Tutorials
+ [Building Java Module](http://visp-doc.inria.fr/doxygen/visp-daily/tutorial-install-java.html) - This tutorial will guide you to build `visp_java` module and allied libraries that may be used on standalone desktops(running Linux, Mac or Windows).
+ [First Java Application](http://visp-doc.inria.fr/doxygen/visp-daily/tutorial-java-started.html) - This tutorial will guide you to create a sample ViSP Java application, as an Eclipse project, demonstrating basic ViSP methods and simple Java AWT GUI.
+ [Building ViSP Android SDK](http://visp-doc.inria.fr/doxygen/visp-daily/tutorial-create-android-sdk.html) - This tutorial will guide you to create the Android SDK(and engine apks) which is used to create Android apps supporting ViSP functionalities. The SDK is compatible with all major Android architectures(`x86`, `x86_64`, `armeabi-v7a`, and `arm64-v8a`)
+ [First Android App with ViSP](http://visp-doc.inria.fr/doxygen/visp-daily/tutorial-android-getting-started.html) - This tutorial will guide you to create a sample Android app for realtime AprilTag Detection.

# Room for further improvement
+ Unit Testing - `visp_java` module and `android` platform are missing CI tests. We need to include pure tests(Java only) and android specific tests for different modules, and host platforms.
+ Implementing more samples - I see room for more android apps and Eclipse projects, demonstrating groups of ViSP modules, to cater a versatile audience.
+ Speed Optimization - Although its not included in my proposal, yet I believe that the project won't be worth a shot if tag detection and image manipulation isn't fast enough. Given the limited resources on Android devices, developing and improving the algorithms is worth the effort.

# Acknowledgements
I would like to thank my mentors
+ Fabien Spindler (@fspindle)
+ Souriya Trinh (@s-trinh)  

Despite the timezone difference, they always have been there to clear my doubts and provide suggestions. They often found and rectified lots of the initial bugs, and frequently provided the necessary information to fix these errors.  
I would like thank whole GSoC team, who arranged the program so that students can undertake projects throughout the summer months and have a wonderful experience.