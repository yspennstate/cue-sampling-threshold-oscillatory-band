# The sampling threshold for a real oscillatory band in the circular unitary ensemble

Yitzchak Shmalo. Paper: [cue-sampling.pdf](cue-sampling.pdf).

The paper samples the real part of a band of M consecutive frequencies, with a carrier of order N, plus a real
polynomial of degree below K, at the eigenangles of a Haar unitary matrix of size N. The empirical L1 and L2 norms
control both components, with probability tending to one, exactly when M = O(N / log N) and K = o(sqrt N). This
answers in the negative the question whether M of order N / sqrt(log N) is allowed for this ensemble, posed as open
question 2 of "How many thermal amplitudes can be moved at once?". It does not decide which displacements are
attainable, which is a separate question there.

The proofs have not been checked by a mathematician or a proof assistant. To build the paper, run
`tectonic cue-sampling.tex` or `pdflatex cue-sampling.tex` twice.
