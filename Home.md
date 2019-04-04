[Denis E & Alex G] Exploring the new MNE functional connectivity estimator.

We have recently added the critically acclaimed and popular
orthogonalized power envelope estimator to MNE:
https://martinos.org/mne/dev/auto_examples/connectivity/plot_mne_inverse_envelope_correlation.html
This method quantifies the correlation in fluctuations of oscillatory
signals and is commonly used to compare MEG resting state to fMRI and
is said to lead to reproducible results.  Moreover, it uses
orthogonalization to mitigate the impact of instantaneous, often
spurious, connections.
Goal of this project would be to analyze a set of MEG datasets from
the Cam-CAN dataset using the power envelopes.  Can we find
characteristic age-related alterations of the correlation structure in
the alpha (8-12Hz) and beta (15-30Hz) frequency bands?  How large is
the uncertainty of estimated connections in different frequency band?
Can we use simulations to estimate in specific subjects, how well the
method filters out spurious connections?
How does standard bi-variate orthogonalization compare to multivariate
orthogonalization, say through QR decomposition.
Dataset: Cam-CAN