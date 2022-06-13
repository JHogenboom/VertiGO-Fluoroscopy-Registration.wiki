# General information
* The preoperative stage focuses on achieving dimensional correspondence to the fluoroscopy image by digitally reconstructed radiograph generation (DRR).
* The algorithm used for DRR generation uses GPU-accelerated (using CUDA) ray-tracing ([Siddon-Jacobs](http://hdl.handle.net/1854/LU-281913)) and was implemented by Fabio D'Isidoro ([HipHop registration](https://github.com/fabio86d/HipHop_2D3Dregistration)).
* The volume is loaded using the Insight Toolkit ([ITK](https://itk.org)) and uses HipHop's RigidMotion module to handle volume displacement
* The VertiGO Fluoroscopy Registration framework aimed to generate a landscape of DRRs using set domain parameters.

The workings of the preoperative stage will be addressed per task present in the graphical overview.

# Graphical overview
![Preoperative phase](https://user-images.githubusercontent.com/106407313/173340761-6c1dfc09-828a-4797-aeba-b48b6bdbd11f.svg)

