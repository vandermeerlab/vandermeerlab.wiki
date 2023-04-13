The current way of detecting SWR events is the following:
* Single session detection: [GenCandidateEvents()](https://github.com/vandermeerlab/vandermeerlab/blob/master/code-matlab/tasks/Alyssa_Tmaze/GenCandidateEvents.m). Note that this has options to choose detection method: ripple-band envelope or spectral fingerprint similarity, with optional MUA.
* A prerequisite for the spectral fingerprint method is to manually identify SWRs first ("training data") using [this script](https://github.com/vandermeerlab/vandermeerlab/blob/master/code-matlab/tasks/Alyssa_Tmaze/beta/SCRIPT_Manually_Identify_SWRs.m).
* Batch script to run all sessions: [here](https://github.com/vandermeerlab/vandermeerlab/blob/master/code-matlab/tasks/Alyssa_Tmaze/MASTER_Generate_Tmaze_Candidates.m)

Alyssa built a very nice framework for quantifying and comparing detector accuracy (including to gold-standard human ratings):
* [RippleDetection](https://github.com/vandermeerlab/vandermeerlab/tree/Ripple/code-matlab/tasks/RippleDetection)
* [Example script to compare 2 detectors](https://docs.google.com/document/d/1JhP2T-BUQcnz6gpgPF9h9UukrrmhOk2B_ynbmnygvWc/edit)

Current open issues:
* We don't currently take advantage of a "control" input that contains no SWRs. In principle this could apply to any SWR detector; where best to add this functionality?
* "Consensus" SWR detection (e.g. as in Yu et al. 2017) is currently implemented in a [separate script](https://github.com/vandermeerlab/vandermeerlab/blob/Ripple/code-matlab/tasks/RippleDetection/scripts/ConsensusSWR_draft2.m) when it in principle could/should also apply to any detector.

List of possible tasks:
* Generate some human-annotated data to serve as testing data for comparing/selecting the "best" detector (easy).
* Compare detector performance as a function of threshold on a few example sessions (easy-ish, but requires some annotated sessions -- maybe some already exist somewhere?)
* Make nice functions for getting SpikeGadgets LFP data into lab codebase format (medium, requires looking at example LoadCSC() and following that format)
* Discuss possible APIs (new functions/edit existing functions? inputs, outputs, options) for adding functionality described in "open issues" above