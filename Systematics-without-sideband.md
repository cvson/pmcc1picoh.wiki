### Three sources:
* Neutrino beam 
* Neutrino interaction (including FSI) 
* Detector response 

### Flux (ana1x)
1. t2kpre_MkEnuHist_ana1x.C --> to get spectrum
2. t2kpre_FluxErr_ana1x.C --> to throw based on covariance matrix
3. t2kpre_Draw_Result_revrev_ana1x.C --> to get uncertainty on x-sec
4. t2kpre_Draw_Result_revrev_ana1x_bkgonly.C --> to get uncertainty on bkg evt.

### X-sec:
1. t2kpre_T2KReWeightGetCCcohRev_ana1x_allmepiless02.C / job submited in folder t2kreweight_ana1x_v1r19allmepiless02fixpotscale t2kpre_T2KReWeightGetCCcohRev_ana1x.C
2. t2kpre_T2KReWeightSysOutCCcohrevrev_ana1x.C
3. t2kpre_T2KReWeightSysOutCCcohrevrev_ana1x_bkgonly.C

### Det: ( common.h) —> we have frame work for this , don’t need this?
1. t2kpre_macro_systematic_ana1xsig.cc / t2kpre_macro_systematic_nom.cc (FV and front veto)
2. t2kpre_macro_systematic2_ana1xsig.cc (matching/ vertexing)
3. t2kpre_macro_systematic3_ana1xsig.cc(timing)
4. t2kpre_detsyst_pe_getevt_cccoh_ana1xsig.C
    * t2kpre_detsyst_pe_draw_cccoh_ana1xsig.C —> need cccoh_ana1x.h
5. t2kpre_detsyst_hiteff_getevt_cccoh_ana1xsig.C / for signal/background effect, check t2kpre_plotDetResponse_hiteff_nosb.C
    * t2kpre_detsyst_hiteff_draw_cccoh_ana1xsig.C —> need cccoh_ana1x.h
6. t2kpre_detsyst_noise_getevt_cccoh_ana1xsig.C
    * t2kpre_detsyst_noise_draw_cccoh_ana1xsig.C —> need cccoh_ana1x.h
7. t2kpre_detsyst_getall_ana1xsig.cc —> need cccoh_ana1x.h