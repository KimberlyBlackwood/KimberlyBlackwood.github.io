------
title: Professional Self-Assessment
permalink: /self-assessment-document/
---

[Home](https://kimberlyblackwood.github.io/) | [Code Review](https://kimberlyblackwood.github.io/code-review/) | [Enhancement One](https://kimberlyblackwood.github.io/enhancement-one/) | [Enhancement Two](https://kimberlyblackwood.github.io/enhancement-two/) | [Enhancement Three](https://kimberlyblackwood.github.io/enhancement-three/) | [Self-Assessment](https://kimberlyblackwood.github.io/self-assessment-document/) 

# Professional Self-Assessment

## Introduction and Professional Goals

I work in healthcare, and I chose to pursue a Computer Science degree to expand my technical skills and open new career opportunities. My goal is to move into software development, preferably in a role where I build applications that solve real-world problems. My healthcare experience shapes the kind of work I want to do. I am especially interested in software and data solutions that improve efficiency, patient care, and healthcare operations.

When I started this program, I had limited experience with programming and software design. Today, I can develop applications, work with databases, analyze requirements, troubleshoot problems, and apply software engineering principles to real projects. The most important change is confidence: I now believe I can learn a new technology and use it to solve a practical problem, in healthcare or in any other industry.

## Collaboration and Communication

In healthcare, I regularly work with nurses, providers, administrative staff, and other professionals to coordinate patient care. In one situation, our team needed to adjust workflows to meet a new documentation requirement while maintaining efficiency and compliance. My role was to help identify process bottlenecks, communicate updates, and support staff during the transition. The experience reinforced the importance of collaboration, adaptability, and clear communication when working toward a shared goal. In my computer science courses, I also took part in group discussions and collaborative projects that required coordinating tasks and sharing ideas.

I have also explained technical changes to people without technical backgrounds. When my department moved to an updated electronic documentation workflow, some staff members were unfamiliar with the changes and worried about how the new process would affect their daily work. I explained the changes in simple terms, demonstrated the workflow step by step, and answered questions without technical jargon. That experience taught me that successful communication depends less on how much technical knowledge I have and more on how well I help others understand it. In my coursework, I presented projects and explained technical decisions to instructors and classmates, and for this capstone I recorded a [code review video](https://kimberlyblackwood.github.io/code-review/) and wrote narratives that explain what I built, what I measured, and where my results have limits.

## Data Structures and Algorithms

One data structures project that stood out involved implementing and analyzing structures for storing and retrieving information efficiently, and it taught me how the choice of data structure affects application performance. Working with sorting, searching, linked structures, and algorithm analysis also taught me to choose a solution that fits the situation. I returned to these ideas in my CS-300 course-planning application, where I replaced a binary search tree with an AVL tree and compared the two versions, as described in the artifact section below. These ideas changed how I approach software development and system design, and they shaped my later database work, where I asked where an operation should happen before deciding how to code it.

## Software Engineering and Databases

My software engineering and database courses were some of the most valuable parts of the program. In a database course, I designed a relational database and wrote SQL queries to manage and retrieve data. I created tables, defined relationships, and developed queries that answered business-style questions from the stored information. That project showed me how important database design is for data integrity and application functionality. In CS-340, I worked with a non-relational database, using Python, MongoDB, and Dash to build an animal-rescue dashboard, and I later enhanced it to move filtering, sorting, and pagination into the database.

In a software testing course, I created test cases to validate program functionality and find defects before deployment. I learned to evaluate software against requirements, document test results, and treat testing as part of the overall development process. The project helped me see that quality assurance is as important as writing code, and it improved my attention to detail and my ability to troubleshoot systematically. I used that habit in my capstone work, where repeat testing of the original dashboard exposed an error that my first test had missed. I also learned to design applications with object-oriented principles.

## Security

Feedback during the program emphasized authentication, authorization, and access control. It encouraged me to think beyond functionality and consider how users reach data and what permissions they should have. As a result, I became more aware of secure design practices, including validating user input, restricting access to sensitive information, and building in security early instead of treating it as an afterthought.

My own database work shows both what I did and what I did not do. In my original enhancement I validated inputs and restricted queries to supported fields, but my local MongoDB server had access control disabled. My instructor pointed out that this had to be addressed before the application could be called production-ready, and I agreed. I then enabled access control, created a read-only account for the dashboard, moved the credentials into environment variables, and tested that an unauthenticated read and a write by the reader account were both refused. The result is still limited: I tested only a single local server and did not test encrypted connections or network hardening. This matters to me because healthcare data is sensitive, and I want to work in that area.

## How My Artifacts Fit Together

I chose three artifacts from earlier courses and enhanced each one in a different category. Together, they show how I think about software at three levels: how an application is structured, how its data is organized, and how it retrieves that data from a database.

For software design and engineering, I enhanced my Weight Tracking App from CS 360: Mobile Architecture and Programming (October–December 2025). I separated responsibilities that had been combined in one activity into a ViewModel, a Repository, and a Validator. I reported 22 passing validator tests and nine passing ViewModel tests, and I distinguished clearly between simulated repository tests and real database integration testing. ([Enhancement One](https://kimberlyblackwood.github.io/enhancement-one/))

For algorithms and data structures, I enhanced my ABCU course-planning application from CS-300: Data Structures and Algorithms—Analysis and Design (March–April 2025) by replacing an unbalanced binary search tree with an AVL tree. With 1,000 sorted records, the original tree reached a height of 1,000 and the AVL tree a height of 10. I also explained where the results did not favor the AVL tree and what my measurements could not show. ([Enhancement Two](https://kimberlyblackwood.github.io/enhancement-two/))

For databases, I enhanced my Grazioso Salvare animal-rescue dashboard from CS-340: Client/Server Development (December 2025) by moving filtering, sorting, and pagination into MongoDB. Before indexing, all seven test queries examined 10,000 documents. After indexing, five examined 15, the Water rescue query examined 17, and the combined filter examined six. I also documented the 1.15 MB index storage cost and the deep-page limitation of offset pagination, and I disclosed the baseline error that repeat testing uncovered. After instructor feedback, I also tested the map's coordinate guards with 15 synthetic cases and enabled access control with a read-only account. ([Enhancement Three](https://kimberlyblackwood.github.io/enhancement-three/))

Across the three artifacts, I learned to measure results, to test beyond the first successful run, and to describe limits honestly. I try not to claim more than the evidence supports, and I say plainly what I did not test.

## Looking Ahead

I am entering the field with a practical background in healthcare and a foundation in software design, algorithms, and databases. My next steps are to strengthen my security practice beyond the basic access control I added, including role design and encrypted connections, and to build projects that apply software and data skills to healthcare operations. I want to keep learning on the job and to contribute to a team that values careful testing and clear communication.

[Return to the ePortfolio home page](https://kimberlyblackwood.github.io/)



