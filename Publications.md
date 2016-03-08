The following lists contain a selection of peer-reviewed publications by the [Institute
for Software & Systems Engineering (ISSE)](http://www.isse.de) that are relevant in the
context of model-based safety analysis in general and S# in particular.

Publications about S#
---------------------

- [Habermaier, A., Eberhardinger, B., Seebach, H., Leupolz, J., Reif, W.: Runtime Model-Based Safety Analysis of Self-Organizing Systems with S#. In: Self-Adaptive and Self-Organizing Systems Workshops (2015)](http://dx.doi.org/10.1109/SASOW.2015.26)

  _Abstract_: Self-organizing systems present a challenge for model-based safety analysis
  techniques: At design time, the potential system configurations are unknown, making it
  necessary to postpone the safety analyses to runtime. At runtime, however, model
  checking based safety analysis techniques are often too time-consuming because of the
  large state spaces that have to be analyzed. Based on the S# framework's support for
  runtime model adaptation, we modularize runtime safety analyses by splitting them into
  two parts, modeling and analyzing the self-organizing and non-self-organizing parts
  separately. With some additional heuristics, the resulting state space reduction
  facilitates the use of model checking based safety analysis techniques to analyze the
  safety of self-organizing systems. We outline this approach on a self-organizing
  production cell, assessing the self-organization's impact on the overall safety of the
  system.

- [Habermaier, A., Leupolz, J., Reif, W.: Executable Specifications of
Safety-Critical Systems with S # . In: Dependable Control of Discrete Systems,
pp. 60–65. IFAC (2015)](http://dx.doi.org/10.1016/j.ifacol.2015.06.471)

  _Abstract_: Model-based safety analysis techniques use formal methods to rigorously
  assess the risks associated with safety-critical systems. The adequacy of the results
  obtained from those formal techniques, however, is greatly influenced by the quality and
  comprehensibility of the underlying formal models. We introduce our S# modeling
  framework (pronounced "safety sharp"), an executable, systematic, high-level
  specification language and tool suite specifically designed for the convenient modeling
  and formal analysis of safety-critical systems. This paper shows how S# facilitates and
  improves model simulation, debugging, and testing during all stages of the development
  of such systems.

## Other Relevant Publications

- [A. Habermaier, M. Güdemann, F. Ortmeier, W. Reif, and G. Schellhorn. The ForMoSA
Approach to Qualitative and Quantitative Model-Based Safety Analysis. In Railway
Safety, Reliability, and Security, pages 65–114. IGI Global, 2012.](http://www.igi-global.com/chapter/formosa-approach-qualitative-quantitative-model/66668)

  _Abstract_: This chapter presents ForMoSA (FORmal MOdels and Safety Analysis), an
  integrated approach for the safety assessment of safety-critical embedded systems. The
  approach brings together the best of engineering practice, formal methods, and
  mathematics: traditional safety analysis, temporal logics and verification, as well as
  statistics and optimization. These three orthogonal techniques cover three different
  aspects of safety: fault tolerance, functional correctness, and quantitative analysis.
  The ForMoSA approach combines these techniques to assess system safety in a structured
  and formal way. Furthermore, the tight combination of methods from different analysis
  domains results in mutual benefits. The combined approach yields results which cannot be
  produced by any single technique on its own. The methodology was applied to several case
  studies from different industrial domains. One of them is an autonomous control of level
  crossings using radio-based communication, which is used in this chapter to describe the
  individual steps of the ForMoSA methodology.

- [Ortmeier, F., Reif, W., Schellhorn, G.: Deductive Cause-Consequence Analysis (DCCA). In:
Proc. 16 th IFAC World Congress. Elsevier (2006)](http://www.isse.uni-augsburg.de/publications/reif/2005-dcca_ifac/)

  _Abstract_: In this paper we present a new form of formal safety analysis: deductive
  cause-consequence analysis (DCCA). Deductive Cause-Consequence Analysis is a way to use
  formal methods for safety analysis. It substitutes error-prone informal reasoning by
  mathematical proofs. DCCA allows to rigorously prove whether a failure on component
  level is the cause for system failure or not. DCCA is a formal generalization of the two
  most common safety analysis techniques: failure modes and effects analysis (FMEA) and
  fault tree analysis (FTA). We apply the method to a real world case study: the height
  control in the Elbe-tunnel in Hamburg. This shows how formal safety analysis with DCCA
  helps identifying design flaws and weaknesses in a real-world industrial system.
