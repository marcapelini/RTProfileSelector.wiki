**RTProfileSelector** is a [RawTherapee](http://rawtherapee.com/) plugin that automatically selects _custom processing profiles_ (".pp3" files, you can think of them a RawTherapee's presets) based on user-defined rules. The rules are sets of Exif fields and values which are matched against the actual values extracted from the raw files the first time they are opened in RawTherapee.  

A few things you can automate in RawTherapee through RTProfileSelector:
* Assign your own custom processing profiles to approximatelly match your camera settings (such as "monochrome"/"black & white", "vivid colour", "film modes", etc.)
* Set noise reduction parameters in RawTherapee according to camera model and ISO value
* Assign lens correction profiles (LCP) based on the lens and camera model used

The idea is that you can create your own presets, and then have RawTherapee use them automatically based on any combination of Exif fields (i.e. "rules") which you see fit!

***

Some quick tutorials to help you install, configure and use _RTProfileSelector_
* [[Installation|Installing-RTProfileSelector]]
* [[Integrating with RawTherapee|Integrating-with-RawTherapee]]
* [[Creating rules|Creating-Rules]]
* [[Partial profile rules|Partial-Profile-Rules]]
* [[ISO Profiles|ISO-profiles]]
* [[Creating your own lens distortion profiles|Lens-correction-profiles]]
