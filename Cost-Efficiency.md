# Cost Factors
## Cloud Functions
* **Invocations:** Cost increase with each function execution.
* **Execution Time and Resources:** Cost increase with prolonged execution time and excessive memory or CPU usage.

## Vertex AI
* **Model Training and Usage:** Training machine learning models or using pre-trained models in Vertex AI can cause significant costs, particularly if the models are large or the usage is intensive.
* **Data Processing and Storage:** Costs are also added for data processed and stored within the Vertex AI environment.

![image](https://github.com/Yorbre25/P2SOA_MY_RESTaurant/assets/62965634/94ae8b7e-0389-43e9-9471-c48ee00fcac8)

![image](https://github.com/Yorbre25/P2SOA_MY_RESTaurant/assets/62965634/0d3bbb5f-4890-4a5f-92d4-9f8a5fdf9db7)


# Optimization Areas
* Combine multiple related functions into a single one to reduce invocations.
* Ensure the function's code is as efficient as possible.
* Carefully select the models you train or use, considering their cost-effectiveness and efficiency for your specific needs.
* Eliminate unnecessary data processing and storage in Vertex AI.

# Reduction Measures
* **Cloud Monitoring:** Keep track of resource usage.
* **Cost Reviews:** Identify waste or resources that can be optimized.
* **Budget Alerts:** Get notified when costs approach or exceed predefined thresholds.