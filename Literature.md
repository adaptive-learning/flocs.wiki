### Student Modeling Based on Problem Solving Times

* Radek Pelánek, Petr Jarušek
* http://link.springer.com/article/10.1007%2Fs40593-015-0048-x

##### Content
* timing information as the only measure of student performance (as in Problem Solving Tutor)
* model of problem solving times (assumes an exponential relationship between a problem solving skill and time to solve a problem)
* including multidimensional skill and learning
* how to estimate parameters of the model (e.g. by stochastic gradient descent, incl. pseudocode)
* how to deal with cold start problem
* evaluation of predictions
* automatic detection of concepts

##### Observations
* showing predicted problem solving time to user as a motivational element (suitable challenge -> supports a state of flow)
* tip for gradual start: create estimates of problem solving times (manually or using some heuristic from the content of the task) and add several fake users to the system with these estimated solving times
* another tip for start: fix some parameters at the beginning and start using them only after there is enough data (when the predictions of more complex model become better than the simple model with fixed parameters)



### Analýza a vývoj výučbových programátorských úloh

* bachelor thesis of Marek Klučár
* https://is.muni.cz/th/374069/fi_b/bp.pdf

##### Content
* Robotanik in Problem Solving Tutor
* canonical solutions
* analysis of difficulty (what makes some tasks more difficult, e.g. length of the solution, number of conditions, recursion depth, length of Robotanik's path, number of canonical solutions)


### Developing Intelligent Programming Tutors for Novice Programmers

* Nelishia Pillay, 2003
* http://dl.acm.org/citation.cfm?id=782986

##### Content
* 1:1 tutoring is ideal, but not economically feasible
* solution: ITS, problem: usually also high cost (lack of shareable, reusable components)
* functions of ITS (how to help a student): assist (help, give hints), show them analysis of their errors, give them suitable problems (outer loop)
* propose generic architecture (contains e.g. visualization module, pedagogical module, ... - each module is described)

##### Observations
* (clear) visualization (of algorithms, errors, etc.) is crucial