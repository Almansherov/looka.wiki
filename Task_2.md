Question: If you find a bug in production, how to make sure that the same bug doesn't appear again?

First, I would report a bug to the developers and mark the importance of it. If it is critical, I would recommend developers to make a hotfix into production.

Second, I would go into the other environments, if there are any, and reproduce the bug there. Once all the environments would be clear from the bug, I would include testing the bug into the regression testing scenario. 

The purpose of regression testing is to make sure that the new features do not break the current state of software product. Every time when staging environment gets frozen, I would test all the functionalities and would include test cases, bugs that I would need to pay special attention. I would use automation tools for that. Once all the features and pages would be automated, it would be way easier to track what functionality and where got broken. 