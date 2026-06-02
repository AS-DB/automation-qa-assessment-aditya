Task 2 - n8n API Integration Workflow

This workflow demonstrates an end-to-end automation pipeline that fetches data from a public API, transforms the response, enriches selected items using a second API call, and sends a final digest via email.

Workflow Steps:
1. Trigger (Schedule/Webhook)
2. First API Call (Data Source)
3. Data Transformation (Top 5 filtering and cleanup)
4. IF Condition (Conditional routing based on threshold)
5. Second API Call (Data enrichment)
6. Email Output (Final digest delivery)
7. Error Handling (Continue On Fail enabled to prevent workflow failure)

The workflow successfully demonstrates API integration, data transformation, conditional logic, API chaining, and automated notification delivery.