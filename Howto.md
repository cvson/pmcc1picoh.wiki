## Howto change the code
Updated is here [evernote](https://www.evernote.com/shard/s243/nl/2147483647/eae945d1-7936-4066-84b9-ca2afb2ee1d9/)

## Generate detector covariance
    * t2kpre_plotAllDetUncertaintyNew.C (use birk/ veract) versionfsicombgenieana1xpionFS2trksb100mev —> latest one
        ..* Match NSAMPLE in this script
    *  paFile[0] = new TFile("../inputs/detresponse_pevar_5bptheta_uncertainty.root”);
        ..* /bin/generateDetectorResponsePEvar.exe /  baseTreeDet::MakeSingleHisto / t2kpre_plotDetResponse_pevar.C
    *  paFile[1] = new TFile("../inputs/detresponse_birks_5bptheta_uncertainty.root”);
        ..* /bin/generateDetectorResponseBirk.exe  / t2kpre_plotDetResponse_birk.C
    *  paFile[2] = new TFile("../inputs/detresponse_reco_5bptheta_uncertainty.root”);
        ..* /bin/generateDetectorResponseReco.exe / t2kpre_plotDetResponseReco.C /t2kpre_plotDetResponseReco_nosig.C
    *  paFile[3] = new TFile("../inputs/detresponse_FVTime_5bptheta_newFV_fixReweight.root”);
        ..* generateDetectorResponseFVTime.exe / t2kpre_plotDetResponse_FVTime.C/ t2kpre_plotDetResponse_FVTime_nosig.C (nosig = not look at signal; new fv definition)
    *  paFile[4] = new TFile("../inputs/detresponse_noise_5bptheta_uncertainty.root”);
        ..* generateDetectorResponseNoise.exe / t2kpre_plotDetResponse_noise.C / t2kpre_plotDetResponse_noise_nosb.C (separate signal and bkg)
    *  paFile[5] = new TFile("../inputs/detresponse_hiteff_5bptheta_uncertainty.root”);
        ..* generateDetectorResponseHitEff.exe / t2kpre_plotDetResponse_hiteff.C / t2kpre_plotDetResponse_hiteff_nosb.C (fit separated for signal and background)