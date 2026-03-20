# INF
Accompanying codes for paper "Information Network Flux interprets the importance of regulatory circuits in the protein and gene spaces" 

INF is a Python based model for correlative sampling and analysis on cellular multilayered networks. INF employs TF protein clusters (TFpcs)  to serve as an information transfer layer between the GRN and PPI  layers, effectively describing TFs' signal regulatory functions in actual biological processes. INF could be incorporated to the establishment and refinement of virtual cell models, benefiting to explore the response of biological cells to various external stimuli in a high-throughput manner, thereby greatly speeding up the process of new drug development.

## Getting started
INF only requires RNA expression levels as input to run. For non-single-cell data, it is recommended to preprocess using TPM. The Jupyter instance includes a set of expression data that can be used directly as input, which should be replaced accordingly for practical use.

## References for Materials
Some materials given in INF package were copied or modified from sources in the following:
(1) GENEONTOLOGY (https://current.geneontology.org)
(2) STRING database (https://cn.string-db.org/)
(3) NicheNet (https://zenodo.org/record/3260758)
(4) HumanTFDB dataset (https://guolab.wchscu.cn/hTFtarget/#!/)
Some materials given in INF package were calculated using INF using following sources:
(1) Tabula Sapiens (v1,https://tabula-sapiens.sf.czbiohub.org/)
(2) pyensembl (EnsemblRelease75 (release=100, species="homo_sapiens"))

## Paper
Pre-print paper on BioRxiv:
Boxin, Xue*, Ran, Jiang*, Yue, Xue, et al. Information Network Flux interprets the importance of regulatory circuits in the protein and gene spaces. BioRxiv doi: 10.64898/2025.12.03.692218 (2025) 

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details. 
