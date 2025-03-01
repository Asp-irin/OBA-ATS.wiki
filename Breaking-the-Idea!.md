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
