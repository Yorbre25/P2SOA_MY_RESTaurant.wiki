No CI/CD practices were implemented in the project. Regarding version control, Git was chosen as the tool of choice. The repository structure was divided into three main types of branches:

**Master:** This branch holds the latest stable version of the project.
**Develop:** New features destined for the next version, as well as feature branches where specific functionality is implemented, coexist here.
**Feature Branches:** Each of these branches is used to develop a specific feature. Once the implementation is complete, it is merged into the Develop branch and subsequently deleted.
Once all the necessary features for the new version are in the Develop branch, it is merged into Master, completing the new release.

The process of creating and merging branches is as follows:

Branch Creation:

- Master -> Develop
- Develop -> Feature

Branch Merging:

- Develop -> Master (for the creation of a new release)
- Feature -> Develop (followed by the deletion of the implemented feature branch)

![image](https://github.com/Yorbre25/P2SOA_MY_RESTaurant/assets/62673860/7411f86b-6291-4d5f-a3a1-a22aaf8cb2b2)


Project deployment occurs each time a branch is merged into Develop, ensuring that the latest updates are available.