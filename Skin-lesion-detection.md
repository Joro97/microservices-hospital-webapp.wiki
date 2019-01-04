# Purpose

This is a Deep Learning Python based micro service that allows a registered doctor to classify an image
of a skin lesion with **90% accuracy**. This could be used as a second opinion by a doctor if he is not sure in
his diagnosis.

# Implementation

The service is a convolutional neural network with a MobileNet architecture.
Slight modifications are made to the architecture to adjust it for our use case.

# Projects

## Training project

This project takes care of data preparation. (Loading, augmentation, etc)
It also contains a notebook that can be used to train the model in Google Colab on free GPU.
The notebook has a template for cloning the repo from github, downloading the dataset from 
Google Drive and saving the trained model to Google Drive.

## Service that exposes the trained model to the hospital application.
This service exposes an endpoint to which a lesion image could be sent and classified.
The service is also integrated with the internal oauth micro service. It validates the JWT token and makes
sure that the user is a doctor before proceeding.

The UI consumes the endpoint and hides the auth details from the doctor user.

# Dataset
https://www.kaggle.com/kmader/skin-cancer-mnist-ham10000

## Classification

The classification service will return the most probable class of the lesion with a certainty percentage.
There are 7 possible class outputs from the algorithm:

### nv
Melanocytic nevi are benign neoplasms of melanocytes and appear in a myriad of variants, which all are included in our series. The variants may differ significantly from a dermatoscopic point of view.
[6705 images]

### mel
Melanoma is a malignant neoplasm derived from melanocytes that may appear in different variants. If excised in an early stage it can be cured by simple surgical excision. Melanomas can be invasive or non-invasive (in situ). We included all variants of melanoma including melanoma in situ, but did exclude non-pigmented, subungual, ocular or mucosal melanoma.
[1113 images]

### bkl
"Benign keratosis" is a generic class that includes seborrheic ker- atoses ("senile wart"), solar lentigo - which can be regarded a flat variant of seborrheic keratosis - and lichen-planus like keratoses (LPLK), which corresponds to a seborrheic keratosis or a solar lentigo with inflammation and regression [22]. The three subgroups may look different dermatoscop- ically, but we grouped them together because they are similar biologically and often reported under the same generic term histopathologically. From a dermatoscopic view, lichen planus-like keratoses are especially challeng- ing because they can show morphologic features mimicking melanoma [23] and are often biopsied or excised for diagnostic reasons.
[1099 images]

### bcc
Basal cell carcinoma is a common variant of epithelial skin cancer that rarely metastasizes but grows destructively if untreated. It appears in different morphologic variants (flat, nodular, pigmented, cystic, etc) [21], which are all included in this set.
[514 images]

### akiec
Actinic Keratoses (Solar Keratoses) and intraepithelial Carcinoma (Bowen’s disease) are common non-invasive, variants of squamous cell car- cinoma that can be treated locally without surgery. Some authors regard them as precursors of squamous cell carcinomas and not as actual carci- nomas. There is, however, agreement that these lesions may progress to invasive squamous cell carcinoma - which is usually not pigmented. Both neoplasms commonly show surface scaling and commonly are devoid of pigment. Actinic keratoses are more common on the face and Bowen’s disease is more common on other body sites. Because both types are in- duced by UV-light the surrounding skin is usually typified by severe sun damaged except in cases of Bowen’s disease that are caused by human papilloma virus infection and not by UV. Pigmented variants exists for Bowen’s disease [19] and for actinic keratoses [20]. Both are included in this set.
[327 images]

### vasc
Vascular skin lesions in the dataset range from cherry angiomas to angiokeratomas [25] and pyogenic granulomas [26]. Hemorrhage is also included in this category.
[142 images]

### df
Dermatofibroma is a benign skin lesion regarded as either a benign proliferation or an inflammatory reaction to minimal trauma. It is brown often showing a central zone of fibrosis dermatoscopically [24].
[115 images]### 