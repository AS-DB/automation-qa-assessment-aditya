# Task 1 – QA Report

**Candidate Name:** Aditya Das

**Application Tested:** TodoMVC React Example

**Application URL:** https://todomvc.com/examples/react/dist/

| Issue ID | Title                                                  | Steps to Reproduce                                    | Expected Result                                                   | Actual Result                                                | Severity | Suspected Cause                                                       |
| -------- | ------------------------------------------------------ | ----------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------ | -------- | --------------------------------------------------------------------- |
| QA-01    | Long task titles overlap UI controls                   | Create a task with an extremely long title            | Text should wrap cleanly without affecting controls               | Text wraps awkwardly and overlaps the delete control         | Medium   | Layout does not reserve sufficient space for controls when text wraps |
| QA-02    | Task deletion occurs without confirmation              | Create a task and click delete                        | User should receive confirmation before permanent deletion        | Task is deleted immediately                                  | Medium   | Missing confirmation dialog or undo mechanism                         |
| QA-03    | Single-character task validation lacks feedback        | Attempt to create a single-character task             | Validation message should explain the restriction                 | Task is rejected without explanation                         | Low      | Validation exists but user feedback is missing                        |
| QA-04    | Limited keyboard accessibility                         | Navigate the application using only keyboard controls | All interactive elements should be accessible and clearly focused | Keyboard accessibility appears limited for some interactions | Medium   | Incomplete accessibility implementation                               |
| QA-05    | Special-character-only tasks accepted without guidance | Create a task containing only special characters      | Validation rules should be clearly communicated                   | Task is accepted without any input guidance                  | Low      | Missing validation rules or user guidance                             |
