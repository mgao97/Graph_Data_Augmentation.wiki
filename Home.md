Welcome to the Graph_Data_Augmentation wiki! Some tutorials and papers are listed below.

Tutorial:
<P>SDM 2023[_SDM'23_](https://github.com/zhao-tong/SDM2023_Graph_Data_Augmentation_Tutorial)</P>

Papers:
<p>Zhao T, Liu Y, Neves L, et al. Data augmentation for graph neural networks. In Proceedings of the AAAI Conference on Artificial Intelligence. 2021, 35(12): 11015-11023. [_Paper Link_](https://ojs.aaai.org/index.php/AAAI/article/view/17315)|[_Code Link_](https://github.com/zhao-tong/GAug)

* This work studies graph data augmentation for GNN-based node classification by introducing link predictor. 
* This work proposed two methods: GAug-M and GAug-O to introduce more homophilic structure in the given graph. 
8 GAug-M uses a link predictor and then select intra-class edges and remove inter-class edges. This method is transductive and the link predictor needs to be retrained if the graph changes.
* GAug-O is designed for the inductive senario. It is an end-to-end model which use the random-sampled (Gumbel-Softmax) edges from link predictor and then concat them with the original edges to feed the GNN model for node classification. </P>

<p>Wang Y, Wang W, Liang Y, et al. Nodeaug: Semi-supervised node classification with data augmentation. In Proceedings of the 26th ACM SIGKDD International Conference on Knowledge Discovery & Data Mining. 2020: 207-217. [_Paper Link_](https://bhooi.github.io/papers/nodeaug_kdd20.pdf)

* This work proposed three strategies (replacing node attributes; removing edges; adding edges) for graph node augmentation.
* This work introduce a subgraph mini-batch training way for the scalibility of the proposed method.</P>


