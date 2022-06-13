Welcome to the VertiGO-Fluoroscopy-Registration wiki!

# What?
* The VertiGO Fluoroscopy registration framework was designed with the purpose to register intraoperative fluoroscopy images to a computed tomography volume. 

# How?
* Dimensional correspondence is achieved by digitally reconstructed radiograph generation and was based on an existing framework ([HipHop framework](https://github.com/fabio86d/HipHop_2D3Dregistration)).
* Semantic, i.e., artificial intelligence registration was deemed most suitable as fluoroscopy images of vestibular implantation can be considered highly abstract.
* Data enhancement, handling, loading, processing, and saving were automated and integrated where possible.

# Why?
* Vestibular implantation, and more specifically, an intralabyrinthine procedure is tedious and intraoperative imaging is sub-optimal ([10.1016/j.otc.2019.09.006](https://doi.org/10.1016/j.otc.2019.09.006)).
* The information that is available within the operating theatre can be considered difficult to extract by experienced surgical staff and radiologists.
* The determination of the location of the vestibular implant electrodes was considered a crucial step in enhancing the available information.

***
The framework was set up to operate in two phases:
* the preoperative stage that achieves dimensional correspondence
* the intraoperative stage that performs performs image comparison
This wiki will elaborate on the framework using this separation.