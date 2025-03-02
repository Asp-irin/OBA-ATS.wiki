# **OBA-ATS (OBA API Testing System)**

## **Current State of the Idea**
Right now, we have the OBA API server and documentation for all our API endpoints. This makes it easier to identify the services.

## **What Do We Need to Achieve?**
We need to add thorough testing for all APIs to make sure there are no breaking changes. So, we need to build a tool that can check if the output is correct for a given set of inputs.

## **Components Needed (as specified by the organization, subject to change)**

1) A test setup for the OBA API server (we need to simulate specific dates and times).
2) A tool that starts the test setup and verifies the output based on our inputs.
3) A test suite to validate all API responses (tests should be ordered from the most important APIs to the least important ones).

## **Questions That Come to Mind**
1) Why do we need a separate tool? Why not just add these tests inside the same API server in a different directory?
2) Why do we need to simulate time? And how do we do that?

## **Answers from Personal Experience and Skimming Online Resources**

1. Regarding the first question, my initial thought was to add it directly to the same API server. However, I became curious about why this idea was proposed in the first place, which led me to explore the reasoning behind it:

   - The first intuitive idea is **Abstraction**, as we need to keep our API code clean and focused solely on serving requests. This makes sense!  
   - Secondly, using a **Docker image** for the API server ensures that it stays updated whenever the GitHub code is updated, enabling real-time synchronization.  
   - **A crucial benefit** is that it simplifies debugging and **_allows for the creation/manipulation of different time scenarios by mocking them. This makes it easier to test during peak hours or seasonal surges without real-world intervention._**
   - It also **seamlessly integrates into CI/CD pipelines**, improving deployment efficiency.  

2. Now, about simulating time. To understand why it's needed, I think it's best to run the API server locally and observe its behavior. This will help in understanding how it works.
