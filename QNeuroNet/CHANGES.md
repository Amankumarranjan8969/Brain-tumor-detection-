# Research changes

**Author — Aman Kumar Ranjan**

## Data integrity

The audit checked file hashes, decoded pixels and thumbnail similarity. It removed repeated groups across the retained partitions and excluded documented prior exposure from the reserved test. The resulting split contained 3,359 training images, 644 validation images and 248 reserved images. Patient identifiers were unavailable. The similarity threshold can miss related scans and can group distinct images.

## Model and evaluation

- Added spatial summaries of frozen DenseNet121 features and compared them with global pooling.
- Trained a four-qubit variational classifier with three seeds and a matched classical control. The revised classifier uses measured circuit outputs for its final classifier.
- Added a direct quantum fidelity-kernel comparison and checked circuit simulation independently with NumPy.
- Replayed historical models and masked circuit outputs to measure inference dependence.
- Added accuracy intervals, class-wise metrics, confusion matrices, training curves, discrimination plots and architecture diagrams.

## Results and limitations

On the reserved image sample the revised VQC ensemble and matched classical ensemble each scored 241/248 (97.18%) and made identical class decisions. The earlier QNeuroNet scored 216/248 (87.10%). The revised VQC is a separate classifier design, and its result cannot be assigned to the earlier QNeuroNet. The 95% Wilson interval for 241/248 is 94.29% to 98.63% under an independent-image assumption. No quantum advantage or clinical performance is established. External patient-disjoint validation remains necessary.

An additional exploratory four- and eight-qubit fusion experiment reached approximately 89.60% to 94.41% validation accuracy across runs. Circuit masking changed some predictions. This does not establish an accuracy gain from the quantum branch. Those runs are exploratory and were not used to select the reported reserved-test result.
