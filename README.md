# Oral Medicine AI Datasets

A curated, research-focused catalogue of public datasets for artificial intelligence in oral medicine, oral pathology, oral cancer, oral potentially malignant disorders (OPMDs), clinical photography, cytology, histopathology, CBCT and multimodal oral-health records.

> This repository contains **metadata and links only**. It does not redistribute clinical images or patient data. Researchers must follow each source dataset's licence, ethics approval and data-use conditions.

## Why this catalogue is different

- Identifies original datasets versus augmented or repackaged copies.
- Records patient counts separately from image counts.
- Prioritizes patient/case identifiers for leakage-free splitting.
- Highlights external-validation readiness.
- Documents access and metadata limitations.
- Suggests publishable research uses rather than only listing downloads.

The machine-readable catalogue is in [`datasets.csv`](datasets.csv). It currently tracks **33 resources**, including core oral-specific datasets, adjacent head-and-neck multimodal cohorts, evolving repositories, and derivative resources that require provenance caution.

## Recommended datasets by research task

| Research task | Recommended datasets | Key opportunity |
|---|---|---|
| Egyptian multicentre OSCC histopathology | Alexandria OSCC + SinaiU-OMP | Patient-level development followed by cross-centre external validation |
| OSCC prognosis | Multi-OSCC | Recurrence, lymph-node metastasis and histological-risk prediction |
| Smartphone OPMD/cancer referral | MeMoSA + SMART-OM + BMIOCD + PhotoMOCI | Geographic external validation and uncertainty-aware triage |
| Oral mucosal lesion segmentation | OralTriD | Patient-grouped external validation across devices and countries |
| Oral-ulcer segmentation and triage | Autooral + PhotoMOCI | Patient-grouped external validation of cancerous-versus-benign ulcer referral across countries |
| Periodontal photographic screening | MIO | Cross-device external validation and calibrated referral triage |
| Normal oral mucosa and anomaly detection | CODE Oral Mucosa | Participant-held-out normative feature learning; external testing on another cohort |
| Explainability and shortcut auditing | COLLECT | Base-image-grouped counterfactual testing of concept sensitivity, uncertainty and anatomical shortcuts |
| Oral cytology | Multicentre Oral Cytology | Nucleus detection, slide classification and stain-domain generalization |
| Odontogenic lesions | DOLCHID | CBCT segmentation and pathology-informed diagnosis |
| Multimodal dental AI | COde | Longitudinal vision-language modelling and patient-level leakage analysis |
| Dysplasia and OPMD histopathology | NDB-UFES + IISc OPMD WSI | Case-level dysplasia grading and progression-risk research |
| Tumour segmentation | OCDC | WSI-held-out OSCC tumour segmentation |
| Tumour–nerve and PNI segmentation | TIPHE | External validation of spatial innervation phenotypes and PNI-aware prognosis |
| Multimodal cancer prognosis | TCGA-HNSC + CPTAC-HNSCC + HANCOCK | Oral-subsite-filtered external validation and survival modelling |

## Current priority project

### Egyptian multicentre OSCC histopathology AI

1. Develop on the Alexandria dataset using strict patient-level splitting.
2. Evaluate the common OSCC/normal task on SinaiU-OMP only after checking case grouping and duplicates.
3. Add an independent MSA/Cairo University cohort as the locked external test.
4. Compare single- and dual-magnification models, pathology-foundation embeddings, calibration and uncertainty-based abstention.

Recommended title:

> **External multicentre validation of an uncertainty-aware dual-magnification foundation model for oral squamous cell carcinoma histopathology in Egypt**

## Dataset catalogue

### Oral mucosal clinical photography

- **Autooral** — 420 cropped clinical photographs from 80 patients at the Affiliated Stomatological Hospital of Nanjing Medical University, collected during 2010–2023. It covers cancerous, traumatic and aphthous ulcer subtypes, with pixel-level lesion masks and classification labels reviewed by three experienced dentists. The paper reports ages 7–84 years, a 3:2 male-to-female ratio and a patient-level 70/10/20 split, but persistent patient identifiers in the public archive require verification before reuse. This is original single-centre Chinese clinical data rather than a Kaggle repackaging. The repository's MIT licence applies to code; a separate dataset licence is not stated. [Dataset](https://drive.google.com/file/d/1n29L25N4H0XFfyWxle95PqS6lyQwNv64/view?usp=sharing) · [Paper](https://doi.org/10.1038/s41598-024-69125-9) · [Code](https://github.com/wurenkai/HF-UNet-and-Autooral-dataset)
- **OralTriD** — 808 original high-resolution clinical photographs from 350 patients at two Shanghai hospitals: 293 oral lichen planus, 288 oral leukoplakia and 227 benign-ulcer images. Three oral-medicine specialists supplied diagnostic labels and pixel-level masks. The primary Zenodo release is CC BY 4.0; an unmodified KHDP mirror became available on 26 October 2026. The paper reports age, sex and anatomical-site distributions, but public row-level metadata and patient grouping identifiers need audit because each patient contributed 1–6 images. [Dataset](https://doi.org/10.5281/zenodo.15702341) · [Paper](https://doi.org/10.1016/j.identj.2026.109486) · [Code](https://github.com/ChengBW34/OralTriD) · [Mirror](https://khdp.net/database/data-search-detail/oral-diseases-segmentation-images)
- **BMIOCD** — 800 original oral-cavity photographs (330 cancer, 470 non-cancer) from four Bangladeshi institutions; released 29 September 2026 under CC BY 4.0. Patient counts, identifiers, per-image centre labels and bounding boxes are unverified; confirm these before patient- or institution-held-out testing. Possible overlap with the related 2024 study remains unresolved. [Dataset](https://doi.org/10.17632/x4rkbb9zbk.1) · [Related paper](https://ieeexplore.ieee.org/document/10499560)
- **CODE Oral Mucosa** — 5,566 quality-assured smartphone images from 704 participants at a Tamil Nadu spoke centre (5,386 normative; 163 variations from normal; 10 OPMD; 7 OSCC). Anonymized participant and centre IDs link images, polygon JSON annotations and clinical metadata. Figshare version 5 was available by April 2026; the data descriptor appeared 19 September 2026. This is an **original cohort independent of SMART-OM**, although both use the SMITA protocol; verify participant overlap before pooling. Best suited to normal-anatomy learning and anomaly detection, not cancer diagnostic accuracy. [Dataset](https://doi.org/10.6084/m9.figshare.30550889.v5) · [Paper](https://doi.org/10.1016/j.dib.2026.113270)
- **PhotoMOCI** — 700 high-resolution clinical photographs from 700 participants at the Oral Medicine Unit of P. Giaccone University Hospital, Palermo, Italy, with 730 lesions across aphthous, traumatic and neoplastic classes. Histopathology-grounded labels and clinician-reviewed COCO polygons support classification, detection and segmentation. One image per patient makes the official 490/105/105 split patient-separated by design. Age and sex are represented, but anatomical site, stage and lesion-feature metadata are unavailable. The cohort is original rather than a repackaged Kaggle collection; however, its single-centre three-class spectrum limits generalization and the dataset-specific licence should be confirmed before redistribution. [Dataset](https://doi.org/10.34740/KAGGLE/DS/6080111) · [Peer-reviewed paper](https://doi.org/10.1007/s10278-026-02373-5) · [Code](https://github.com/marcoparola/oral3)
- **MeMoSA** — 30,039 images from 6,426 individuals across five Asian countries, with patient- and lesion-level metadata. [Paper](https://doi.org/10.1038/s41597-026-06998-7)
- **SMART-OM** — 2,469 smartphone images spanning normal, variations from normal, OPMD and oral cancer. [Paper](https://doi.org/10.1038/s41597-026-06954-5)

### Histopathology

- **TIPHE** — 85 de-identified H&E whole-slide images from 85 patients with primary OSCC treated at the Hospital of Stomatology, Xi’an Jiaotong University, China. Pixel-level annotations cover tumour epithelium, nerves, PNI-positive nerves, N1 invasion, N2 direct contact, N3 non-contact relationships and valid image regions; paired S100-stained serial sections supported nerve annotation. Case UUIDs link each WSI to age, sex, primary site, TNM/AJCC stage and PNI variables, and predefined five-fold assignments preserve patient-level separation. The public Science Data Bank release is CC BY 4.0. Limitations are the single-centre 85-patient cohort, inclusion of six skin and one hypopharyngeal primary, absence of external-centre validation and the need to keep all derived patches grouped by WSI. [Dataset](https://doi.org/10.57760/sciencedb.45790) · [Paper](https://doi.org/10.1038/s41597-026-08686-y) · [Code](https://github.com/CuiHao1714/tumor_innervation_benchmark_code)
- **Alexandria OSCC** — 1,714 H&E fields from 115 cases at 100× and 400×. [Dataset](https://doi.org/10.17632/7m9zkcx539.1) · [Descriptor](https://doi.org/10.59275/j.melba.2026-273d)

  **DOI correction:** the MELBA webpage/PDF may display `10.17632/7m9zkcx539.1.163`. That string is malformed and returns “DOI not found.” The verified dataset DOI is [`10.17632/7m9zkcx539.1`](https://doi.org/10.17632/7m9zkcx539.1).
- **SinaiU-OMP** — 300 images across normal mucosa, OSCC, odontogenic keratocyst, plexiform ameloblastoma and pleomorphic adenoma. [Dataset](https://doi.org/10.17632/y9cjhmf8rz.1) · [Paper](https://doi.org/10.1038/s41598-026-70053-z)
- **Multi-OSCC** — 1,325 patients with multiscale tumour-core/edge images and six diagnostic/prognostic endpoints; the full release is approximately **34 GB**. [Dataset](https://doi.org/10.5281/zenodo.16842637) · [Paper](https://doi.org/10.1038/s41597-026-06736-z) · [Code](https://github.com/guanjinquan/OSCC-PathologyImageDataset)

### Cytology

- **Multicentre Oral Cytology** — 368 Pap- and MGG-stained oral brush-cytology WSIs from 234 patients at ten Indian tertiary centres, plus 858 high-resolution patches and 39,246 expert-annotated nuclei in QuPath GeoJSON. Patient and slide identifiers support leakage-free grouping; metadata include age, sex, smoking and family history, lesion/site information, and diagnostic correlation where available. The approximately 700 GB release is divided across 11 linked Zenodo WSI records. The earlier arXiv manuscript was withdrawn on 6 November 2026 after benchmark-script errors were identified, so use the peer-reviewed *Scientific Data* descriptor and independently rerun model validation. The current Zenodo pages do not display a licence; confirm reuse terms before redistribution. [Dataset](https://doi.org/10.5281/zenodo.20686174) · [Peer-reviewed paper](https://doi.org/10.1038/s41597-026-07932-7)

### CBCT–histopathology

- **DOLCHID** — paired CBCT and H&E data from 262 patients with four odontogenic-lesion diagnoses. [Dataset](https://doi.org/10.6084/m9.figshare.30156622) · [Paper](https://doi.org/10.1038/s41597-026-07112-7) · [Code](https://github.com/ZimoHZM/DOLCHID)

### Longitudinal multimodal records

- **COde** — 8,775 checkups from 4,800 patients, approximately 50,000 intraoral photographs, 8,056 radiographs and bilingual clinical records. [Dataset](https://huggingface.co/datasets/zirak-ai/COde) · [Paper](https://doi.org/10.1038/s41597-026-07342-9) · [Code](https://github.com/zirak-ai/COde)

## Additional collected resources

### Clinical photography and referral

- **MIO (My Intraoral Images)** — 765 original frontal RGB photographs from 765 Mexican adults: 225 healthy, 313 gingivitis and 227 periodontitis. The open Zenodo release supersedes the earlier restricted record; version 2 was posted 21 August 2026. Age and sex are reported by class, and filename identifiers supported patient-level splitting in the paper. Labels came from one experienced periodontist using visual inspection without periodontal probing or radiographs; melanosis, orthodontic appliances and prostheses were excluded. The current Zenodo page does not display a licence, so confirm reuse terms before redistribution. [Dataset](https://doi.org/10.5281/zenodo.22047269) · [Paper](https://doi.org/10.3390/biomedinformatics6040043) · [Code](https://github.com/SergioBrito98/Periodontal-Disease-Detector)
- **Annotated Oral Cavity Images (Sri Lanka)** — 3,000 images from 714 patients with healthy, benign, OPMD and oral-cancer labels plus polygon/COCO annotations. [Dataset](https://zenodo.org/records/10664056) · [Paper](https://doi.org/10.1016/j.oraloncology.2024.106946)
- **Cairo Annotated Oral Lesions** — 9,201 normal, low-risk and high-risk intraoral images with LabelMe annotations. [Dataset](https://zenodo.org/records/14571990) · [Paper](https://doi.org/10.1038/s41415-025-9007-6)
- **Oral Images Dataset** — 323 primary benign/malignant images plus augmented derivatives; patient grouping needs verification. [Dataset](https://data.mendeley.com/datasets/mhjyrn35p4/2)

### Histopathology and segmentation

- **ORCHID** — approximately 300,000 multicentre Indian patches spanning normal, OSMF and three OSCC differentiation grades. [Training set](https://zenodo.org/records/12636426) · [Validation/test](https://zenodo.org/records/12646943) · [Paper](https://pubmed.ncbi.nlm.nih.gov/39333529/)
- **NDB-UFES** — 237 Brazilian H&E images of leukoplakia with/without dysplasia and OSCC, with clinical-demographic variables. [Dataset](https://data.mendeley.com/datasets/bbmmm4wgr8) · [Paper](https://doi.org/10.1016/j.dib.2023.109033)
- **Rahman Oral Histopathology** — 1,224 normal/OSCC images from 230 patients at 100× and 400×. [Dataset](https://data.mendeley.com/datasets/ftmp4cvtmb/2) · [Paper](https://doi.org/10.1016/j.dib.2020.105114)
- **OCDC** — 1,020 pixel-annotated patches from 15 source WSIs; evaluation must split by WSI, never by patch. [Dataset](https://data.mendeley.com/datasets/9bsc36jyrt/1) · [Paper](https://arxiv.org/abs/2303.10172)
- **IISc OPMD WSI Repository** — oral-pathology whole-slide repository for OPMDs; counts and access conditions require confirmation. [Repository](https://www.midas.iisc.ac.in/fe/datasets/oral/oral-pathology-a-whole-slide-imaging-repository-for-opmd)
- **COOP** — de-identified scanned oral-pathology cases; useful as a case repository, not a fixed benchmark. [Repository](https://openoralpathology.org/)

### Clinical and multimodal cancer cohorts

- **AIKosh Oral Cancer Imaging and Clinical Dataset** — Indian clinical, radiological and histopathological data; detailed counts and licence require portal-level verification. [Dataset](https://aikosh.indiaai.gov.in/home/datasets/details/oral_cancer_imaging_and_clinical_dataset.html)
- **lyDATA KSA Oral Cavity** — 66 Saudi oral-cavity OSCC patient records focused on lymphatic metastatic progression. [Dataset](https://zenodo.org/records/18231357)
- **TCGA-HNSC** — 528 head-and-neck cancer cases with molecular, pathology and clinical data. Oral research must filter by anatomical subsite. [Dataset](https://portal.gdc.cancer.gov/projects/TCGA-HNSC)
- **CPTAC-HNSCC** — 207 patients with radiology, pathology, clinical, genomic and proteomic modalities. [Dataset](https://www.cancerimagingarchive.net/collection/cptac-hnscc/)
- **HANCOCK** — 763 patients and 13,684 pathology images with linked clinical/laboratory information. [Dataset](https://doi.org/10.7937/rcty-5h16)

### Evolving, derivative or limited-provenance resources

- **SMART/SMITA evolving release** — versioned smartphone-image resource that may overlap SMART-OM; deduplicate before combining. [Dataset](https://zenodo.org/records/16313710)
- **COLLECT** — 600 controlled counterfactual image files derived from only 40 independent clinical photographs: 10 each of aphthous ulcer, geographic tongue, hairy tongue and OSCC. For every base image, manual edits vary lesion size, colour and opacity across staged concept series. Diagnoses were established by histopathology or specialist assessment and reviewed by an expert panel, but patient counts, identifiers and demographic metadata are not reported. This is a derivative explainability benchmark, not a 600-patient training cohort; all variants from the same base image must remain together during evaluation. Released through Borealis under CC BY-NC-ND 4.0. [Dataset](https://doi.org/10.5683/SP3/KXYCNY) · [Paper](https://doi.org/10.1177/00220345261466240) · [Code](https://github.com/MadathilSA/COLLECT)
- **OralPatho Reproducibility Assets** — a 12.3 GB public package containing ResNet50 patch embeddings, trained MIL weights, test-set prediction CSVs and a small de-identified WSI sample for binary OSCC detection and WD/MD/PD grading. The associated study used 1,925 multi-institutional WSIs, but the full source cohort is restricted; public patient identifiers, row-level clinical metadata and the sample-WSI count are not documented. Treat this as a reproducibility resource rather than a new public clinical cohort. [Dataset](https://doi.org/10.5281/zenodo.19551358) · [Preprint](https://doi.org/10.1101/2025.06.05.25329090) · [Code](https://github.com/NishaChaudhary23/oralpatho)
- **Kaggle Oral Cancer Lips and Tongue** — retained only as a provenance-warning record. It should not support clinical claims until original sources, patient grouping and duplicates are verified. [Page](https://www.kaggle.com/datasets/shivam17299/oral-cancer-lips-and-tongue-images)

The catalogue deliberately records uncertain resources instead of silently presenting them as equivalent to original, patient-linked clinical cohorts. Filter `original_data` and `patient_level_split` in `datasets.csv` before selecting data for a study.

## Quality rules

A dataset is included only when its primary source can be identified. Kaggle mirrors, augmented derivatives and collections with unclear provenance are not treated as new primary datasets. Where patient grouping is unknown, the catalogue marks patient-level splitting as unverified.

## Automated maintenance

The repository includes a weekly workflow that validates the catalogue schema and checks primary URLs. It does not automatically change scientific metadata; all substantive updates require source verification and review.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Please cite a primary repository and a peer-reviewed publication when available.

## Licence

Catalogue metadata and repository code are released under [CC BY 4.0](LICENSE). Source datasets retain their original licences.
