Experimental results for online strong-nonblocking verification

This data-only extract supports Tables V, VI, and IX, Fig. 9, and the
change-level summaries in Supplementary Table S1. It contains observations
and summaries for checking reported results. It does not contain software,
model files, synthesis costs, ablation runs, or complete execution traces.

MCC benchmarks
--------------
MCC/cases.csv has one row per case (115 semantic changes and 468 structural
mutations). Use case_id as the identifier. The instance column gives a
parent instance label within the workload and family. The baseline models
come from the Model Checking Contest (https://mcc.lip6.fr/), 2019 for GRA
(GlobalResAllocation) and FR (FamilyReunion), 2021 for UCR (UtilityControlRoom).
The study defined the changes and task contracts. Structural change codes
G, T, A_IN, A_OUT, and P refer to guards, transitions, input arcs, output
arcs, and places. The verdict describes the changed model. In the structural
workload, blocking already existed on the FR parent instances.

Table V. Count SAFE and UNSAFE as decisions. Keep NOT_CERTIFIED and blank
verdicts (no binary result recorded) in the denominator. For overlap counts,
a case is covered by the baselines if any one of them decided it.

Table VI. Each _us field is the median online latency in microseconds over
30 requests on a decided case. A blank excludes that measurement from the
timing analysis. Keep joint_timing = 1 for the four-method comparison
(61 semantic and 51 structural cases). Divide by 1000 for milliseconds.
Compute the baseline-to-Proposed ratio within each case before taking
quartiles. Use linear interpolation between sorted values at index
(n - 1) times the target probability, starting at index zero.

MCC/by_change.csv reports per-method summaries for 23 groups in Table S1.
N counts cases. The safe, unsafe and nc columns describe Proposed. The
_decided and _timed counts can differ. The _us entries are medians over
each method's timed cases. Convert baseline values to milliseconds for
Table S1. Work columns are medians of the total markings across VerifyPN
queries, Min-Max BRG basis markings and TNBV post-change states, respectively.

Digital twin experiments
------------------------
DT/conditions.csv identifies 22 conditions by station count and scenario.
The quota counts shared permits, tasks counts task contracts, policy
identifies the rule, and full_states counts markings found by Full.
The verdict describes the candidate rule in that condition. Busy applies
only from three stations onward.

DT/replays.csv contains 30 measured requests per condition and method
(3300 rows). Latency is in milliseconds, excluding registration, OPC UA
communication and controller scans. For Fig. 9, compute a median per
condition and method, then take the median across Entry, Exit and Late
for each station count. Use the same three conditions for full_states.

DT/closed_loop.csv contains 110 distinct trials from two batches, one per
condition and method. The field id identifies a trial. For Table IX, use
scans when expired = 0. An expiry (expired = 1) records the 20-scan
deadline, not the computation time. The final verifier verdict can be
correct even if it arrives too late. The decision column records the PLC
outcome. NOT_AUTHORIZED means the rule change lacked authorization.
