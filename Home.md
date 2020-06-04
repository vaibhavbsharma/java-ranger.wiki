# Java Ranger Source Code Navigation

* Java Ranger (JR) avoids path explosion by summarizing fragment of code into a constraint that can be added on the path condition. 

* The VeritestingListener class is the entry point of Java Ranger. Through this listener, JR intercepts symbolic branch instructions and attempts to path-merge them by summarizing them as a constraint to be added on the path condition.
 
* Main JR transformations happen in FixedPointWrapper Class, which iterates through different transformations until a fixed point on the summary is reached.
 
* JR also implements the single-path cases (called SPFCases in the implementation) through StaticChoiceGenerator, which allows JR to explore unsummarized behaviors of the region.
 
* JR has two instances of the region, a StaticRegion and a DynamicRegion. StaticRegion includes no runtime information and DynamicRegion is where instantiation-time information is found.
 Initially, JR creates the StaticRegion representing the fragment of the code that is about to be executed, this is done through the JITAnalysis. All Static Regions encounter are cached into VeritestingMain.veriRegions HashMap.
 
* JR then applies different transformations on it using the FixedPointWrapper, to turn the static region into a dynamic one, and finally to turn the dynamic region into a constraint.
 
* Finally, JR decides which parts have not completely been summarized and creates a choice for them using StaticBranchChoiceGenerator.

 * For more information please refer to the Java documentation of JR found here: [https://vaibhavbsharma.github.io/java-ranger/docs/index.html](https://vaibhavbsharma.github.io/java-ranger/docs/index.html). 