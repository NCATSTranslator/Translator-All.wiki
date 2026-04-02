**Description**: 
- The **S**ubclass-hierarchy **K**n**O**wledge **P**ropagation **E**ngine (**SKOPE**) is a simple reasoning engine that performs a specific type of inference - the propagation of knowledge annotated to a specific term or class in a hierarchical terminology or ontology to a parent class in the hierarchy. 
- For example, when a source reports that _"Metformin treats Type I Diabetes Mellitus"_, SKOPE will logically entail that "_Metformin treats Diabetes Mellitus_" (the parent class of Type I Diabetes Mellitus in the MONDO disease ontology that supports the data) - and instantiate this inferred statement/edge. 
- More formally: 
    - **Premise 1:**    `"Metformin treats Type I Diabetes Mellitus"` 
    - **Premise 2**:    `"Type I Diabetes Mellitus subclass of Diabetes Mellitus"`
    - **Entailment**:   `"Metformin treats Diabetes Mellitus"`

- This is a valid ontological entailment under a **'some-some'** interpretation of knowledge assertions - i.e. asserting that Metformin treats a class/category of diseases like 'Diabetes Mellitus' means that there are at least **some cases** in which this drug can treat **some instance or form** of the disease (not that the drug treats every form or instance of the disease).  
- This type of knowledge propagation is important for retrieving relevant results for queries of data where knowledge is annotated to concepts at different levels of an underlying hierarchical terminology or ontology. Without SKOPE, queries for drugs that may treat Diabetes Mellitus would not return Metformin if this assertion were only explicitly reported at the level of 'Type I Diabetes Mellitus'.  

