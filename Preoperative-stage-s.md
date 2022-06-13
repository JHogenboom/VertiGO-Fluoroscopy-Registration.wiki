# General information
* The preoperative stage focuses on achieving dimensional correspondence to the fluoroscopy image by digitally reconstructed radiograph generation (DRR).
* The algorithm used for DRR generation uses GPU-accelerated (using CUDA) ray-tracing ([Siddon-Jacobs](http://hdl.handle.net/1854/LU-281913)) and was implemented by Fabio D'Isidoro ([HipHop registration](https://github.com/fabio86d/HipHop_2D3Dregistration)).
* The volume is loaded using the Insight Toolkit ([ITK](https://itk.org)) and uses HipHop's RigidMotion module to handle volume displacement
* The VertiGO Fluoroscopy Registration framework aimed to generate a landscape of DRRs using set domain parameters.

The workings of the preoperative stage will be addressed per task present in the graphical overview.

The project is required to contain a patient directory in the shape as defined in the [example data](https://github.com/JHogenboom/VertiGO-Fluoroscopy-Registration/tree/main/ExampleData).

# Graphical overview
![Preoperative phase](https://user-images.githubusercontent.com/106407313/173340761-6c1dfc09-828a-4797-aeba-b48b6bdbd11f.svg)

# Initialise framework
* The initialisation passes all necessary information from the [configuration file](https://github.com/JHogenboom/VertiGO-Fluoroscopy-Registration/blob/df837159f747e0c51a41c04f3fae9a1a8758bcbd/Scripts/RegisterImage.py) to the [core module](https://github.com/JHogenboom/VertiGO-Fluoroscopy-Registration/blob/df837159f747e0c51a41c04f3fae9a1a8758bcbd/Scripts/VertiGOCore.py) and initialises the necessary global variables.  
* It creates all the necessary output folders within the patient directory.

# Initialise projector
* Loads the specified volume using ITK.
* Initialises the ITK threshold filter and applies a threshold on the volume directly after loading.
* Generates a projector and siddon object of the volume within the [ITK](https://itk.org) space.

# Compute initial pose
* Uses the rotation matrix supplied in the [pose folder](https://github.com/JHogenboom/VertiGO-Fluoroscopy-Registration/tree/main/Scripts/necessities/pose).
* The file should be align with the trialname and model name and should be formatted as 'TrialName_3DModel_initial_pose.csv'
* The vertigo_left_ear_initial_pose.csv is an example of the pose used during the development of the framework and positioned the scan in an upright position whilst the left side (from the volume's perspective) is facing the projector.
* The orientation parameters that correspond to this are rotation x = 0, y = -90, z = 90 and translation x = 15, y = -25, and z = 253
* The layout of the rotation matrix is as follows:

![image](https://user-images.githubusercontent.com/106407313/173347604-6d8176b6-afbf-44ae-8f3e-2868c5dc80d5.png)
* The rotation matrix uses Euler angles and is computed as follows:

![image](https://user-images.githubusercontent.com/106407313/173347828-c9358e3c-3652-405d-a9fb-4d9067ee91a2.png)

# Compute landscape
* Computes the orientation parameters (i.e., rotation and translation x,y, and z) using the defined offset of the initial pose.
* The offset is defined by _width_ in the domain parameters found in the [configuration file](https://github.com/JHogenboom/VertiGO-Fluoroscopy-Registration/blob/df837159f747e0c51a41c04f3fae9a1a8758bcbd/Scripts/RegisterImage.py).
* The number of samples taken within the _width_ defines the orientation change per sample and is defined in by _NSamples_ in the domain parameters.
* The total number of DRRs that will be generated is the defined number of samples plus the DRR at the centre. 
* If the width and number of samples is larger than one in multiple planes, the sum of the number of samples and the centre is multiplied per plane.

_For example, if the width and number of samples is set to 10 for both rotation x and y, for each axis the total number of DRRs would be 11, however, to have a complete landscape for both planes the total number of DRRs is 11 multiplied by 11, producing 121 DRRs in total_.

# Generate DRRs
* Generates a DRR for each orientation parameter present within the landscape.

# Save DRRs
* The DRRs are saved [within the patient specific directory](https://github.com/JHogenboom/VertiGO-Fluoroscopy-Registration/tree/main/ExampleData/Patient_alpha/digitally_reconstructed_radiographs%20(output)) for later intraoperative use.
* The image can be filtered, e.g., an inverse filter, feature enhancement filters using [ITK](https://itk.org), as specified by the ImageFilter in the [configuration file](https://github.com/JHogenboom/VertiGO-FluoroscopyRegistration/blob/df837159f747e0c51a41c04f3fae9a1a8758bcbd/Scripts/RegisterImage.py)
* The images are saved using [ITK](https://itk.org).

# Save information
* The path and filename of each DRR is saved accompanied by the corresponding orientation parameters ([as described in the example output data](https://github.com/JHogenboom/VertiGO-Fluoroscopy-Registration/tree/main/ExampleData/Patient_alpha/analyses%20(output))).