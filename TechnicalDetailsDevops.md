# Introduction
To ensure a smooth developing experience for all contributors the team implemented a few devops strategies.
This included standard elements such as version control (git) and test suites, but we furthered these by combining them with a Continous integeration and deployment pipeline and a linter, ensuring all code was functional and coherent. 
# CMake and CPP
The use of cmake of manual compiling and linking was a humongous success.
whilst other options exist, such as bazel and makefiles, cmake strikes a great line between feature sets, portability and complexity.
The use of CMake with the conan documentation and initialisation scripts enabled clean package management.
And with the use of CTest, test suites were seamless to add.
Further more, CMake seamlessly enable our linter, clang-tidy
## Linting
Basing our linting configuartion from a google project's we gained incredibly consistent code that was much more likely to include safe features such as defined type conversions, and memory management handling.
Whilst the linter was rather strict, clang-tidy has the feature ```--fix-errors``` which easily solved all deterministic issues. 
## Ctest
The use of CTest with CMake was a breath of fresh air in comparison to previous Cpp project where I found the over complex setup of google tests to be a burden.
With CTest the creation, running and maintenance of unit tests was a breaze. Enabling the ability to do test-driven-development
# Version Control + CI/CD
The team masterly utalised branches, rebasing, forks, cherry-picking, merges/ push request, squashing, amend commits, and many other git techniques to ensure clean workspaces, friction free development, and clear delegation/ attribution of work.
Ading to this we employed the technique of utalsing a CI/CD pipeline to not only compile the repo without the raspberry pi, but also show lint warnings and run tests.
This amazing feature whilst initially intermittently temperamental was incredibly handy to show that the code could/ would compile, let alone allow devs to lint and test code from anywhere. This inevitably saved time for all team members and would definitely recommend such a idea to all projects for the realtime course in the coming years, especially when constrained with hardware access. 
# Release Planning
Whilst the team only pushed a handfull of commits, from prior work in software companies the team understands the grand importance of employing semantic versioning from day 1.
The use of semantic versioning is a universally understood way of conveying a releases intentions, especially in relation to being a dependancy.
Luckily as we are not a library for others to use, this is not as important and a looser release strategy may be held - e.g. not publishing plans years in advance.
However we did apply semantic versioning to A, our first release e.g. V1.0.0. Following it up by a bug fix, V1.0.1. And finally a small feature addition ( resulting in a minor change) v1.1.0 .
We also include change logs, with commits and small summeries plus zips of the code for ease of replication. 
