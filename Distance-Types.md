Here you will find complete descriptions of all the alignment-free distance measures implemented with KAST along with references.  

## Euclid (AKA Euler or Euclidean Distance)

To select Euclid as a distance measurement within KAST, use the `-t euclid` flag.

<a href="https://www.codecogs.com/eqnedit.php?latex=Eu(\mathbf{f}_{X},\mathbf{f}_{Y})=\left&space;(&space;\sum_{i=1}^{4^{k}}\left&space;|&space;f_{X,i}-f_{Y,i}&space;\right&space;|^2&space;\right&space;)&space;^{1/2}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Eu(\mathbf{f}_{X},\mathbf{f}_{Y})=\left&space;(&space;\sum_{i=1}^{4^{k}}\left&space;|&space;f_{X,i}-f_{Y,i}&space;\right&space;|^2&space;\right&space;)&space;^{1/2}" title="Eu(\mathbf{f}_{X},\mathbf{f}_{Y})=\left ( \sum_{i=1}^{4^{k}}\left | f_{X,i}-f_{Y,i} \right |^2 \right ) ^{1/2}" /></a>

## Manhattan

To select Manhattan as a distance measurement within KAST, use the `-t manhattan` flag.

<a href="https://www.codecogs.com/eqnedit.php?latex=Ma(\mathbf{f}_{X},\mathbf{f}_{Y})=\sum_{i=1}^{4^{k}}\left&space;|&space;f_{X,i}-f_{Y,i}&space;\right&space;|" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Ma(\mathbf{f}_{X},\mathbf{f}_{Y})=\sum_{i=1}^{4^{k}}\left&space;|&space;f_{X,i}-f_{Y,i}&space;\right&space;|" title="Ma(\mathbf{f}_{X},\mathbf{f}_{Y})=\sum_{i=1}^{4^{k}}\left | f_{X},i-f_{Y,i} \right |" /></a>

## d2

To select d2 [5] as a distance measurement within KAST, use the `-t d2` flag.

<a href="https://www.codecogs.com/eqnedit.php?latex=D_{2}(C_{X},C_{Y})=\sum_{i=1}^{4^{k}}C_{X,i}&space;C_{Y,i}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?D_{2}(C_{X},C_{Y})=\sum_{i=1}^{4^{k}}C_{X,i}&space;C_{Y,i}" title="D_{2}(C_{X},C_{Y})=\sum_{i=1}^{4^{k}}C_{X},i C_{Y},i" /></a>

## Chebyshev

To select Chebyshev as a distance measurement within KAST, use the `-t chebyshev` flag.

<a href="https://www.codecogs.com/eqnedit.php?latex=Ch(\mathbf{f}_{X},\mathbf{f}_{Y})=\max_{1\leq&space;i\leq&space;4^k}\left&space;|&space;f_{X,i}-f_{Y,i}&space;\right&space;|" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Ch(\mathbf{f}_{X},\mathbf{f}_{Y})=\max_{1\leq&space;i\leq&space;4^k}\left&space;|&space;f_{X,i}-f_{Y,i}&space;\right&space;|" title="Ch(\mathbf{f}_{X},\mathbf{f}_{Y})=\max_{1\leq i\leq 4^k}\left | f_{X,i}-f_{Y,i} \right |" /></a>

## Normalised Google Distance

To select Normalised Google Distance [6] as a distance measurement within KAST, use the `-t ngd` flag.

<a href="https://www.codecogs.com/eqnedit.php?latex=NGD_{xy}=&space;\frac{C(xy)-min(C(x),C(y))}{max(C(x),C(y))}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?NGD_{xy}=&space;\frac{C(xy)-min(C(x),C(y))}{max(C(x),C(y))}" title="NGD_{xy}= \frac{C(xy)-min(C(x),C(y))}{max(C(x),C(y))}" /></a>

## Bray-Curtis

To select Bray-Curtis [4] as a distance measurement within KAST, use the `-t bc` flag.

<a href="https://www.codecogs.com/eqnedit.php?latex=BC_{ij}=&space;\frac{\sum&space;x_{i}-x_{j}}{\sum&space;\left&space;(&space;x_{i}&plus;x_{j}&space;\right&space;)}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?BC_{ij}=&space;\frac{\sum&space;x_{i}-x_{j}}{\sum&space;\left&space;(&space;x_{i}&plus;x_{j}&space;\right&space;)}" title="BC_{ij}= \frac{\sum x_{i}-x_{j}}{\sum \left ( x_{i}+x_{j} \right )}" /></a>

# Markov Based Measures

## D2S

To select D2S [1] as a distance measurement within KAST, use the `-t D2S` flag.

<a href="https://www.codecogs.com/eqnedit.php?latex=D_{2}^{S}(\widetilde{C}_{X},\widetilde{C}_{Y})=\sum_{i=1}^{4^{k}}\frac{\widetilde{C}_{X},i\widetilde{C}_{Y,i}}{\sqrt{\widetilde{C}_{X,i}^{2}&plus;\widetilde{C}_{Y,i}^{2}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?D_{2}^{S}(\widetilde{C}_{X},\widetilde{C}_{Y})=\sum_{i=1}^{4^{k}}\frac{\widetilde{C}_{X,i}\widetilde{C}_{Y,i}}{\sqrt{\widetilde{C}_{X,i}^{2}&plus;\widetilde{C}_{Y,i}^{2}}}" title="D_{2}^{S}(\widetilde{C}_{X},\widetilde{C}_{Y})=\sum_{i=1}^{4^{k}}\frac{\widetilde{C}_{X,i}\widetilde{C}_{Y,i}}{\sqrt{\widetilde{C}_{X,i}^{2}+\widetilde{C}_{Y,i}^{2}}}" /></a>

## D2Star (AKA D2*)

To select D2Star [1] as a distance measurement within KAST, use the `-t D2Star` flag.

<a href="https://www.codecogs.com/eqnedit.php?latex=D_{2}^{*}(\widetilde{C}_{X},\widetilde{C}_{Y})=\sum_{i=1}^{4^{k}}\frac{\widetilde{C}_{X,i}&space;\widetilde{C}_{Y,i}}{\sqrt{\sqrt{n_{X}P_{X,i}}\sqrt{n_{Y}P_{Y,i}}}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?D_{2}^{*}(\widetilde{C}_{X},\widetilde{C}_{Y})=\sum_{i=1}^{4^{k}}\frac{\widetilde{C}_{X,i}&space;\widetilde{C}_{Y,i}}{\sqrt{\sqrt{n_{X}P_{X,i}}\sqrt{n_{Y}P_{Y,i}}}}" title="D_{2}^{*}(\widetilde{C}_{X},\widetilde{C}_{Y})=\sum_{i=1}^{4^{k}}\frac{\widetilde{C}_{X,i} \widetilde{C}_{Y,i}}{\sqrt{\sqrt{n_{X}P_{X,i}}\sqrt{n_{Y}P_{Y,i}}}}" /></a>

## S2 (AKA dAI)

To select S2 [3] as a distance measurement within KAST, use the `-t dai` flag.

<a href="https://www.codecogs.com/eqnedit.php?latex=H_X=\sum_{i=1}^{4^k}\varphi_{X,i}\ln\frac{2_{\varphi_{X,i}}}{\varphi_{X,i}&plus;\varphi_{Y,i}},H_Y=\sum_{i=1}^{4^k}\varphi_{Y,i}\ln\frac{2_{\varphi_{Y,i}}}{\varphi_{X,i}&plus;\varphi_{Y,i}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?H_X=\sum_{i=1}^{4^k}\varphi_{X,i}\ln\frac{2_{\varphi_{X,i}}}{\varphi_{X,i}&plus;\varphi_{Y,i}},H_Y=\sum_{i=1}^{4^k}\varphi_{Y,i}\ln\frac{2_{\varphi_{Y,i}}}{\varphi_{X,i}&plus;\varphi_{Y,i}}" title="H_X=\sum_{i=1}^{4^k}\varphi_{X,i}\ln\frac{2_{\varphi_{X,i}}}{\varphi_{X,i}+\varphi_{Y,i}},H_Y=\sum_{i=1}^{4^k}\varphi_{Y,i}\ln\frac{2_{\varphi_{Y,i}}}{\varphi_{X,i}+\varphi_{Y,i}}" /></a>

<a href="https://www.codecogs.com/eqnedit.php?latex=S2.k.r(\vartheta_X,\vartheta_Y)=\begin{cases}&space;0&space;&&space;\text{&space;if&space;}&space;\vartheta_X&space;=&space;\vartheta_Y&space;\\&space;\frac{1}{4^{k}}&space;(H_X&space;&plus;H_Y)&plus;2\ln&space;2&space;&&space;\text{&space;else&space;}&space;\end{cases}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?S2.k.r(\vartheta_X,\vartheta_Y)=\begin{cases}&space;0&space;&&space;\text{&space;if&space;}&space;\vartheta_X&space;=&space;\vartheta_Y&space;\\&space;\frac{1}{4^{k}}&space;(H_X&space;&plus;H_Y)&plus;2\ln&space;2&space;&&space;\text{&space;else&space;}&space;\end{cases}" title="S2.k.r(\vartheta_X,\vartheta_Y)=\begin{cases} 0 & \text{ if } \vartheta_X = \vartheta_Y \\ \frac{1}{4^{k}} (H_X +H_Y)+2\ln 2 & \text{ else } \end{cases}" /></a>

## d2s

To select d2s [2] as a distance measurement within KAST, use the `-t d2s` flag.

<a href="https://www.codecogs.com/eqnedit.php?latex=d_2^S(\widetilde{C}_X,\widetilde{C}_Y)=&space;\frac{1}{2}&space;\left&space;(&space;1-&space;\frac{D_2^S(\widetilde{C}_X,\widetilde{C}_Y))}{\left&space;(\sqrt{\sum_{i=1}^{4^k}\frac{\widetilde{C}_{X,i}^{2}}{\widetilde{C}_{X,i}^{2}&plus;\widetilde{C}_{Y,i}^{2}}&space;}&space;\sqrt{\sum_{i=1}^{4^k}}\frac{\widetilde{C}_{Y,i}^{2}}{\widetilde{C}_{X,i}^{2}&plus;\widetilde{C}_{Y,i}^{2}}&space;\right&space;)}&space;\right&space;)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?d_2^S(\widetilde{C}_X,\widetilde{C}_Y)=&space;\frac{1}{2}&space;\left&space;(&space;1-&space;\frac{D_2^S(\widetilde{C}_X,\widetilde{C}_Y))}{\left&space;(\sqrt{\sum_{i=1}^{4^k}\frac{\widetilde{C}_{X,i}^{2}}{\widetilde{C}_{X,i}^{2}&plus;\widetilde{C}_{Y,i}^{2}}&space;}&space;\sqrt{\sum_{i=1}^{4^k}}\frac{\widetilde{C}_{Y,i}^{2}}{\widetilde{C}_{X,i}^{2}&plus;\widetilde{C}_{Y,i}^{2}}&space;\right&space;)}&space;\right&space;)" title="d_2^S(\widetilde{C}_X,\widetilde{C}_Y)= \frac{1}{2} \left ( 1- \frac{D_2^S(\widetilde{C}_X,\widetilde{C}_Y))}{\left (\sqrt{\sum_{i=1}^{4^k}\frac{\widetilde{C}_{X,i}^{2}}{\widetilde{C}_{X,i}^{2}+\widetilde{C}_{Y,i}^{2}} } \sqrt{\sum_{i=1}^{4^k}}\frac{\widetilde{C}_{Y,i}^{2}}{\widetilde{C}_{X,i}^{2}+\widetilde{C}_{Y,i}^{2}} \right )} \right )" /></a>

## d2star (AKA d2*)

To select d2star [2] as a distance measurement within KAST, use the `-t d2star` flag.

<a href="https://www.codecogs.com/eqnedit.php?latex=d_2^*(\widetilde{C}_X,\widetilde{C}_Y)=&space;\frac{1}{2}&space;\left&space;(&space;1-&space;\frac{D_2^*(\widetilde{C}_X,\widetilde{C}_Y))}{\left&space;(\sqrt{\sum_{i=1}^{4^k}\frac{\widetilde{C}_{X,i}^{2}}{&space;n_Xp_{X,i}&space;}}&space;\sqrt{\sum_{i=1}^{4^k}\frac{\widetilde{C}_{Y,i}^{2}}{n_Yp_{Y,i}}}&space;\right&space;)}&space;\right&space;)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?d_2^*(\widetilde{C}_X,\widetilde{C}_Y)=&space;\frac{1}{2}&space;\left&space;(&space;1-&space;\frac{D_2^*(\widetilde{C}_X,\widetilde{C}_Y))}{\left&space;(\sqrt{\sum_{i=1}^{4^k}\frac{\widetilde{C}_{X,i}^{2}}{&space;n_Xp_{X,i}&space;}}&space;\sqrt{\sum_{i=1}^{4^k}\frac{\widetilde{C}_{Y,i}^{2}}{n_Yp_{Y,i}}}&space;\right&space;)}&space;\right&space;)" title="d_2^*(\widetilde{C}_X,\widetilde{C}_Y)= \frac{1}{2} \left ( 1- \frac{D_2^*(\widetilde{C}_X,\widetilde{C}_Y))}{\left (\sqrt{\sum_{i=1}^{4^k}\frac{\widetilde{C}_{X,i}^{2}}{ n_Xp_{X,i} }} \sqrt{\sum_{i=1}^{4^k}\frac{\widetilde{C}_{Y,i}^{2}}{n_Yp_{Y,i}}} \right )} \right )" /></a>

### References


[1]: Reinert G, Chew D, Sun F, Waterman MS. Alignment-Free Sequence Comparison (I): Statistics and Power. Journal of Computational Biology. 2009;16(12):1615-1634. doi:10.1089/cmb.2009.0198.

[2]: Wang Y, Liu L, Chen L, Chen T, Sun F. Comparison of Metatranscriptomic Samples Based on k-Tuple Frequencies. Parkinson J, ed. PLoS ONE. 2014;9(1):e84348. doi:10.1371/journal.pone.0084348.

[3]: Dai Q, Yang Y, Wang T (2008) Markov model plus k-word distributions: a synergy that produces novel statistical measures for sequence comparison. Bioinformatics 24: 2296–2302.

[4]: Bray, J. R. and Curtis, J. T. (1957), An Ordination of the Upland Forest Communities of Southern Wisconsin. Ecological Monographs, 27: 325-349. doi:10.2307/1942268

[5]: Blaisdell B (1986) A measure of the similarity of sets of sequences not requiring sequence alignment. Proc Natl Acad Sci USA 83: 5155–5159.

[6]: R. L. Cilibrasi and P. M. B. Vitanyi, "The Google Similarity Distance," in IEEE Transactions on Knowledge and Data Engineering, vol. 19, no. 3, pp. 370-383, March 2007.
doi: 10.1109/TKDE.2007.48