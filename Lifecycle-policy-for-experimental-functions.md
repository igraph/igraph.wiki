These are guidelines rather than a strict policy. This document is for the reference of the igraph team, and not intended as a promise to external users.

 - _Experimental_ means that we reserve the right to change API or behaviour at any time; changes may happen at any time, even in patch versions, but we will generally make the effort to restrict changes to minor release.
 - All newly added functions will be _experimental_ by default for at least one 1.x release. 
 - We aim to drop the _experimental_ marker in either the next minor release or within 3 month, whichever comes later (unless there's a reason to keep it).
 - Aim to expose _experimental_ functions in high-level interfaces as soon as possible, otherwise they will not get the testing that gives us the confidence to finalize them.