Eye Picker is a simple GUI tool writen in wxPython that provides a way to select landmark locations in images and saves the results to a comma separated file (CSV).  

This was originally written because I could not find any good free tools for this task.  The tool is a simple one window GUI that lets the user view and select landmark locations for a directory full of images.  This is a common problem in face recognition which often requires left and right eye coordinates for each face.  

The tool is very general.   It will try to read any image with these extensions (case insensitive): PGM, PPM, BMP, JPG , JPEG, GIF, PNG, TIF,  TIFF, or PGM.  There is no limit to the number of points that can be selected.  The source code is also avalible in the [[Download | pyvision distribution]] so this tool can be modified to read other image formats or more complex directory structures.

* [Download Eye Picker](http://sourceforge.net/project/showfiles.php?group_id=221814&package_id=320278) (Mac OS X / Windows)
* **Cross platform source code is available with the pyvision distribution or go directly to the source file: [EyePicker.py](http://pyvision.svn.sourceforge.net/svnroot/pyvision/trunk/src/pyvision/gui/EyePicker.py) (requires wxPython).**

[[Image:EyeSelectorScreenShot.jpg|center]]

## Similar Tools

* [Viper GT](http://viper-toolkit.sourceforge.net) - This is a java ground truth annotation tool from the Language and Media Processing Laboratory at University of Maryland.  It annotates videos or directories of images with points, bounding boxes and oriented rectangles, ellipses, and polygons and circles.  Annotations are saved as xml files.  Viper also includes a performance evaluation tool.

* [MFA](http://www.comp.hkbu.edu.hk/~wwzou/download.html) - A manual face alignment tool from Zou Wilman.  The tool is used to select landmark points in JPEG images.  The capabilities are probably available similar to Eye Picker.  (Windows only)

* [Image Region Labeling](http://www.mathworks.com/matlabcentral/fileexchange/21871-image-region-labeling-software) - A matlab tool for labeling image regions.

* [LabelMe](http://labelme.csail.mit.edu) - A website that allows anyone to upload images and manually segment and label object.  The website is also an open image database and allows the labeled images to be downloaded for research purposes.

* [Human Annotation Tool](http://www.eecs.berkeley.edu/~lbourdev/hat) - Tool from Berkeley that is specifically for annotating the pose of humans.

* [Wasm](http://www.milbo.users.sonic.net/stasm/download.html) - A active shape model training tool for use with the Stasm active shape model software.


''If you would like to add another image annotation tool to this list please post details to the [PyVision Group](http://groups.google.com/group/pyvision).''


## Using Eye Picker

1. After opening the application you will be asked to select a directory containing images.  Select the appropriate directory and click **Open**.
2. The main window will open with a list of images in the left panel.
3. Click one of the image names to open that image in the right panel.
4. Adding points to the image:  
  * **Adding a point:** click on the image.
  * **Move or adjust a point:** drag an existing point to a new location. 
  * **Clear the points and restart:** reload the image (selecting another image and then the current image) and then and then click anywhere that is **not** currently a selected point
5. Save the locations to a CSV file by selecting **Save** from the **File** menu.

**The keyboard can be used to scroll through images by pressing the "up" and "down" arrows.**


## Facial Landmark Datasets 
This tool is FREE for all to use, however if you like the tool please consider donating your data for others to use.  Collecting facial landmark data is often a difficult and labor intensive tasks.  Here I have a short list of landmark data that I have collected myself or I found on the net.  If you know of any related data that this list is missing, please post a message to the [PyVision Google Group](http://groups.google.com/group/pyvision) or otherwise let me know.

| Face Dataset | Num. Images | Num. Landmarks | Notes | Credit |
| --- | --- | --- | --- | --- |
| [FERET](http://www.itl.nist.gov/iad/humanid/feret/) | 150 | 25 | Included With the [CSU Eval System](http://www.cs.colostate.edu/evalfacerec/algorithms5.html) | [David Bolme](http://sites.google.com/site/dbolme/) |
| [CMU PIE (Expression)](http://www.ri.cmu.edu/research_project_detail.html?project_id=418&menu_id=261) | 75 | 20 | Included with pyvision.  Get the file [here](https://pyvision.svn.sourceforge.net/svnroot/pyvision/trunk/src/pyvision/analysis/FaceAnalysis/data/pie_expression_points.csv) | [David Bolme](http://sites.google.com/site/dbolme/) |
| [FRGC](http://sourceforge.net/projects/pyvision/files/Supporting%20Data/frgc_multipoints_1.00.zip/download) | 1000 | 13 | 500 Controlled and 500 Uncontrolled plus 100 annotations (including BioID) by a second person for use as control data. | [David Bolme](http://sites.google.com/site/dbolme/) |
| [BioID](https://support.bioid.com/downloads/facedb/index.php) | 1521 | 20 | Included with the database | ??? |
| [IMM face database](http://www2.imm.dtu.dk/~aam/) | 240| 58| | Mikkel B. Stegmann |
| [MUCT](http://www.milbo.org/muct/index.html) | 3755 | 76 | Provide more diversity of lighting, age, and ethnicity | [Stephen Milborrow](http://www.milbo.users.sonic.net/index.html) |
| [CMU PIE](http://www.ri.cmu.edu/research_project_detail.html?project_id=418&menu_id=261), [AU Coded ](http://vasc.ri.cmu.edu/idb/html/face/facial_expression/index.html), [AR](http://cobweb.ecn.purdue.edu/~aleix/aleix_face_DB.html) | 3805+ | 3 (Eyes and Nose) | [Face Labels (http://ralphgross.com/FaceLabels) | Ralph Gross  |
| [XM2VT](http://www-prima.inrialpes.fr/FGnet/data/07-XM2VTS/xm2vts_markup.html) | 2360 | 68 |  | ??? |
| [Bosphorus](http://bosphorus.ee.boun.edu.tr/Home.aspx) | 4666 | 24 | 3D Scans | Savran & Sankur |
| [Multiple Datasets](http://www-prima.inrialpes.fr/FGnet/html/benchmarks.html) | * | * | Annotations for BioID, AR, and XM2VTS | FGNet |
| [LFW](http://lda.tsu.tula.ru/FD/lfw_eyes.zip) | 13233 | 2 | Eye Coordinates for [http://vis-www.cs.umass.edu/lfw/ Labeled Faces in the Wild] [thread](http://groups.google.com/group/face-rec/browse_thread/thread/64e68dbb4c28a6d0?hl=en) | Nikolay Degtyarev
| [Annotated Facial Landmarks in the Wild](http://lrs.icg.tugraz.at/research/aflw/) | 25000 | 21 | A large collection of annotated Flickr covering a variety of  pose, expression, ethnicity, age, and gender. | Graz University |

This is an interesting overview of [skull anatomy](http://www.face-and-emotion.com/dataface/anatomy/landmarks.jsp).