If you have correctly installed RTProfileSelector and configured RawTherapee, you can now proceed to creating your own rules.

Rules are defined in a file named **RTProfileSelectorRules.ini**. RTProfileSelectorRules.ini is a simple INI-style file where each section must be named for one of your custom profiles, and the entries are the Exif keys and respective values which you want to match the particular profile.

There can be as many sections in **RTProfileSelectorRules.ini** as you wish, and you can have more than one section with the same name, but with a different set of Exif fields (that is, different rules), if you want to set up the same profile for use with different cameras, or for a different combination of Exif fields.

There can be as many fields in a single rule section as you wish. If there are different rules which match a particular image file, RTPS will pick up the most restrictive one, that is, the one with the greater number of 
filtering fields. 

***

### Creating a rule

The principle is simple: 
* You enable RTPS's "view Exif info" mode 
* Run RPTS (from within RawTherapee) an a photo for which you want to create a rule, that is, automatically assign a profile based on Exif information
* Look for any Exif keys that might be useful for the rule you want to create
* Create a rule in RPPS's rule file, associating a given custom profile to a set of Exif keys and values, so that any of your photos whose Exif matches the same criterion will be assigned the same processing profile

Let's go through all this one step at a time. To better follow this part of the tutorial, I suggest you use the [sample photo](https://github.com/marcapelini/RTProfileSelector/blob/master/samples/P1090268.RW2) which I have provided in the project's "samples" folder. Though nothing of artistic value, it was taken with my Panasonic GM1 set to monochrome, and that's the base for the rule we will be creating.

***

* In RTPSs installation folder, open the file **RTProfileSelector.ini** with a text editor and enable the **ViewExifKeys** entry (be sure to save it before next step). Note: you only need this to have access to the Exif fields for the particular image you want to create the rule for, so you will probably want to **disable** it again once you're done with creating the rule.  
![](images/rtps_viewexif.png)

***

* Open the **provided sample** RAW file with RawTherapee.  If everything went right, a text editor window should open with the contents of a text file containing the Exif keys and values extracted from the photo:

![](images/exif_fields.png)

***

* Each camera model, even from the same maker, will mark differently photos taken in their monochrome/B&W modes.  So for our rule we need to locate the "**Camera Model Name**" and some other key that might convey the information that the picture was taken in B&W. In the case of the GM1, this proved to be the "**Photo Style**" key. Since we want photos from this camera and just like this one to be shown in black and white in RT, here we have our rule in the **RTProfileSelectorRules.ini** file:

![](images/rules_ini.png)

***

Of course, our rule will only work if we have a matching profile, but chances are you don't have one named "Generic BW", so in the steps above you must have seen the colour version of the sample photo. So, let's now go through the process of making the custom profile needed for the rule we've just created:

* Open the provided RAW file and manually assign one of the bundled BW profiles:

![](images/br_prof_sel.png)

* Now click the "**Save current profile**" button and name it _exactly _"**Generic BW.pp3**" (for the purpose of this exercise):

![](images/br_prof_save.png)

***

Now that you have a "**Generic BW**" custom profile, we can check that our rule is working.

* Clear the BW profile that we have manually assigned. Right-click on the image thumbnail and select "Processing profile operations|Clear":

![](images/clear_profile.png)

* The photo should be shown in colour once again:

![](images/colour_version.png)

* Now you can force RTPS run on the image again, by right-clicking on the thumbnail and selecting "Processing profile operations|Custom Profile Builder":

![](images/call_rtps.png)

Voilà! It should be B&W again.

![](images/bw_version.png)

If you really want to make sure our rule is working, you may close RawTherapee, delete the sidecar **P1090268.RW2.pp3** file from the folder, run RT once again and see that the image opens in black and white.

***

Previous page: [[Integrating with RawTherapee|Integrating-with-RawTherapee]]

Next page: [[Creating your own lens distortion profiles|Lens-correction-profiles]]