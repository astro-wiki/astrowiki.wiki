*By Mingyang Zhuang, [originally posted](http://kavli.pku.edu.cn/astrowiki/tiddler/mingyang_SFR.html) on 2020 March 23.*

---

The empirical correlations between the masses of central black holes and the properties of their host galaxies (e.g., [Ferrarese & Merritt 2000]; [Gebhardt et al. 2000]; [Kormendy & Ho 2013]) have led to the widely accepted idea that the growth of central black holes must be connected to galaxy evolution (e.g., [Richstone et al. 1998]; [Ho 2004]; [Di Matteo et al. 2005]; [Bower et al. 2006]; [Fanidakis et al. 2011]; [Heckman & Best 2014]). 
Studying the growth of black holes and their host galaxies is the key to understanding this coevolution. 
From an observational point of view, one of the major challenges is to measure the star formation rate (SFR) of AGN host galaxies.

A number of methods to obtain precise SFRs have been developed for star-forming galaxies, including diagnostics involving the ultraviolet (UV) and infrared (IR) continuum, as well as emission-line strengths that trace the budget of ionizing photons from massive stars (see [Kennicutt 1998] for a review). 
Unfortunately, none of these methods can be applied unambiguously to active galaxies. 
AGNs emit copious ionizing and high-energy photons across its broadband spectral energy distribution (SED), which greatly affect the ionization balance of the line-emitting gas exposed to it. 
This compromises most of the traditional SFR diagnostics, if not rendering them essentially useless. 
For instance, photoionization by a central AGN source produces strong hydrogen recombination lines (e.g., Hα) and forbidden lines (e.g., [O&thinsp;II] λ3727). 
In extreme cases, the narrow-line region (NLR) of the AGN can occupy the entire extent of the host galaxy ([Greene et al. 2011]). 
Dust grains, on circumnuclear (torus) scales and beyond, absorb and reprocess high-energy photons from the nucleus, generating thermal radiation across a broad IR spectrum.

People classify AGNs into two categories: unobscured (type 1) and obscured (type 2) AGNs. 
Examples of typical SEDs for star-forming galaxies and two types of AGNs are shown as below (figure taken from [Brown et al. 2014]). 
In star-forming galaxies, all SFR calibrations are applicable. 
In type 2 AGNs, emission line fluxes from star formation are contaminated by those from NLR which are photoionized by photons from AGNs. 
The AGN torus can reprocess UV/optical photons from AGNs and then emit emissions at the IR wavelength. 
Fortunately, the UV/optical continuum in type 2 AGNs has little contribution from central engine owing to the obscuration of torus. 
While type 1 AGNs contaminate nearly all electromagnetic spectrum, making it the most difficult case to deal with.

<img src="images/brown14.jpg" alt="Description" style="max-width: 100%; max-height: 18cm">

*Ultraviolet to mid-infrared SED of sample galaxies. Figure adapted from [Brown et al. (2014)][Brown et al. 2014].*

In AGNs there are mainly three types of methods to estimate SFRs: D4000-based SFRs for type 2 AGNs, SED-based and emission line-based SFRs for both type 1 and type 2 AGNs.

1. The break occurring at $4000\thinspace\text{\AA}$ (D4000) is the strongest discontinuity in the optical spectrum of a galaxy and arises because of the accumulation of a large number of spectral lines in a narrow wavelength region. 
   The main contribution to the opacity comes from ionized metals. 
   In hot stars, the elements are multiply ionized and the opacity decreases, so the D4000 will be small for young stellar populations and large for old, metal-rich galaxies ([Kauffmann et al. 2003]). 
   Based on relation between specific SFR (SFR over stellar mass $M_*$; $\text{sSFR}\equiv\text{SFR}/M_*$) established for star-forming galaxies, [Brinchmann et al. (2004)][Brinchmann et al. 2004] estimated the SFRs for AGN host galaxies inside Sloan Digital Sky Survey (SDSS; [York et al. 2000]) $3''$-diameter fiber.
2. Spectral energy distribution (SED) constructed from multi-wavelength observations can provide information on galaxy properties, such as stellar mass, stellar population history, ionization pattern and AGN activity, etc. 
   Fitting the observed broad band photometry data from UV to IR combining different templates (theoretical/empirical, including AGN templates) accounting different physical components is now widely used (e.g., [Conroy 2013] for a review). 
   CIGALE ([Noll et al. 2009]) is one of the most popular SED-fitting code, which can fit the SED from UV to sub-mm and take energy conservation into account, i.e. the energy absorbed by dust in UV/optical is re-emitted in the IR.
3. Although observed integrated emission lines are combination of both AGN and star formation contributions, the differences in shape of ionizing photon spectra and flux densities make it possible to separate them. 
   Baldwin, Philips & Terlevich ([1981][Baldwin et al. 1981]; BPT) diagrams are often used to quantify the dominant ionizing mechanism. 
   Based on BPT diagrams, [Davies et al. (2014b)][Davies et al. 2014b] used interpolation between HII and AGN mixing sequence in spatially-resolved objects to estimate the AGN contribution. 
   In [Davies et al. (2016)][Davies et al. 2016], they used BPT diagram to select the basis spectra for pure AGN and star formation and used linear combination to estimate AGN fraction. 
   Observed empirical ratios have also been used to estimate the AGN contributions. 
   [Silverman et al. (2009)][Silverman et al. 2009] used a mean [O&thinsp;II]/[O&thinsp;III] ratio of type 1 SDSS AGNs with $\log L[\text{O\thinspace{}III}]>41.5\thinspace\text{erg}\thinspace\text{s}^{-1}$, and [Pereira-Santaella et al. (2010)][Pereira-Santaella et al. 2010] used the observed value of [Ne&thinsp;III]/[O&thinsp;IV] at high [O&thinsp;IV] luminosity. 
   Photoionization models (e.g., CLOUDY, [Ferland et al. 2017]; MAPPINGS, [Sutherland & Dopita 2017]) are also efficient tools to study the ionization structure produced either by an AGN or a population of stars. 
   Attempts have been made considering combination of both AGN and starburst as ionizing sources to model the observed line ratios (spatially-resolved case: [Davies et al. 2014a], integrated case: [Thomas et al. 2018]) and hence estimate the AGN contribution.
4. Recently, [Zhuang et al. (2019)][Zhuang et al. 2019] used a new set of photoionization calculations with realistic AGN spectral energy distributions and input assumptions to constrain the magnitude of [Ne&thinsp;II] and [Ne&thinsp;III] produced by the NLR for a given strength of [Ne&thinsp;V] 14.32 μm. 
   They demonstrated that AGNs emit a relatively restricted range of [Ne&thinsp;II]/[Ne&thinsp;V] and [Ne&thinsp;III]/[Ne&thinsp;V] ratios. 
   Hence, once [Ne&thinsp;V] is measured, the AGN contribution to the low-ionization Ne lines can be estimated, and the SFR can be determined from the strength of [Ne&thinsp;II] and [Ne&thinsp;III]. 
   They updated the calibration of [Ne&thinsp;II] and [Ne&thinsp;III] strength as an SFR indicator, explicitly considering the effects of metallicity, finding very good relations between Ne fractional abundances and the [Ne&thinsp;III]/[Ne&thinsp;II] ratio for different metallicities, ionization parameters, and starburst ages. 
   Comparison of neon-based SFRs with independent SFRs for active and star-forming galaxies shows excellent consistency with small scatter (∼0.18 dex). 
   [Zhuang & Ho (2019)][Zhuang & Ho 2019] recalibrated a metallicity-dependent SFR estimator based on [O&thinsp;II] for both active and inactive galaxies using a large sample from SDSS DR7. 
   For AGNs, they used radiation pressure-dominated photoionization models, identical to [Zhuang et al. (2019)][Zhuang et al. 2019]. 
   The SFRs for AGNs using [O&thinsp;II] are consistent to those from D4000 method.

## References
+ <a id='1981PASP...93....5B'></a>Baldwin, J. A., Phillips, M. M., & Terlevich, R. 1981, [PASP](https://doi.org/10.1086/130766), [93, 5](https://ui.adsabs.harvard.edu/abs/1981PASP...93....5B)
+ <a id='2006MNRAS.370..645B'></a>Bower, R. G., Benson, A. J., Malbon, R., et al. 2006, [MNRAS](https://doi.org/10.1111/j.1365-2966.2006.10519.x), [370, 645](https://ui.adsabs.harvard.edu/abs/2006MNRAS.370..645B)
+ <a id='2004MNRAS.351.1151B'></a>Brinchmann, J., Charlot, S., White, S. D. M., et al. 2004, [MNRAS](https://doi.org/10.1111/j.1365-2966.2004.07881.x), [351, 1151](https://ui.adsabs.harvard.edu/abs/2004MNRAS.351.1151B)
+ <a id='2014ApJS..212...18B'></a>Brown, M. J. I., Moustakas, J., Smith, J.-D. T., et al. 2014, [ApJS](https://doi.org/10.1088/0067-0049/212/2/18), [212, 18](https://ui.adsabs.harvard.edu/abs/2014ApJS..212...18B)
+ <a id='2013ARA&A..51..393C'></a>Conroy, C. 2013, [ARA&A](https://doi.org/10.1146/annurev-astro-082812-141017), [51, 393](https://ui.adsabs.harvard.edu/abs/2013ARA&A..51..393C)
+ <a id='2014MNRAS.444.3961D'></a>Davies, R. L., Kewley, L. J., Ho, I.-T., & Dopita, M. A. 2014a, [MNRAS](https://doi.org/10.1093/mnras/stu1740), [444, 3961](https://ui.adsabs.harvard.edu/abs/2014MNRAS.444.3961D)
+ <a id='2014MNRAS.439.3835D'></a>Davies, R. L., Rich, J. A., Kewley, L. J., & Dopita, M. A. 2014b, [MNRAS](https://doi.org/10.1093/mnras/stu234), [439, 3835](https://ui.adsabs.harvard.edu/abs/2014MNRAS.439.3835D)
+ <a id='2016MNRAS.462.1616D'></a>Davies, R. L., Groves, B., Kewley, L. J., et al. 2016, [MNRAS](https://doi.org/10.1093/mnras/stw1754), [462, 1616](https://ui.adsabs.harvard.edu/abs/2016MNRAS.462.1616D)
+ <a id='2005Natur.433..604D'></a>Di Matteo, T., Springel, V., & Hernquist, L. 2005, [Natur](https://doi.org/10.1038/nature03335), [433, 604](https://ui.adsabs.harvard.edu/abs/2005Natur.433..604D)
+ <a id='2011MNRAS.410...53F'></a>Fanidakis, N., Baugh, C. M., Benson, A. J., et al. 2011, [MNRAS](https://doi.org/10.1111/j.1365-2966.2010.17427.x), [410, 53](https://ui.adsabs.harvard.edu/abs/2011MNRAS.410...53F)
+ <a id='2017RMxAA..53..385F'></a>Ferland, G. J., Chatzikos, M., Guzmán, F., et al. 2017, [RMxAA](https://doi.org/10.48550/arXiv.1705.10877), [53, 385](https://ui.adsabs.harvard.edu/abs/2017RMxAA..53..385F)
+ <a id='2000ApJ...539L...9F'></a>Ferrarese, L., & Merritt, D. 2000, [ApJL](https://doi.org/10.1086/312838), [539, L9](https://ui.adsabs.harvard.edu/abs/2000ApJ...539L...9F)
+ <a id='2000ApJ...539L..13G'></a>Gebhardt, K., Bender, R., Bower, G., et al. 2000, [ApJL](https://doi.org/10.1086/312840), [539, L13](https://ui.adsabs.harvard.edu/abs/2000ApJ...539L..13G)
+ <a id='2011ApJ...732....9G'></a>Greene, J. E., Zakamska, N. L., Ho, L. C., & Barth, A. J. 2011, [ApJ](https://doi.org/10.1088/0004-637X/732/1/9), [732, 9](https://ui.adsabs.harvard.edu/abs/2011ApJ...732....9G)
+ <a id='2014ARA&A..52..589H'></a>Heckman, T. M., & Best, P. N. 2014, [ARA&A](https://doi.org/10.1146/annurev-astro-081913-035722), [52, 589](https://ui.adsabs.harvard.edu/abs/2014ARA&A..52..589H)
+ <a id='2004coa..book.....H'></a>Ho, L. ed. 2004, [Carnegie Observatories Astrophysics](https://ui.adsabs.harvard.edu/abs/2004coa..book.....H) (4 Volume Hardback Set; Cambridge, UK: Cambridge University Press)
+ <a id='2003MNRAS.341...33K'></a>Kauffmann, G., Heckman, T. M., White, S. D. M., et al. 2003, [MNRAS](https://doi.org/10.1046/j.1365-8711.2003.06291.x), [341, 33](https://ui.adsabs.harvard.edu/abs/2003MNRAS.341...33K)
+ <a id='1998ARA&A..36..189K'></a>Kennicutt, R. C. 1998, [ARA&A](https://doi.org/10.1146/annurev.astro.36.1.189), [36, 189](https://ui.adsabs.harvard.edu/abs/1998ARA&A..36..189K)
+ <a id='2013ARA&A..51..511K'></a>Kormendy, J., & Ho, L. C. 2013, [ARA&A](https://doi.org/10.1146/annurev-astro-082708-101811), [51, 511](https://ui.adsabs.harvard.edu/abs/2013ARA&A..51..511K)
+ <a id='2009A&A...507.1793N'></a>Noll, S., Burgarella, D., Giovannoli, E., et al. 2009, [A&A](https://doi.org/10.1051/0004-6361/200912497), [507, 1793](https://ui.adsabs.harvard.edu/abs/2009A&A...507.1793N)
+ <a id='2010ApJ...725.2270P'></a>Pereira-Santaella, M., Diamond-Stanic, A. M., Alonso-Herrero, A., & Rieke, G. H. 2010, [ApJ](https://doi.org/10.1088/0004-637X/725/2/2270), [725, 2270](https://ui.adsabs.harvard.edu/abs/2010ApJ...725.2270P)
+ <a id='1998Natur.395A..14R'></a>Richstone, D., Ajhar, E. A., Bender, R., et al. 1998, [Natur](https://doi.org/10.48550/arXiv.astro-ph/9810378), [385, A14](https://ui.adsabs.harvard.edu/abs/1998Natur.395A..14R)
+ <a id='2009ApJ...696..396S'></a>Silverman, J. D., Lamareille, F., Maier, C., et al. 2009, [ApJ](https://doi.org/10.1088/0004-637X/696/1/396), [696, 396](https://ui.adsabs.harvard.edu/abs/2009ApJ...696..396S)
+ <a id='2017ApJS..229...34S'></a>Sutherland, R. S., & Dopita, M. A. 2017, [ApJS](https://doi.org/10.3847/1538-4365/aa6541), [229, 34](https://ui.adsabs.harvard.edu/abs/2017ApJS..229...34S)
+ <a id='2018ApJ...861L...2T'></a>Thomas, A. D., Kewley, L. J., Dopita, M. A., et al. 2018, [ApJL](https://doi.org/10.3847/2041-8213/aacce7), [861, L2](https://ui.adsabs.harvard.edu/abs/2018ApJ...861L...2T)
+ <a id='2000AJ....120.1579Y'></a>York, D. G., Adelman, J., Anderson, J. E., et al. 2000, [AJ](https://doi.org/10.1086/301513), [120, 1579](https://ui.adsabs.harvard.edu/abs/2000AJ....120.1579Y)
+ <a id='2019ApJ...882...89Z'></a>Zhuang, M.-Y., & Ho, L. C. 2019, [ApJ](https://doi.org/10.3847/1538-4357/ab340d), [882, 89](https://ui.adsabs.harvard.edu/abs/2019ApJ...882...89Z)
+ <a id='2019ApJ...873..103Z'></a>Zhuang, M.-Y., Ho, L. C., & Shangguan, J. 2019, [ApJ](https://doi.org/10.3847/1538-4357/ab0650), [873, 103](https://ui.adsabs.harvard.edu/abs/2019ApJ...873..103Z)

[Baldwin et al. 1981]: #1981PASP...93....5B
[Bower et al. 2006]: #2006MNRAS.370..645B
[Brinchmann et al. 2004]: #2004MNRAS.351.1151B
[Brown et al. 2014]: #2014ApJS..212...18B
[Conroy 2013]: #2013ARA&A..51..393C
[Davies et al. 2014a]: #2014MNRAS.444.3961D
[Davies et al. 2014b]: #2014MNRAS.439.3835D
[Davies et al. 2016]: #2016MNRAS.462.1616D
[Di Matteo et al. 2005]: #2005Natur.433..604D
[Fanidakis et al. 2011]: #2011MNRAS.410...53F
[Ferland et al. 2017]: #2017RMxAA..53..385F
[Ferrarese & Merritt 2000]: #2000ApJ...539L...9F
[Gebhardt et al. 2000]: #2000ApJ...539L..13G
[Greene et al. 2011]: #2011ApJ...732....9G
[Heckman & Best 2014]: #2014ARA&A..52..589H
[Ho 2004]: #2004coa..book.....H
[Kauffmann et al. 2003]: #2003MNRAS.341...33K
[Kennicutt 1998]: #1998ARA&A..36..189K
[Kormendy & Ho 2013]: #2013ARA&A..51..511K
[Noll et al. 2009]: #2009A&A...507.1793N
[Pereira-Santaella et al. 2010]: #2010ApJ...725.2270P
[Richstone et al. 1998]: #1998Natur.395A..14R
[Silverman et al. 2009]: #2009ApJ...696..396S
[Sutherland & Dopita 2017]: #2017ApJS..229...34S
[Thomas et al. 2018]: #2018ApJ...861L...2T
[York et al. 2000]: #2000AJ....120.1579Y
[Zhuang & Ho 2019]: #2019ApJ...882...89Z
[Zhuang et al. 2019]: #2019ApJ...873..103Z
