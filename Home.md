## Branches
* **master** scbn::/home/cvson/cc1picoh/FIT/pmcc1picoh_base4copy
* **test0** scbn::/home/cvson/cc1picoh/FIT/pmcc1picoh_git_swap_resfunc --> to make fake response function for sideband
* **resfunc** scbn::pmcc1picoh_git_resfunc --> check response function
* **neut532** use [neut532][1] as norminal, building response function, reestimate systmatics?, res. func. is not fixed yet, check fitparam/src/XsecParameters.cc
* **neut532-nosignal**: copy from [neut532][1] branch but fitting control samples only
* **neut532-nosignaldt**: copy from [neut532][1] branch but fitting control samples only but with data
* **neut532-nosignal_w2**: copy from [neut532][1] branch and add w2, but this is wrong since Enu assume CCQE
* **neut532-nosignalsbhiver**: clone from neut532-sbhiver, fit sideband only, using sideband from hi-veract samples
* **neut532-sbhiver**: clone from [neut532][1], using sideband from hi-veract sample
* **neut532-nosignalm2**: copy from neut532-nosignal branch, and replace four sample with more than 2trk to constraint on CC DIS
* **neut532-fakeoldneut**: copy from neut532 branch, for make fake fit with NEUT 5.1.4.2
* **neut532-5bin**: copy from [neut532][1] branch, use 5 bins of ptheta, res. func. fixed, check fitparam/src/XsecParameters.cc
* **neut532-cohxsec**: clone from [neut532][1], but using one xsec parameter for coherent
* **neut532-cohxsec-lohi**: clone from neut532-cohxsec, but add sample with high vertex activity
* **neut532-cohxsec-fixresfunc**: clone from #neut532-cohxse, but not use reponse function for numubar nue, wall, ingrid
* **neut532-fixresfunc**: clone from [neut532][1], but not use reponse function for numubar nue, wall, ingrid
* **neut532-fixresf-nosig**: clone from #neut532-fixresfunc but no signal in chisq
* **neut532-fakeoldneut-nosig**: clone from #neut532-fakeoldneut, but no signal
* **neut532-fixresf-nosigdt**: clone from #neut532-fixresf-nosig, but use data
* **neut532-fixresf-fin** clone from neut532-fixresfunc, six samples (3 low veract and 3 high veract)
* **neut532-fixresf-fin5bin** clone from neut532-fixresf, six samples (3 low veract and 3 high veract), 5bins
* **neut532-sbhiver5bin**
* **neut532-lohimuang-5bin**: clone from #neut532-5bin, using both hi-veract and lo-veract
* **neut532-rhc**: clone from [neut532][1], for anti-neutrino mode, response function is not fixed yet
* **pmcc1picoh_git_neut532-fixresf-fin3bin**: clone from #neut532-fixresf-fin5b with 3bins
* **pmcc1picoh_git_neut532-fixresf-fin3binMIG**: clone from #pmcc1picoh_git_neut532-fixresf-fin3bin, but sample is migrated with additional proton. Response function is using with nominal MC. Expect small effect?
* **pmcc1picoh_git_neut532-fixresf-fin3binFAK** clone from #pmcc1picoh_git_neut532-fixresf-fin3bin, check fake data with shifted nominal MC
* **neut532-fixresf-fin3binDATA** clone from #pmcc1picoh_git_neut532-fixresf-fin3bin, to check fit w/ real data in sideband


[1]: https://github.com/cvson/pmcc1picoh/tree/neut532 "neut532"

## To do
* move to 5.3.2 basics --> a lot of plots need to generated
  * what's the true value in the card
  * t2kreweight needs to generate with new uncertainty
  * numubar and nue ratio right? 
* include true info source code
* create branch for NEUT 532 fake data test? or tag?

## master vs branch
* in master, FitSample::GetSampleBreakdown updated, test0 is outdate

## file index
* 1 numu, 2 numubar, 3, wall, 4, Ingrid, 5, nue