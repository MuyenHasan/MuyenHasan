# Hi, I'm Md Muyen Hasan Parvez

Final-year CSE student at Gono Bishwabidyalay (Dhaka, Bangladesh), CGPA 3.70 / 4.00. I'm building a career in data and machine learning, with a focus on explainable AI for medical imaging, and I enjoy competitive programming.

**ICPC Asia Dhaka Regional Contest 2025: Honorable Mention**

## What I'm working on
- **Final-year team project, supervised by Dr. Tania Akter:** calibrated, explainable deep learning for infant Retinopathy of Prematurity (ROP) screening, with a 76-page report written in LaTeX. The code is private until the research is published.
  - Trained and compared five CNNs (MobileNetV2, EfficientNet-B0, ResNet50, DenseNet121, ConvNeXt-Tiny) on the public RIDIRP dataset (6,004 retinal images from 188 infants) and chose the final two-network ensemble on validation data only, never on test results
  - Used infant-level 5-fold cross-validation with bootstrap confidence intervals, and showed how a random image-level split inflates scores through data leakage
  - Calibrated the model with temperature scaling and tested the change in Expected Calibration Error with a paired infant-level test
  - Scored Grad-CAM heatmaps against expert ridge masks from a second dataset (HVDROPDB), with a chance level and untrained-network baselines
  - Compared image-only, birth-data-only and combined models, and reported honestly that the images added nothing measurable beyond birth data in this dataset
  - Built a Gradio decision-support demo that shows a calibrated probability and a heatmap, with an input check that refuses non-retinal photos
  - Followed the CLAIM 2024 checklist for reporting medical-imaging AI, and logged every deviation from the written analysis plan
  - Only 17 infants with ROP could be tested, so all results are labelled exploratory

## Featured projects
| Project | What it is |
|---|---|
| [Breast Cancer Recurrence Prediction](https://github.com/MuyenHasan/breast-cancer-recurrence-logistic-regression) | Logistic regression on 286 patients with a leakage-safe scikit-learn pipeline, class-imbalance handling, cross-validation and overfitting analysis. Python, scikit-learn, pandas |
| [BloodConnect](https://github.com/MuyenHasan/bloodconnect-final) | Responsive front-end prototype for a blood donor and request platform, with search, dashboard and admin screens. HTML, CSS, JavaScript |

## Skills
- **Data and machine learning:** Python, scikit-learn, pandas, NumPy, matplotlib, seaborn, Google Colab, Jupyter
- **Web:** HTML, CSS, JavaScript, Git and GitHub, GitHub Pages
- **Programming Language:** HTML, CSS, JavaScript, Git and GitHub, GitHub Pages
- **Problem solving:** Codeforces handle `Muyen_Hasan`

## Contact
- Email: muyen.parvez@gmail.com
- LinkedIn: [md-muyen-hasan-parvez](https://www.linkedin.com/in/md-muyen-hasan-parvez-9749aa315)
