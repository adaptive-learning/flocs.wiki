### To Read
* Elo systém a modelování času řešení (Libor Vaněk, DP na FI)

-----

### Student Modeling Based on Problem Solving Times

* Radek Pelánek, Petr Jarušek
* link: http://link.springer.com/article/10.1007%2Fs40593-015-0048-x
* shorter version: [Analysis of Simple Model to Problem Solving Times](http://www.fi.muni.cz/~xpelanek/publications/its12.pdf)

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

-----

### A Web Based Intelligent Tutoring System for Computer Programming

* Butz, Hua, Maguire; 2004
* http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=1410798

##### Content
* 29 concepts, 43 prerequisites (-> DAG)
* student model: Bayes network (each concept is known/unknown with some probability)
* after each concept (= reading article about the concept), student can self-report that he understands, doesn't understand or don't know (in that case, a quiz is used to determine if he understands)
* student can freely navigate between concepts, the system just shows soft recommendation for each concept: already known, ready to learn, not ready to learn (traffic light colors)
* already known: p(known | evidence) > 0.7
* ready to learn: p(known | evidence) < 0.7 and all prerequisites are "already known"
* system also can generate minimum prerequisite knowledge (sequence of concepts) for any concept which is "not ready to learn" but a student wants to learn

##### Observations
* possibility of using DAG to model concepts and their relationship
* possibility of using Bayes network as a model of student (but the assumption of known|unknown discrete states is not met in our settings)
* sometimes, students know what they want to learn; useful feature can be to generate a learning sequence towards a concept selected by a student (minimum prerequisite knowledge sequence)

-----

### Analýza a vývoj výučbových programátorských úloh

* bachelor thesis of Marek Klučár
* https://is.muni.cz/th/374069/fi_b/bp.pdf

##### Content
* Robotanik in Problem Solving Tutor
* canonical solutions
* analysis of difficulty (what makes some tasks more difficult, e.g. length of the solution, number of conditions, recursion depth, length of Robotanik's path, number of canonical solutions)

-----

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

-----

### Generating Hints for Programming Problems Using Intermediate Output

* Barry Peddycord, Andrew Hicks, Tiffany Barnes; 2014
* http://educationaldatamining.org/EDM2014/uploads/procs2014/long%20papers/92_EDM-2014-Full.pdf

##### Content
* worlstate (output) vs. codestate (code snapshot)
* how to generate hint in any state (worldstate/codestate) using data of students which have successfully solved the task
* too many codestates (-> normalization and canonization; or use worldstates)

##### Observations
* in future, we should have a hint button (and possibly, if the student is not able to solve the task for a long time, remind him of the hint button)
* how can hints be presented in our system? (maybe: partial path to take, a block to use)

-----

### Articles not worth reading (for us)

* Integrated Intelligent Feedback into Block Programming Environments