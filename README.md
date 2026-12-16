# Hi, I'm Md Muyen Hasan Parvez

Final-year CSE student at Gono Bishwabidyalay (Dhaka, Bangladesh), CGPA 3.70 / 4.00. I'm building a career in data and machine learning, with a focus on explainable AI for medical imaging, and I enjoy competitive programming.

**ICPC Asia Dhaka Regional Contest 2025: Honorable Mention**

## What I'm working on
- **Final-year team project, supervised by Dr. Tania Akter:** calibrated, explainable AI for infant Retinopathy of Prematurity (ROP) screening. The code is private until the research is published.
  - Trained and ensembled MobileNetV2 and EfficientNet-B0 on the public RIDIRP dataset (6,004 retinal images from 188 infants)
  - Used infant-level 5-fold cross-validation, found a train/test split problem before training, and showed how a random image-level split inflates scores through data leakage
  - Applied temperature scaling and measured Expected Calibration Error to check that the model's confidence can be trusted
  - Scored Grad-CAM heatmaps against expert-drawn anatomical masks (HVDROPDB) to test whether the explanations point at the right structures
  - Tested whether images add anything beyond birth data (gestational age and birth weight), and reported the result honestly with confidence intervals
  - Only 18 infants have active ROP in the data, so results are reported as exploratory with wide uncertainty

## Featured projects
| Project | What it is |
|---|---|
| [Breast Cancer Recurrence Prediction](https://github.com/MuyenHasan/breast-cancer-recurrence-logistic-regression) | Logistic regression on 286 patients with a leakage-safe scikit-learn pipeline, class-imbalance handling, cross-validation and overfitting analysis. Python, scikit-learn, pandas |
| [BloodConnect](https://github.com/MuyenHasan/bloodconnect-final) | Responsive front-end prototype for a blood donor and request platform, with search, dashboard and admin screens. HTML, CSS, JavaScript |

## Skills
- **Data and machine learning:** Python, scikit-learn, pandas, NumPy, matplotlib, seaborn, Google Colab, Jupyter
- **Web:** HTML, CSS, JavaScript, Git and GitHub, GitHub Pages
- **Problem solving:** Codeforces handle `Muyen_Hasan`

## Contact
- Email: muyen.parvez@gmail.com
- LinkedIn: [md-muyen-hasan-parvez](https://www.linkedin.com/in/md-muyen-hasan-parvez-9749aa315)
