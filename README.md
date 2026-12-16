<div align="center">

<h1>Cambridge Mathematics (BA/MMath) Self-Study Guide</h1>

<p>:mortar_board: A free, self-taught path through the whole Cambridge Mathematical Tripos: Parts IA, IB, II and Part III (MMath).</p>

<p>
<img alt="Tripos" src="https://img.shields.io/badge/Tripos-IA%20%7C%20IB%20%7C%20II%20%7C%20III-1f3a5f.svg">
<img alt="Duration" src="https://img.shields.io/badge/duration-24%20months-2e7d32.svg">
<img alt="Effort" src="https://img.shields.io/badge/effort-30%20h%2Fweek-ef6c00.svg">
<img alt="Cost" src="https://img.shields.io/badge/cost-free-blue.svg">
<img alt="License" src="https://img.shields.io/badge/license-MIT-lightgrey.svg">
</p>

</div>

# Contents

- [Summary](#summary)
- [How the Tripos works](#how-the-tripos-works)
- [Master resources](#master-resources)
- [Curriculum](#curriculum)
- [Computational projects (CATAM)](#computational-projects-catam)
- [Research: dissertations, essays and papers](#research-dissertations-essays-and-papers)
- [Study plan and calendar](#study-plan-and-calendar)
- [Reading list](#reading-list)
- [Free video lectures](#free-video-lectures)
- [Track your progress](#track-your-progress)
- [License](#license)

# Summary

This repository is a **complete education in mathematics to Cambridge MMath standard**, built entirely from free materials.
It follows the official syllabus of the [Cambridge Mathematical Tripos](https://www.undergraduate.study.cam.ac.uk/courses/mathematics-ba-hons-mmath)
course by course. For each course it lists typeset lecture notes, example sheets, past exam papers, matching free video lectures from MIT, Harvard,
Oxford, Berkeley and YouTube, and a recommended book.

It is designed for a self-learner who already has a technical degree or PhD and wants the depth of a Cambridge mathematician,
with research outputs (a Part II dissertation, a Part III essay and journal papers) at the end.

**Resources must**:
- Match the official Cambridge [Schedules of Lecture Courses](https://www.maths.cam.ac.uk/undergrad/course/schedules.pdf) (see [curricular guidelines](CURRICULAR_GUIDELINES.md))
- Be free to access (books are the exception, and free editions are marked)
- Come with problems: every course is studied through its example sheets and past Tripos questions, not just by reading

**Duration.** 24 months at 30 hours a week (about 3,100 hours). See the [study plan](STUDY_PLAN.md).
A 3-year version at 20 hours a week covers the same ground.

**Cost.** Free. Some recommended books cost money; a library or inter-library loan covers them.

**Process.**
- Work through the curriculum in order: Part IA, then IB, then II, then III. Courses are sorted by prerequisites.
- **Part IA and IB are required.** Take every course.
- **Part II**: the [pathway](#part-ii) lists 22 courses (pure and applied) chosen for an applied-analysis, statistics and physics-informed ML profile.
  The [other Part II courses](#other-part-ii-courses) are electives.
- **Part III**: take the 8 [pathway courses](#part-iii-mmath) and write the essay. The [full 2026-27 list](PART_III_COURSES.md) shows every option.
- **The study loop for every course:** read the schedule → work through the notes → do the four example sheets → attempt past Tripos questions
  under timed conditions → write a one-page summary in LaTeX ([template](templates/course_notes.tex)).

**Content policy.** Lecture notes and example sheets belong to their authors. This repository links to them and does not copy them.
Share your own solutions only where the course or author allows it.

**[How to contribute](CONTRIBUTING.md)** · **[Getting help](HELP.md)** · **[FAQ](FAQ.md)**

# How the Tripos works

You can rebuild the whole Cambridge Mathematical Tripos for free. Use the official syllabus and past papers, unofficial typeset lecture notes, and open video courses from MIT, Harvard and Oxford. The degree is a 3-year BA, with an optional 4th year (Part III) that leads to the MMath ([course page](https://www.undergraduate.study.cam.ac.uk/courses/mathematics-ba-hons-mmath)).

| Part | Year | What you study | Assessment |
| --- | --- | --- | --- |
| IA | 1 | 8 core courses: groups, analysis, probability, vector calculus, dynamics and relativity, and more | Written exams |
| IB | 2 | About 15 options, deepening IA, plus computational projects (CATAM) | Exams + CATAM reports |
| II | 3 | About 37 options (10 C-courses, 27 D-courses), usually 8 to 10 taken, plus 30+ CATAM projects | Exams (modular from 2027-28) + CATAM |
| III | 4 (MMath) | About 75 to 80 graduate-level options, usually 6 to 8, plus a research essay from 100+ titles | Exams + essay |

**Official documents to download first**

- [Schedules of Lecture Courses](https://www.maths.cam.ac.uk/undergrad/course/schedules.pdf): the formal syllabus for every IA, IB and II course, with recommended books.
- Guides to Courses: [Part IA](https://www.maths.cam.ac.uk/system/files/coursesia.pdf), [Part IB](https://www.maths.cam.ac.uk/undergrad/files/coursesIB.pdf), [Part II](https://www.maths.cam.ac.uk/undergrad/files/coursesII.pdf). These are informal descriptions of each course.
- [Part III Guide to Courses](https://www.maths.cam.ac.uk/postgrad/part-iii/part-iii-guide-courses) and the [Part III Handbook 2025-26](https://www.maths.cam.ac.uk/postgrad/part-iii/files/Part%20III%20Handbook%202025-26.pdf).
- [Lecture lists](https://www.maths.cam.ac.uk/undergrad/node/35): which course runs in which term, and who teaches it.

# Master resources

Three collections between them cover almost every Tripos course. Start with Dexter Chua's typeset notes, then check them against the Faculty's own list and use the past papers.

| Library | Covers | Link |
| --- | --- | --- |
| Dexter Chua's notes | IA, IB, II and many Part III courses; typeset, with example sheets | [dec41.user.srcf.net/notes](https://dec41.user.srcf.net/notes) · [LaTeX source on GitHub](https://github.com/dalcde/cam-notes) |
| Faculty notes page | Lecturers' official notes (Körner, Tong, Weber, Norris, Carne and others) | [maths.cam.ac.uk lecture notes](https://www.maths.cam.ac.uk/undergrad/node/23) |
| The Archimedeans | IA to III, archived notes | [archim.org.uk](https://archim.org.uk/lecturenotes/part_ia.html) |
| Gareth Taylor | Parts II and III | [tartarus.org/gareth/maths/notes](http://tartarus.org/gareth/maths/notes/) |
| Other student collections | Sky Wilshaw, Adam Kelly (IA/IB), Bhavik Mehta (II/III), King Ming Lam (IA/IB) | listed at [ak1089.github.io](https://ak1089.github.io/maths/notes) |
| David Tong (DAMTP) | Full textbooks for Dynamics, Vector Calculus, EM, QM, Classical Dynamics, Statistical Physics, GR, Cosmology, QFT, String Theory | [damtp.cam.ac.uk/user/tong/teaching.html](https://www.damtp.cam.ac.uk/user/tong/teaching.html) |
| Stephen Cowley (DAMTP) | Vectors & Matrices, Vector Calculus, Numerical Analysis, Waves, Perturbation Methods | [damtp.cam.ac.uk/user/sjc1/teaching](https://www.damtp.cam.ac.uk/user/sjc1/teaching/) |
| Example sheets | DPMMS (pure) and DAMTP (applied) sheets, linked from the Faculty page | [Faculty resources](https://www.maths.cam.ac.uk/undergrad/node/23) |
| Past Tripos papers | IA, IB and II, every year from 2001 | [maths.cam.ac.uk/undergrad/pastpapers](https://www.maths.cam.ac.uk/undergrad/pastpapers) |
| Oxford course pages | Most Oxford lecture notes and problem sheets are public on Moodle via guest access | [courses.maths.ox.ac.uk](https://courses.maths.ox.ac.uk/course/index.php) |

Notes from older years may not match the current syllabus. Always check a topic against the [Schedules](https://www.maths.cam.ac.uk/undergrad/course/schedules.pdf) before you rely on it.

# Curriculum

The curriculum follows the four Parts of the Tripos:

- [Part IA](#part-ia) (Year 1, 8 courses)
  - [Numbers and Sets](#numbers-and-sets)
  - [Groups](#groups)
  - [Vectors and Matrices](#vectors-and-matrices)
  - [Differential Equations](#differential-equations)
  - [Analysis I](#analysis-i)
  - [Probability](#probability)
  - [Vector Calculus](#vector-calculus)
  - [Dynamics and Relativity](#dynamics-and-relativity)
- [Part IB](#part-ib) (Year 2, 14 courses)
  - [Linear Algebra](#linear-algebra)
  - [Analysis and Topology](#analysis-and-topology)
  - [Methods](#methods)
  - [Quantum Mechanics](#quantum-mechanics)
  - [Markov Chains](#markov-chains)
  - [Groups, Rings and Modules](#groups-rings-and-modules)
  - [Complex Analysis or Complex Methods](#complex-analysis-or-complex-methods)
  - [Geometry](#geometry)
  - [Electromagnetism](#electromagnetism)
  - [Fluid Dynamics (IB)](#fluid-dynamics-ib)
  - [Numerical Analysis (IB)](#numerical-analysis-ib)
  - [Statistics](#statistics)
  - [Variational Principles](#variational-principles)
  - [Optimisation](#optimisation)
- [Part II](#part-ii) (Year 3, 22 pathway courses + electives)
  - [Probability and Measure](#probability-and-measure)
  - [Linear Analysis](#linear-analysis)
  - [Galois Theory](#galois-theory)
  - [Dynamical Systems](#dynamical-systems)
  - [Numerical Analysis (II)](#numerical-analysis-ii)
  - [Principles of Statistics](#principles-of-statistics)
  - [Number Theory](#number-theory)
  - [Graph Theory](#graph-theory)
  - [Asymptotic Methods](#asymptotic-methods)
  - [Fluid Dynamics (II)](#fluid-dynamics-ii)
  - [Mathematical Biology](#mathematical-biology)
  - [Mathematics of Machine Learning](#mathematics-of-machine-learning)
  - [Applied Probability](#applied-probability)
  - [Statistical Modelling](#statistical-modelling)
  - [Analysis of Functions](#analysis-of-functions)
  - [Differential Geometry](#differential-geometry)
  - [Representation Theory](#representation-theory)
  - [Algebraic Topology](#algebraic-topology)
  - [Statistical Physics](#statistical-physics)
  - [Waves](#waves)
  - [Further Complex Methods](#further-complex-methods)
  - [Integrable Systems](#integrable-systems)
  - [Other Part II courses](#other-part-ii-courses)
- [Part III (MMath)](#part-iii-mmath) (Year 4, 8 pathway courses + essay)
  - [Analysis of Partial Differential Equations](#analysis-of-partial-differential-equations)
  - [Elliptic Partial Differential Equations](#elliptic-partial-differential-equations)
  - [Stochastic Calculus](#stochastic-calculus)
  - [Spectra, Algorithms, and Data in Infinite Dimensions](#spectra-algorithms-and-data-in-infinite-dimensions)
  - [Mathematical Methods in Data Science](#mathematical-methods-in-data-science)
  - [Modern Statistical Methods](#modern-statistical-methods)
  - [Applied Analysis](#applied-analysis)
  - [Concentration Inequalities](#concentration-inequalities)

## Part IA

All Part IA courses are **required**. Part IA is the foundation: proof, algebra, analysis, probability and applied methods.

### Numbers and Sets
Your first course in proof. It teaches how mathematicians define objects, state results and prove them, using elementary number theory, sets, functions and countability as the material.

**Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q1

**Topics covered:**
`Proof and logic`
`Sets and functions`
`Induction`
`Primes and modular arithmetic`
`Euclid's algorithm`
`Real numbers`
`Countability`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 7 h/week | [A-level Maths + Further Maths](https://www.maths.cam.ac.uk/undergrad/admissions/files/workbook.pdf)
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | [A-level Maths + Further Maths](https://www.maths.cam.ac.uk/undergrad/admissions/files/workbook.pdf)
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[MIT 6.042J Mathematics for Computer Science (videos + problem sets)](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/) | Video | 5 weeks | alongside | none
[Velleman, *How to Prove It*](https://openlibrary.org/search?q=How+to+Prove+It+Velleman) | Book | 5 weeks | alongside | none

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Groups
An introduction to abstract algebra through symmetry. You meet groups, subgroups, homomorphisms and the first big theorems (Lagrange and the isomorphism theorems), with permutation and matrix groups as the running examples.

**Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q1

**Topics covered:**
`Axioms and examples`
`Subgroups and cosets`
`Lagrange's theorem`
`Homomorphisms`
`Permutation groups`
`Group actions`
`Möbius group`
`Matrix groups`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 7 h/week | [A-level Maths + Further Maths](https://www.maths.cam.ac.uk/undergrad/admissions/files/workbook.pdf)
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | [A-level Maths + Further Maths](https://www.maths.cam.ac.uk/undergrad/admissions/files/workbook.pdf)
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Harvard Math E-222 Abstract Algebra, Benedict Gross (lectures 1-10)](https://cosmolearning.org/courses/abstract-algebra) | Video | 5 weeks | alongside | none
[Armstrong, *Groups and Symmetry*](https://link.springer.com/book/10.1007/978-1-4757-4034-9) | Book | 5 weeks | alongside | none

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Vectors and Matrices
The computational side of linear algebra: complex numbers, vectors in R^3 and C^n, matrices, determinants, eigenvalues and diagonalisation. It is the toolkit for almost every applied course after it.

**Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q1

**Topics covered:**
`Complex numbers`
`Vector algebra and suffix notation`
`Linear maps and matrices`
`Determinants`
`Eigenvalues and eigenvectors`
`Diagonalisation`
`Quadratic forms`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 7 h/week | [A-level Maths + Further Maths](https://www.maths.cam.ac.uk/undergrad/admissions/files/workbook.pdf)
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | [A-level Maths + Further Maths](https://www.maths.cam.ac.uk/undergrad/admissions/files/workbook.pdf)
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Cowley, Vectors and Matrices notes](http://www.damtp.cam.ac.uk/user/sjc1/teaching/VandM/notes.pdf) | Notes | 5 weeks | alongside | none
[MIT 18.06 Linear Algebra, Gilbert Strang](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) | Video | 5 weeks | alongside | none

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Differential Equations
Methods for solving ordinary differential equations and difference equations, with an introduction to stability, phase planes and simple partial differential equations.

**Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q1

**Topics covered:**
`First-order ODEs`
`Linear ODEs with constant coefficients`
`Forced systems and resonance`
`Series solutions`
`Phase-plane analysis`
`Stability`
`Introductory PDEs`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 7 h/week | [A-level Maths + Further Maths](https://www.maths.cam.ac.uk/undergrad/admissions/files/workbook.pdf)
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | [A-level Maths + Further Maths](https://www.maths.cam.ac.uk/undergrad/admissions/files/workbook.pdf)
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[MIT 18.03 Differential Equations, Arthur Mattuck](https://www.ocw.mit.edu/courses/18-03-differential-equations-spring-2010/video_galleries/video-lectures) | Video | 5 weeks | alongside | none
[Dalziel, Part IA Differential Equations notes](http://www.damtp.cam.ac.uk/lab/people/sd103/lectures/part1a/) | Notes | 5 weeks | alongside | none

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Analysis I
Rigorous calculus. You prove why limits, continuity, differentiation and integration work, starting from the axioms of the real numbers. This is the course most self-learners find hardest, so give it the most time.

**Term:** Lent · **Lectures:** 24 · **Study-plan quarter:** Q1

**Topics covered:**
`Limits and convergence`
`Completeness of R`
`Series and convergence tests`
`Continuity`
`Differentiability and mean value theorems`
`Power series`
`Riemann integration`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 6 weeks | 9 h/week | Numbers and Sets
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 6 weeks | included | Numbers and Sets
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Körner, Analysis I notes](http://www.dpmms.cam.ac.uk/~twk/C5.pdf) | Notes | 6 weeks | alongside | Numbers and Sets
[MIT 18.100A Real Analysis, Casey Rodriguez](https://ocw.mit.edu/courses/18-100a-real-analysis-fall-2020/) | Video | 6 weeks | alongside | proof basics
[Lebl, *Basic Analysis I* (free)](https://www.jirka.org/ra/) | Book | 6 weeks | alongside | proof basics

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Probability
Probability as mathematics: axioms, discrete and continuous random variables, generating functions, limit theorems and an introduction to random walks.

**Term:** Lent · **Lectures:** 24 · **Study-plan quarter:** Q1

**Topics covered:**
`Axioms and combinatorics`
`Conditional probability and independence`
`Discrete distributions`
`Generating functions`
`Continuous distributions`
`Law of large numbers`
`Central limit theorem`
`Branching processes`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 6 weeks | 6 h/week | [A-level Maths + Further Maths](https://www.maths.cam.ac.uk/undergrad/admissions/files/workbook.pdf)
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 6 weeks | included | [A-level Maths + Further Maths](https://www.maths.cam.ac.uk/undergrad/admissions/files/workbook.pdf)
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Richard Weber, Probability notes](http://www.statslab.cam.ac.uk/~rrw1/prob/index.html) | Notes | 6 weeks | alongside | none
[Harvard Stat 110, Joe Blitzstein (videos, 250+ solved problems)](https://projects.iq.harvard.edu/stat110) | Video | 6 weeks | alongside | none

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Vector Calculus
Calculus in several variables: curves, surfaces, line, surface and volume integrals, and the integral theorems of Green, Gauss and Stokes, leading to Laplace's equation and tensors.

**Term:** Lent · **Lectures:** 24 · **Study-plan quarter:** Q1

**Topics covered:**
`Curves and line integrals`
`Grad, div and curl`
`Integral theorems`
`Orthogonal curvilinear coordinates`
`Laplace and Poisson equations`
`Cartesian tensors`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 6 weeks | 6 h/week | Vectors and Matrices
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 6 weeks | included | Vectors and Matrices
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[David Tong, Vector Calculus lecture notes](https://www.damtp.cam.ac.uk/user/tong/teaching.html) | Notes | 6 weeks | alongside | none
[MIT 18.02SC Multivariable Calculus](https://ocw.mit.edu/courses/18-02sc-multivariable-calculus-fall-2010/) | Video | 6 weeks | alongside | none

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Dynamics and Relativity
Newtonian mechanics made mathematical: particles, forces, orbits, rigid bodies and rotating frames, ending with special relativity.

**Term:** Lent · **Lectures:** 24 · **Study-plan quarter:** Q1

**Topics covered:**
`Newton's laws`
`Conservation laws`
`Orbits and central forces`
`Rotating frames`
`Systems of particles`
`Rigid bodies`
`Special relativity`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 6 weeks | 5 h/week | Differential Equations
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 6 weeks | included | Differential Equations
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[David Tong, Dynamics and Relativity notes](http://www.damtp.cam.ac.uk/user/tong/relativity.html) | Notes | 6 weeks | alongside | none
[MIT 8.01 Classical Mechanics](https://ocw.mit.edu/search/?q=8.01+classical+mechanics) | Video | 6 weeks | alongside | none

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.


## Part IB

All Part IB courses are **required**, except that you take one of Complex Analysis or Complex Methods.
Part IB deepens Part IA and is the gateway to Part II.

### Linear Algebra
Abstract linear algebra: vector spaces over any field, duality, bilinear forms, the Jordan normal form and inner-product spaces. Most later courses assume it.

**Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q2

**Topics covered:**
`Vector spaces and bases`
`Linear maps and rank-nullity`
`Dual spaces`
`Determinants`
`Endomorphisms and Jordan normal form`
`Bilinear and quadratic forms`
`Inner-product spaces and spectral theorem`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 6 weeks | 7 h/week | Vectors and Matrices, Groups
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 6 weeks | included | Vectors and Matrices, Groups
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Axler, *Linear Algebra Done Right*, 4th ed. (free)](https://linear.axler.net/) | Book | 6 weeks | alongside | IA
[MIT 18.700 Linear Algebra](https://ocw.mit.edu/search/?q=18.700) | Video/notes | 6 weeks | alongside | IA

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Analysis and Topology
Analysis in several variables and in abstract spaces: uniform convergence, metric spaces, completeness, the contraction mapping theorem and an introduction to topological spaces, compactness and connectedness.

**Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q2

**Topics covered:**
`Uniform convergence`
`Metric spaces`
`Completeness and contraction mapping`
`Topological spaces`
`Compactness`
`Connectedness`
`Differentiation in R^n`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 6 weeks | 8 h/week | Analysis I
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 6 weeks | included | Analysis I
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Körner, Analysis II notes](http://www.dpmms.cam.ac.uk/~twk/Anal.pdf) | Notes | 6 weeks | alongside | Analysis I
[Körner, Metric and Topological Spaces notes](http://www.dpmms.cam.ac.uk/~twk/Top.pdf) | Notes | 6 weeks | alongside | Analysis I

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Methods
The applied mathematician's toolkit for PDEs: Fourier series and transforms, Sturm-Liouville theory, Green's functions and separation of variables for the wave, heat and Laplace equations.

**Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q2

**Topics covered:**
`Fourier series`
`Sturm-Liouville theory`
`Separation of variables`
`Wave, heat and Laplace equations`
`Green's functions`
`Fourier transforms`
`Method of characteristics`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 6 weeks | 6 h/week | Differential Equations, Vector Calculus
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 6 weeks | included | Differential Equations, Vector Calculus
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[DAMTP Methods notes and examples](https://www.damtp.cam.ac.uk/user/examples/) | Notes + problems | 6 weeks | alongside | IA
[MIT 18.085 Computational Science and Engineering, Gilbert Strang](https://ocw.mit.edu/search/?q=18.085) | Video | 6 weeks | alongside | IA

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Quantum Mechanics
The mathematical formulation of quantum mechanics: the Schrödinger equation, operators and observables, the harmonic oscillator and the hydrogen atom. Fast-track it if physics is not your target.

**Term:** Michaelmas · **Lectures:** 16 · **Study-plan quarter:** Q2

**Topics covered:**
`Wavefunctions`
`Schrödinger equation`
`Operators and observables`
`Harmonic oscillator`
`Angular momentum`
`Hydrogen atom`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 4 h/week | Vectors and Matrices, Differential Equations
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Vectors and Matrices, Differential Equations
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[David Tong, Quantum Mechanics notes](https://www.damtp.cam.ac.uk/user/tong/teaching.html) | Notes | 4 weeks | alongside | IA
[MIT 8.04 Quantum Physics I](https://ocw.mit.edu/search/?q=8.04+quantum+physics) | Video | 4 weeks | alongside | IA

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Markov Chains
Discrete-time Markov chains: classification of states, hitting probabilities, recurrence and transience, invariant distributions and convergence to equilibrium.

**Term:** Michaelmas · **Lectures:** 12 · **Study-plan quarter:** Q2

**Topics covered:**
`Transition matrices`
`Communicating classes`
`Hitting times`
`Recurrence and transience`
`Invariant distributions`
`Convergence to equilibrium`
`Time reversal`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 3 weeks | 4 h/week | Probability
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 3 weeks | included | Probability
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Richard Weber, Markov Chains notes](http://www.statslab.cam.ac.uk/~rrw1/markov/index.html) | Notes | 3 weeks | alongside | Probability
[Norris, *Markov Chains*](https://openlibrary.org/search?q=Markov+Chains+Norris) | Book | 3 weeks | alongside | Probability

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Groups, Rings and Modules
The second algebra course: Sylow theorems, rings and ideals, unique factorisation, field extensions, and modules over principal ideal domains, which re-derives the Jordan normal form.

**Term:** Lent · **Lectures:** 24 · **Study-plan quarter:** Q2

**Topics covered:**
`Sylow theorems`
`Simple groups`
`Rings and ideals`
`Integral domains and UFDs`
`Polynomial rings`
`Modules over PIDs`
`Structure theorem`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 6 weeks | 7 h/week | Groups, Linear Algebra
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 6 weeks | included | Groups, Linear Algebra
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Körner, Rings notes](http://www.dpmms.cam.ac.uk/~twk/Rings.pdf) | Notes | 6 weeks | alongside | Groups
[Harvard Math E-222, Benedict Gross (rings and modules lectures)](https://cosmolearning.org/courses/abstract-algebra) | Video | 6 weeks | alongside | Groups

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Complex Analysis or Complex Methods
Functions of a complex variable: analyticity, Cauchy's theorem, Laurent series and residues, used to evaluate integrals and solve applied problems. Take one of the two versions; Complex Analysis is more rigorous.

**Term:** Lent · **Lectures:** 16 · **Study-plan quarter:** Q2

**Topics covered:**
`Analytic functions`
`Cauchy-Riemann equations`
`Cauchy's theorem and integral formula`
`Laurent series`
`Residue calculus`
`Conformal maps`
`Laplace and Fourier transforms (Methods)`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 5 h/week | Analysis I
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Analysis I
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Carne, Complex Analysis notes](http://www.dpmms.cam.ac.uk/~tkc/Complex_Analysis/Notes.pdf) | Notes | 5 weeks | alongside | Analysis I
[Körner, Complex Methods notes](http://www.dpmms.cam.ac.uk/~twk/CM.pdf) | Notes | 5 weeks | alongside | Analysis I
[Richard Borcherds, Complex Analysis (YouTube)](https://www.youtube.com/playlist?list=PL8yHsr3EFj537_iYA5QrvwhvMlpkJ1yGN) | Video | 5 weeks | alongside | Analysis I

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Geometry
Classical and non-Euclidean geometry: isometries, spherical and hyperbolic geometry, smooth surfaces, curvature and the Gauss-Bonnet theorem.

**Term:** Lent · **Lectures:** 16 · **Study-plan quarter:** Q3

**Topics covered:**
`Euclidean isometries`
`Spherical geometry`
`Hyperbolic geometry`
`Smooth surfaces`
`Geodesics`
`Gaussian curvature`
`Gauss-Bonnet`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 5 h/week | Analysis and Topology, Linear Algebra
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Analysis and Topology, Linear Algebra
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Carne, Geometry notes](http://www.dpmms.cam.ac.uk/~tkc/Geometry/Notes.pdf) | Notes | 5 weeks | alongside | IA
[Wilson, *Curved Spaces*](https://openlibrary.org/search?q=Curved+Spaces+Wilson) | Book | 5 weeks | alongside | IA

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Electromagnetism
Maxwell's equations from first principles: electrostatics, magnetostatics, induction and electromagnetic waves, as an application of vector calculus.

**Term:** Lent · **Lectures:** 16 · **Study-plan quarter:** Q3

**Topics covered:**
`Maxwell's equations`
`Electrostatics`
`Magnetostatics`
`Induction`
`Electromagnetic waves`
`Special relativity and EM`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 4 h/week | Vector Calculus, Dynamics and Relativity
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Vector Calculus, Dynamics and Relativity
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[David Tong, Electromagnetism notes](https://www.damtp.cam.ac.uk/user/tong/teaching.html) | Notes | 4 weeks | alongside | IA
[MIT 8.02 Electricity and Magnetism](https://ocw.mit.edu/search/?q=8.02+electricity+magnetism) | Video | 4 weeks | alongside | IA

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Fluid Dynamics (IB)
How fluids move: kinematics, the Euler and Navier-Stokes equations, potential flow, vorticity and simple viscous flows. It underpins blood-flow and bioreactor modelling.

**Term:** Lent · **Lectures:** 16 · **Study-plan quarter:** Q3

**Topics covered:**
`Kinematics and streamlines`
`Euler equations`
`Bernoulli`
`Potential flow`
`Vorticity`
`Viscous flows`
`Water waves`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 5 h/week | Methods, Vector Calculus
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Methods, Vector Calculus
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Berloff, Fluid Dynamics notes](http://www.damtp.cam.ac.uk/user/ngb23/FD/) | Notes | 4 weeks | alongside | IA
[Acheson, *Elementary Fluid Dynamics*](https://openlibrary.org/search?q=Elementary+Fluid+Dynamics+Acheson) | Book | 4 weeks | alongside | IA

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Numerical Analysis (IB)
How computers approximate mathematics: polynomial interpolation, quadrature, numerical ODE solvers and their stability, and numerical linear algebra.

**Term:** Lent · **Lectures:** 16 · **Study-plan quarter:** Q3

**Topics covered:**
`Polynomial interpolation`
`Orthogonal polynomials`
`Quadrature`
`ODE solvers and stability`
`LU and QR factorisation`
`Least squares`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 5 h/week | Linear Algebra, Analysis I
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Linear Algebra, Analysis I
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Cowley, Numerical Analysis notes](http://www.damtp.cam.ac.uk/user/sjc1/teaching/NAIB/notes.pdf) | Notes | 4 weeks | alongside | IA
[Iserles, Part IB Numerical Analysis](http://www.damtp.cam.ac.uk/user/na/PartIB/) | Notes | 4 weeks | alongside | IA

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Statistics
Classical statistical inference: estimation, likelihood, hypothesis testing, confidence intervals, linear models and an introduction to Bayesian inference.

**Term:** Lent · **Lectures:** 16 · **Study-plan quarter:** Q3

**Topics covered:**
`Estimators and bias`
`Maximum likelihood`
`Hypothesis testing`
`Confidence intervals`
`Bayesian inference`
`Linear models`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 5 h/week | Probability
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Probability
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Weber, Statistics notes](http://www.statslab.cam.ac.uk/~rrw1/stats/Sa5.pdf) | Notes | 4 weeks | alongside | Probability
[MIT 18.650 Statistics for Applications](https://ocw.mit.edu/search/?q=18.650) | Video | 4 weeks | alongside | Probability

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Variational Principles
Calculus of variations: Euler-Lagrange equations, constraints and Lagrange multipliers, Hamilton's principle and second variations.

**Term:** Easter · **Lectures:** 12 · **Study-plan quarter:** Q3

**Topics covered:**
`Euler-Lagrange equations`
`Constraints and Lagrange multipliers`
`Hamilton's principle`
`Noether's theorem`
`Second variation`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 3 weeks | 4 h/week | Vector Calculus, Differential Equations
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 3 weeks | included | Vector Calculus, Differential Equations
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Gelfand and Fomin, *Calculus of Variations*](https://openlibrary.org/search?q=Calculus+of+Variations+Gelfand+Fomin) | Book | 3 weeks | alongside | IA
[David Tong, Classical Dynamics notes (Lagrangian chapter)](https://www.damtp.cam.ac.uk/user/tong/teaching.html) | Notes | 3 weeks | alongside | IA

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Optimisation
Linear programming, duality, the simplex method, Lagrangian methods and network problems.

**Term:** Easter · **Lectures:** 12 · **Study-plan quarter:** Q3

**Topics covered:**
`Lagrangian sufficiency`
`Linear programming`
`Simplex method`
`Duality`
`Game theory`
`Network flows`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 3 weeks | 4 h/week | Linear Algebra
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 3 weeks | included | Linear Algebra
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Weber, Optimisation notes](http://www.statslab.cam.ac.uk/~rrw1/opt/O.pdf) | Notes | 3 weeks | alongside | IA
[Boyd and Vandenberghe, *Convex Optimization* (free)](https://web.stanford.edu/~boyd/cvxbook/) | Book | 3 weeks | alongside | Linear Algebra

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.


## Part II

Part II has 37 courses: 10 C-courses (more straightforward) and 27 D-courses (more challenging). Cambridge students take about 8 to 10.
This curriculum's **pathway takes 22**, so you leave with broad expertise. They are listed in the order of the [study plan](STUDY_PLAN.md).

### Probability and Measure
Measure-theoretic probability: Lebesgue integration, convergence theorems, independence, laws of large numbers and the central limit theorem done properly. The foundation for stochastic calculus in Part III.

**D-course** · **Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q3

**Topics covered:**
`Measure spaces`
`Lebesgue integral`
`Monotone and dominated convergence`
`Product measures and Fubini`
`Modes of convergence`
`Strong law of large numbers`
`Characteristic functions and CLT`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 6 weeks | 7 h/week | Analysis and Topology, Probability
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 6 weeks | included | Analysis and Topology, Probability
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[James Norris, Probability and Measure notes](http://www.statslab.cam.ac.uk/~james/Lectures/prob.pdf) | Notes | 6 weeks | alongside | IB
[Williams, *Probability with Martingales*](https://openlibrary.org/search?q=Probability+with+Martingales+Williams) | Book | 6 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Linear Analysis
Functional analysis: normed and Banach spaces, Hilbert spaces, the Baire category theorem and its consequences, and the spectral theory of compact operators.

**D-course** · **Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q4

**Topics covered:**
`Normed and Banach spaces`
`Baire category theorem`
`Hahn-Banach`
`Hilbert spaces`
`Compact operators`
`Spectral theorem`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 6 h/week | Analysis and Topology, Linear Algebra
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Analysis and Topology, Linear Algebra
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Körner, Linear Analysis notes](http://www.dpmms.cam.ac.uk/~twk/LA.pdf) | Notes | 5 weeks | alongside | IB
[MIT 18.102 Introduction to Functional Analysis](https://ocw.mit.edu/search/?q=18.102) | Video | 5 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Galois Theory
Why the quintic has no formula: field extensions, the Galois correspondence, solvability by radicals and finite fields.

**D-course** · **Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q4

**Topics covered:**
`Field extensions`
`Splitting fields`
`Galois correspondence`
`Finite fields`
`Cyclotomic extensions`
`Solvability by radicals`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 6 h/week | Groups, Rings and Modules
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Groups, Rings and Modules
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Richard Borcherds, Galois Theory (YouTube)](https://www.youtube.com/results?search_query=Borcherds+Galois+theory) | Video | 5 weeks | alongside | IB
[Stewart, *Galois Theory*](https://openlibrary.org/search?q=Galois+Theory+Ian+Stewart) | Book | 5 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Dynamical Systems
The qualitative theory of ODEs and maps: fixed points, stability, Lyapunov functions, limit cycles, bifurcations and chaos. Core to your fermentation and cardiovascular models.

**D-course** · **Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q4

**Topics covered:**
`Fixed points and linearisation`
`Lyapunov functions`
`Limit cycles and Poincaré-Bendixson`
`Bifurcations`
`Centre manifolds`
`Chaos in maps`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 6 h/week | Differential Equations, Analysis and Topology
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Differential Equations, Analysis and Topology
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Swinnerton-Dyer, Dynamical Systems notes](http://www.dpmms.cam.ac.uk/~hpfs100/Lent2001/dynsys.pdf) | Notes | 5 weeks | alongside | IB
[Steven Strogatz, Nonlinear Dynamics and Chaos (YouTube)](https://www.youtube.com/results?search_query=Strogatz+nonlinear+dynamics+and+chaos+lectures) | Video | 5 weeks | alongside | IA

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Numerical Analysis (II)
Numerical PDEs and linear algebra: finite differences, stability and convergence (von Neumann analysis), spectral methods, and iterative solvers. Directly comparable with PINN solvers.

**D-course** · **Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q4

**Topics covered:**
`Finite differences for PDEs`
`Stability and convergence`
`Spectral methods`
`Iterative methods`
`Krylov subspaces`
`Multigrid`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 6 h/week | Numerical Analysis (IB), Methods
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Numerical Analysis (IB), Methods
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Iserles, Part II Numerical Analysis handouts](http://www.damtp.cam.ac.uk/user/na/PartII/Handouts.html) | Notes | 5 weeks | alongside | IB
[MIT 18.336 Numerical Methods for PDEs](https://ocw.mit.edu/search/?q=18.336) | Video/notes | 5 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Principles of Statistics
The theory behind statistics: likelihood asymptotics, Bayesian inference, decision theory, bootstrap and multivariate methods.

**D-course** · **Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q4

**Topics covered:**
`Asymptotics of MLE`
`Fisher information`
`Bayesian inference`
`Decision theory`
`Bootstrap`
`Multivariate analysis`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 6 h/week | Statistics, Probability and Measure
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Statistics, Probability and Measure
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Young and Smith, *Essentials of Statistical Inference*](https://openlibrary.org/search?q=Essentials+of+Statistical+Inference+Young+Smith) | Book | 5 weeks | alongside | IB
[MIT 18.655 Mathematical Statistics](https://ocw.mit.edu/search/?q=18.655) | Notes | 5 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Number Theory
Classical number theory: congruences, quadratic reciprocity, binary quadratic forms, continued fractions and the distribution of primes.

**C-course** · **Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q4

**Topics covered:**
`Congruences`
`Quadratic reciprocity`
`Binary quadratic forms`
`Continued fractions`
`Primes and primality tests`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 4 h/week | Numbers and Sets, Groups
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Numbers and Sets, Groups
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Hardy and Wright, *An Introduction to the Theory of Numbers*](https://openlibrary.org/search?q=An+Introduction+to+the+Theory+of+Numbers+Hardy+Wright) | Book | 4 weeks | alongside | IA

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Graph Theory
Graphs and their structure: connectivity, matchings, planarity, colouring, extremal problems and Ramsey theory. Useful for GNN surrogates on meshes.

**D-course** · **Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q4

**Topics covered:**
`Connectivity`
`Matchings and Hall's theorem`
`Planarity`
`Colouring`
`Extremal graph theory`
`Ramsey theory`
`Spectral graph theory`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 5 h/week | Numbers and Sets
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Numbers and Sets
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[MIT 18.217 Graph Theory and Additive Combinatorics, Yufei Zhao](https://ocw.mit.edu/courses/18-217-graph-theory-and-additive-combinatorics-fall-2019/) | Video | 4 weeks | alongside | IA
[Bollobás, *Modern Graph Theory*](https://link.springer.com/book/10.1007/978-1-4612-0619-4) | Book | 4 weeks | alongside | IA

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Asymptotic Methods
Approximating what you cannot solve exactly: asymptotic series, Laplace's method, stationary phase, steepest descent and WKB. Feeds straight into matched asymptotics and perturbation methods.

**D-course** · **Term:** Lent · **Lectures:** 16 · **Study-plan quarter:** Q4

**Topics covered:**
`Asymptotic expansions`
`Laplace's method`
`Stationary phase`
`Steepest descent`
`WKB approximation`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 5 h/week | Complex Methods, Methods
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Complex Methods, Methods
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Hinch, *Perturbation Methods*](https://openlibrary.org/search?q=Perturbation+Methods+Hinch) | Book | 4 weeks | alongside | IB
[MIT 18.305 Advanced Analytic Methods](https://ocw.mit.edu/search/?q=18.305) | Notes | 4 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Fluid Dynamics (II)
Viscous flow in depth: Navier-Stokes, Stokes flow, lubrication theory, boundary layers and an introduction to instability.

**D-course** · **Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q5

**Topics covered:**
`Navier-Stokes equations`
`Stokes flow`
`Lubrication theory`
`Boundary layers`
`Vorticity dynamics`
`Instability`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 6 h/week | Fluid Dynamics (IB), Methods
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Fluid Dynamics (IB), Methods
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Batchelor, *An Introduction to Fluid Dynamics*](https://openlibrary.org/search?q=An+Introduction+to+Fluid+Dynamics+Batchelor) | Book | 5 weeks | alongside | IB
[MIT 2.25 Advanced Fluid Mechanics](https://ocw.mit.edu/search/?q=2.25+fluid+mechanics) | Notes | 5 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Mathematical Biology
Mathematical models of biological systems: population dynamics, enzyme kinetics, excitable systems, reaction-diffusion and Turing patterns.

**C-course** · **Term:** Lent · **Lectures:** 24 · **Study-plan quarter:** Q5

**Topics covered:**
`Population models`
`Enzyme kinetics`
`Excitable systems`
`Reaction-diffusion`
`Turing patterns`
`Stochastic models`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 5 h/week | Differential Equations, Methods
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Differential Equations, Methods
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Murray, *Mathematical Biology* I and II](https://link.springer.com/book/10.1007/b98868) | Book | 5 weeks | alongside | IB
[MIT 18.353J Nonlinear Dynamics](https://ocw.mit.edu/search/?q=18.353) | Notes | 5 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Mathematics of Machine Learning
Statistical learning theory: empirical risk minimisation, VC dimension, Rademacher complexity, convex surrogates, kernels and the theory of gradient methods.

**D-course** · **Term:** Lent · **Lectures:** 16 · **Study-plan quarter:** Q5

**Topics covered:**
`Empirical risk minimisation`
`VC dimension`
`Rademacher complexity`
`Convex surrogates`
`Kernel methods`
`Stochastic gradient descent`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 5 h/week | Probability and Measure, Statistics
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Probability and Measure, Statistics
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Shalev-Shwartz and Ben-David, *Understanding Machine Learning* (free)](https://www.cs.huji.ac.il/~shais/UnderstandingMachineLearning/) | Book | 4 weeks | alongside | IB
[MIT 18.657 Mathematics of Machine Learning](https://ocw.mit.edu/search/?q=18.657) | Notes | 4 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Applied Probability
Continuous-time Markov chains, Poisson processes, queues, renewal theory and population processes.

**D-course** · **Term:** Lent · **Lectures:** 24 · **Study-plan quarter:** Q5

**Topics covered:**
`Poisson processes`
`Continuous-time Markov chains`
`Birth-death processes`
`Queueing theory`
`Renewal theory`
`Spatial Poisson processes`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 5 h/week | Markov Chains
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Markov Chains
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Norris, *Markov Chains*](https://openlibrary.org/search?q=Markov+Chains+Norris) | Book | 5 weeks | alongside | IB
[MIT 6.262 Discrete Stochastic Processes](https://ocw.mit.edu/search/?q=6.262) | Video | 5 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Statistical Modelling
Applied statistical modelling in R: linear models, generalised linear models, model selection and diagnostics.

**C-course** · **Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q5

**Topics covered:**
`Linear models`
`Generalised linear models`
`Model selection`
`Diagnostics`
`R programming`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 4 h/week | Statistics
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Statistics
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Rajen Shah, Statistical Modelling notes](http://www.statslab.cam.ac.uk/~rds37/teaching/statistical_modelling/notes.pdf) | Notes | 4 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Analysis of Functions
Lebesgue spaces, the Fourier transform, distributions and Sobolev spaces: the analysis needed to understand PDEs rigorously.

**D-course** · **Term:** Lent · **Lectures:** 24 · **Study-plan quarter:** Q5

**Topics covered:**
`L^p spaces`
`Fourier transform`
`Distributions`
`Sobolev spaces`
`Weak derivatives`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 6 h/week | Probability and Measure, Linear Analysis
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Probability and Measure, Linear Analysis
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Lieb and Loss, *Analysis*](https://bookstore.ams.org/gsm-14) | Book | 5 weeks | alongside | II block A

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Differential Geometry
Smooth manifolds, curves and surfaces in R^3, curvature, geodesics and the Gauss-Bonnet theorem.

**D-course** · **Term:** Lent · **Lectures:** 24 · **Study-plan quarter:** Q5

**Topics covered:**
`Smooth manifolds`
`Curves and surfaces`
`First and second fundamental forms`
`Gaussian curvature`
`Geodesics`
`Gauss-Bonnet`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 5 h/week | Geometry, Analysis and Topology
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Geometry, Analysis and Topology
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Paternain, Differential Geometry notes](http://www.dpmms.cam.ac.uk/~gpp24/dgnotes/dg.pdf) | Notes | 5 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Representation Theory
How groups act linearly: representations, characters, orthogonality, induced representations and applications to finite and compact groups.

**D-course** · **Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q5

**Topics covered:**
`Representations and modules`
`Maschke's theorem`
`Characters and orthogonality`
`Induced representations`
`Compact groups SU(2)`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 5 h/week | Groups, Rings and Modules, Linear Algebra
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Groups, Rings and Modules, Linear Algebra
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Teleman, Representation Theory notes](http://math.berkeley.edu/~teleman/math/RepThry.pdf) | Notes | 5 weeks | alongside | IB
[James and Liebeck, *Representations and Characters of Groups*](https://openlibrary.org/search?q=Representations+and+Characters+of+Groups+James+Liebeck) | Book | 5 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Algebraic Topology
Algebraic invariants of spaces: the fundamental group, covering spaces, simplicial complexes and homology.

**D-course** · **Term:** Michaelmas · **Lectures:** 24 · **Study-plan quarter:** Q5

**Topics covered:**
`Homotopy`
`Fundamental group`
`Covering spaces`
`Simplicial complexes`
`Homology`
`Mayer-Vietoris`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 5 weeks | 5 h/week | Analysis and Topology, Groups
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 5 weeks | included | Analysis and Topology, Groups
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Hatcher, *Algebraic Topology* (free)](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html) | Book | 5 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Statistical Physics
From microscopic laws to thermodynamics: ensembles, partition functions, ideal and quantum gases, and phase transitions.

**D-course** · **Term:** Lent · **Lectures:** 24 · **Study-plan quarter:** Q6

**Topics covered:**
`Microcanonical and canonical ensembles`
`Partition functions`
`Thermodynamics`
`Quantum gases`
`Phase transitions`
`Ising model`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 5 h/week | Quantum Mechanics, Probability
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Quantum Mechanics, Probability
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[David Tong, Statistical Physics notes](https://www.damtp.cam.ac.uk/user/tong/teaching.html) | Notes | 4 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Waves
Wave propagation in fluids and solids: sound, shocks, dispersion, group velocity and ray theory. Relevant to arterial pulse waves.

**D-course** · **Term:** Lent · **Lectures:** 24 · **Study-plan quarter:** Q6

**Topics covered:**
`Sound waves`
`Nonlinear waves and shocks`
`Dispersive waves`
`Group velocity`
`Ray theory`
`Elastic waves`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 5 h/week | Methods, Fluid Dynamics (IB)
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Methods, Fluid Dynamics (IB)
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Cowley, Waves notes](https://www.damtp.cam.ac.uk/user/sjc1/teaching/) | Notes | 4 weeks | alongside | IB
[Billingham and King, *Wave Motion*](https://openlibrary.org/search?q=Wave+Motion+Billingham+King) | Book | 4 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Further Complex Methods
Advanced complex-variable techniques: branch cuts, special functions, transform methods and differential equations in the complex plane.

**C-course** · **Term:** Lent · **Lectures:** 24 · **Study-plan quarter:** Q6

**Topics covered:**
`Branch cuts`
`Gamma and zeta functions`
`Transform methods`
`ODEs in the complex plane`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 4 weeks | 4 h/week | Complex Methods
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 4 weeks | included | Complex Methods
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Ablowitz and Fokas, *Complex Variables*](https://openlibrary.org/search?q=Complex+Variables+Ablowitz+Fokas) | Book | 4 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Integrable Systems
Exactly solvable nonlinear systems: Hamiltonian mechanics, Lax pairs, solitons and the inverse scattering transform for KdV.

**D-course** · **Term:** Lent · **Lectures:** 16 · **Study-plan quarter:** Q6

**Topics covered:**
`Hamiltonian systems`
`Liouville integrability`
`Solitons`
`KdV equation`
`Inverse scattering`
`Lax pairs`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua's typeset lecture notes (find the course under its Part)](https://dec41.user.srcf.net/notes) | Notes | 3 weeks | 5 h/week | Methods, Variational Principles
[Faculty lecture notes and example sheets (4 sheets per 24 lectures)](https://www.maths.cam.ac.uk/undergrad/node/23) | Notes + problems | 3 weeks | included | Methods, Variational Principles
[Past Tripos papers, 2001 onwards](https://www.maths.cam.ac.uk/undergrad/pastpapers) | Exam practice | last week | 2 h/week | the notes
[Drazin and Johnson, *Solitons: An Introduction*](https://openlibrary.org/search?q=Solitons+An+Introduction+Drazin+Johnson) | Book | 3 weeks | alongside | IB

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.


### Other Part II courses
Electives outside the pathway. Take any that interest you once the pathway is done.

Course | Type | Free resource
:-- | :--: | :--
Automata and Formal Languages | C | [MIT 18.404J Theory of Computation, Michael Sipser](https://ocw.mit.edu/search/?q=18.404)
Coding and Cryptography | C | [Student collections listed below](https://www.maths.cam.ac.uk/undergrad/node/23)
Topics in Analysis | C | [Körner notes](http://www.dpmms.cam.ac.uk/~twk/Gow.pdf)
Quantum Information and Computation | C | [Dexter Chua Part III Quantum Computation notes](https://dec41.user.srcf.net/notes)
Cosmology | C | [David Tong, Cosmology notes](https://www.damtp.cam.ac.uk/user/tong/cosmo.html)
Classical Dynamics | C | [David Tong, Classical Dynamics notes](https://www.damtp.cam.ac.uk/user/tong/teaching.html)
Logic and Set Theory | D | [Dexter Chua notes](https://dec41.user.srcf.net/notes)
Number Fields | D | [Dexter Chua notes](https://dec41.user.srcf.net/notes)
Riemann Surfaces | D | [Teleman notes](http://math.berkeley.edu/~teleman/math/Riemann.pdf)
Algebraic Geometry | D | [Richard Borcherds, Algebraic Geometry (YouTube)](https://www.youtube.com/results?search_query=Borcherds+algebraic+geometry)
Stochastic Financial Models | D | [MIT 18.S096 Topics in Mathematics with Applications in Finance](https://ocw.mit.edu/search/?q=18.S096+finance)
Principles of Quantum Mechanics | D | [MIT 8.05 Quantum Physics II](https://ocw.mit.edu/search/?q=8.05)
Applications of Quantum Mechanics | D | [David Tong, Applications of QM notes](https://www.damtp.cam.ac.uk/user/tong/teaching.html)
Electrodynamics | D | [David Tong, Electrodynamics notes](https://www.damtp.cam.ac.uk/user/tong/teaching.html)
General Relativity | D | [MIT 8.962 General Relativity, Scott Hughes](https://ocw.mit.edu/courses/8-962-general-relativity-spring-2020/)

Student note collections for every Part II course: [Dexter Chua](https://dec41.user.srcf.net/notes), [Gareth Taylor](http://tartarus.org/gareth/maths/notes/), [The Archimedeans](https://archim.org.uk/lecturenotes/part_ia.html), and the list at [ak1089.github.io](https://ak1089.github.io/maths/notes).

## Part III (MMath)

Part III is the fourth year: about 75 to 80 graduate courses, of which students take 6 to 8, plus an essay on a research topic.
The pathway below takes 8. See [PART_III_COURSES.md](PART_III_COURSES.md) for the full 2026-27 list, grouped by subject area.

- Course descriptions: [Part III Guide to Courses](https://www.maths.cam.ac.uk/postgrad/part-iii/part-iii-guide-courses)
- Essay titles with starter references: [Part III essay booklet](https://www.maths.cam.ac.uk/postgrad/part-iii/files/essays/essays.pdf)
- Exams and essay rules: [Part III exams and essay](https://math.cam.ac.uk/postgrad/part-iii/node/91)

### Analysis of Partial Differential Equations
Existence, uniqueness and regularity for linear PDEs: Sobolev spaces, elliptic, parabolic and hyperbolic equations. The theory behind every PINN loss function.

**Study-plan quarter:** Q7

**Topics covered:**
`Sobolev spaces`
`Elliptic regularity`
`Parabolic equations`
`Hyperbolic equations`
`Energy methods`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua, Part III Analysis of PDEs notes](https://dec41.user.srcf.net/notes) | Notes | 6 weeks | 6 h/week | Analysis of Functions
[Evans, *Partial Differential Equations*](https://bookstore.ams.org/gsm-19-r) | Book | 6 weeks | alongside | Part II analysis

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Elliptic Partial Differential Equations
Second-order elliptic equations in depth: maximum principles, Schauder and Sobolev regularity theory.

**Study-plan quarter:** Q7

**Topics covered:**
`Maximum principles`
`Schauder estimates`
`Weak solutions`
`De Giorgi-Nash-Moser`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Gilbarg and Trudinger, *Elliptic PDEs of Second Order*](https://link.springer.com/book/10.1007/978-3-642-61798-0) | Book | 6 weeks | 5 h/week | Analysis of PDEs

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Stochastic Calculus
Brownian motion, martingales, Itô integration and stochastic differential equations, the language of noisy physiological and bioprocess models.

**Study-plan quarter:** Q7

**Topics covered:**
`Brownian motion`
`Martingales`
`Itô integral`
`Itô's formula`
`SDEs`
`Girsanov`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua, Part III Stochastic Calculus notes](https://dec41.user.srcf.net/notes) | Notes | 6 weeks | 5 h/week | Probability and Measure
[Le Gall, *Brownian Motion, Martingales, and Stochastic Calculus*](https://link.springer.com/book/10.1007/978-3-319-31089-3) | Book | 6 weeks | alongside | Probability and Measure

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Spectra, Algorithms, and Data in Infinite Dimensions
Computing spectra of operators reliably, with applications to Koopman operators and data-driven dynamics. Lectured by Matthew Colbrook in 2026-27.

**Study-plan quarter:** Q7

**Topics covered:**
`Spectral theory`
`Pseudospectra`
`Spectral pollution`
`Koopman operators`
`Data-driven computation`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Trefethen and Embree, *Spectra and Pseudospectra*](https://openlibrary.org/search?q=Spectra+and+Pseudospectra+Trefethen+Embree) | Book | 6 weeks | 5 h/week | Linear Analysis
[Colbrook and Townsend (2024), Rigorous data-driven computation of spectral properties of Koopman operators](https://arxiv.org/abs/2111.14889) | Paper | 1 week | alongside | Linear Analysis

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Mathematical Methods in Data Science
High-dimensional probability and approximation theory for data science and machine learning.

**Study-plan quarter:** Q7

**Topics covered:**
`Concentration of measure`
`Random matrices`
`Approximation theory`
`Sparse recovery`
`Neural network theory`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Vershynin, *High-Dimensional Probability* (free)](https://www.math.uci.edu/~rvershyn/papers/HDP-book/HDP-book.html) | Book | 6 weeks | 5 h/week | Probability and Measure

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Modern Statistical Methods
High-dimensional statistics: penalised regression, the lasso, kernel methods, multiple testing and conformal-style inference.

**Study-plan quarter:** Q7

**Topics covered:**
`Ridge and lasso`
`Kernel methods`
`Multiple testing`
`High-dimensional inference`
`Conformal prediction`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Dexter Chua, Part III Modern Statistical Methods notes](https://dec41.user.srcf.net/notes) | Notes | 6 weeks | 5 h/week | Principles of Statistics
[Hastie, Tibshirani and Wainwright, *Statistical Learning with Sparsity* (free)](https://hastie.su.domains/StatLearnSparsity/) | Book | 6 weeks | alongside | Principles of Statistics

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Applied Analysis
Functional-analytic tools for applied problems: variational methods, calculus of variations in Sobolev spaces and applications to PDE models.

**Study-plan quarter:** Q8

**Topics covered:**
`Variational methods`
`Sobolev spaces`
`Compactness methods`
`Applications to PDEs`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Brezis, *Functional Analysis, Sobolev Spaces and PDEs*](https://link.springer.com/book/10.1007/978-0-387-70914-7) | Book | 6 weeks | 5 h/week | Linear Analysis

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.

### Concentration Inequalities
Bounds on how random quantities fluctuate, the engine behind generalisation bounds for learned surrogates.

**Study-plan quarter:** Q8

**Topics covered:**
`Hoeffding and Bernstein`
`Martingale methods`
`Entropy method`
`Talagrand's inequality`

Resources | Type | Duration | Effort | Prerequisites
:-- | :--: | :--: | :--: | :--:
[Boucheron, Lugosi and Massart, *Concentration Inequalities*](https://openlibrary.org/search?q=Concentration+Inequalities+Boucheron+Lugosi+Massart) | Book | 6 weeks | 5 h/week | Probability and Measure

**Done when:** all example sheets are complete and you can answer a past Tripos Section II question on this course unaided in 30 minutes.


# Computational projects (CATAM)

Cambridge's Computational Projects (CATAM) are public and make an excellent research-style portfolio. Do them in Python, write each up in LaTeX
([template](templates/catam_report.tex)), and put the code in this repository under `projects/`.
Full project list, units and a suggested 30-unit bundle: **[CATAM.md](CATAM.md)**.

# Research: dissertations, essays and papers

The curriculum ends in research. **[RESEARCH.md](RESEARCH.md)** lists:
- 12 Part II dissertation titles (25-40 pages each)
- 16 Part III essay titles, each tied to a 2026-27 Part III course
- 6 flagship journal papers with target journals
- how to turn each into a publication

Templates: [dissertation](templates/dissertation.tex).

# Study plan and calendar

- **[STUDY_PLAN.md](STUDY_PLAN.md)**: the 24-month plan, quarter by quarter, with the weekly 30-hour routine
- **[calendar/Cambridge_Maths_Plan_2yr.ics](calendar/Cambridge_Maths_Plan_2yr.ics)**: import into Outlook, Apple Calendar or Google Calendar. 197 events: study blocks, a plan for each of the 104 weeks, milestones, paper deadlines, monthly reviews and collaboration reminders
- **[calendar/Cambridge_Maths_Work_Plan.csv](calendar/Cambridge_Maths_Work_Plan.csv)**: the same plan week by week, as a spreadsheet
- **[COLLABORATION.md](COLLABORATION.md)**: when and whom to contact, and why
- **[docs/Cambridge_Maths_Self-Study_Guide.pdf](docs/Cambridge_Maths_Self-Study_Guide.pdf)**: the whole guide as a printable PDF

# Reading list

**[READING_LIST.md](READING_LIST.md)**: a main and a second book for every course in Parts IA to III, plus about 40 research papers in 7 themes.

# Free video lectures

MIT OpenCourseWare has the deepest library of complete, filmed university courses. Oxford and Cambridge mostly publish selected lectures and full typeset notes instead.

| Source | Best series for the Tripos | Link |
| --- | --- | --- |
| MIT OCW | 18.06 Linear Algebra (Strang); 18.03 Differential Equations (Mattuck); 18.100A Real Analysis (Rodriguez); 18.02SC Multivariable Calculus; 18.217 Graph Theory (Zhao); 18.404J Theory of Computation (Sipser); 18.065 Matrix Methods for ML; 8.962 General Relativity (Hughes) | [ocw.mit.edu](https://ocw.mit.edu/collections/most-popular-courses) |
| Harvard | Math E-222 Abstract Algebra, Benedict Gross (groups, linear algebra, rings, Galois theory; follows Artin's *Algebra*); Stat 110 Probability, Joe Blitzstein, with 250+ solved practice problems | [Gross on CosmoLearning](https://cosmolearning.org/courses/abstract-algebra) · [Stat 110](https://projects.iq.harvard.edu/stat110) |
| Oxford | 85+ undergraduate lectures across all four years, including complete courses: *Introduction to University Mathematics*, Linear Algebra (Andy Wathen, James Maynard), Analysis (Vicky Neale), Geometry, Probability, Geometry of Surfaces, Set Theory | Oxford Mathematics YouTube channel; [announcement and playlist](https://www.maths.ox.ac.uk/node/66467) |
| Cambridge | David Tong's lecture notes (many with videos, such as QFT at Perimeter); Isaac Newton Institute research talks; Faculty lecture notes | [Tong](https://www.damtp.cam.ac.uk/user/tong/teaching.html) · Isaac Newton Institute YouTube channel |
| Berkeley (Richard Borcherds, Fields Medal) | Full courses on Group Theory, Galois Theory, Complex Analysis, Algebraic Geometry, Commutative Algebra, Number Theory | [Borcherds YouTube channel](https://www.youtube.com/channel/UCIyDqfi_cbkp-RU20aBF-MQ) |
| Other YouTube | Steven Strogatz, *Nonlinear Dynamics and Chaos*; 3Blue1Brown, *Essence of Linear Algebra* and *Essence of Calculus*; Leonard Susskind, *Theoretical Minimum* (Stanford); N J Wildberger, Algebraic Topology; Steve Brunton, *Data-Driven Science* (directly relevant to your surrogate-modelling work) | Search the series name on YouTube |

**How to use videos well:** watch at 1.25x with the notes open, pause before each proof and try it yourself, then do that course's example sheet. Without the problem sheets, a video course is only an overview.

# Track your progress

Copy **[PROGRESS.md](PROGRESS.md)** and tick off courses, example sheets, CATAM projects and research milestones as you go.

# License

[MIT](LICENSE). The curriculum structure is inspired by [Open Source Society University](https://github.com/ossu/math).
Course content belongs to the University of Cambridge and to each resource's author; this repository only links to it.
